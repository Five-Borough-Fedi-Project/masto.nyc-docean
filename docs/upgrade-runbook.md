# Mastodon upgrade runbook

Written after the v4.6.6 to v4.7.0 upgrade on 2026-08-31, revised 2026-09-05
once Flux was reconciling both clusters. Read it before you start. The warning
about SQL clients in step 6 and the warning about `VERSION=` in step 8 both
record failures from that night.

**Flux changes this procedure.** Both clusters reconcile `main` every ten
minutes, and every deployment this runbook scales declares `replicas: 1` in
git. An unsuspended Flux will scale the site back up while the database is half
migrated. Step 6a is not optional.

## The routine path

Flux runs the migrations in order, so a patch release needs no drain and no
kubectl:

    secrets -> migrate-pre -> apps -> migrate-post

Run **Mastodon upgrade PR** from the Actions tab with the target version. It
bumps both cluster overlays, renames both migration Jobs to the new version,
points the health checks at them, and opens a pull request. Merging is the
approval.

Flux then creates the pre-deployment Job and waits for it to finish before
moving the deployments to the new image, because `apps` declares
`dependsOn: migrate-pre` and that Kustomization health-checks the Job. A
migration that fails leaves `apps` where it is, so the site keeps serving the
old image against the schema it was written for.

For a second gate between the migration and the deploy, suspend `apps` before
merging and resume it once you have read the Job's output:

```sh
flux --context=do suspend kustomization apps
kubectl --context=do -n mastodon logs -l app.kubernetes.io/component=migrate --tail=50
flux --context=do resume kustomization apps
```

Migrations run on do-production only. Both clusters share one Postgres, and
`large` serves the web tier, so it picks up the new image without running
anything against the database.

## How to tell which kind of upgrade this is

Mastodon marks non-routine upgrades in an `Upgrade overview` section at the top
of the release notes, using a fixed vocabulary. Across the last 60 releases only
four markers appear:

| marker | times | seen on |
|---|---|---|
| Requires assets recompilation | 29 | mostly patches |
| Requires streaming server restart | 3 | v4.7.0, v4.6.0, v4.5.0 |
| Requires database migrations | 2 | v4.6.0, v4.5.0 |
| Requires unusually long database migrations | 1 | v4.7.0 |

Two things follow. Database markers have only ever appeared on `.0` releases, so
the version number is a decent proxy. And assets recompilation, which is most of
what the marker vocabulary is used for, does not apply here at all: these are
upstream prebuilt images with assets already compiled.

The upgrade workflow reads the marker and lists the files the target tag adds
under `db/migrate` and `db/post_migrate`. It classifies the release as
`routine` (no marker, no new migrations), `migrations`, `long`, or `unknown`
when it could not read one of the two. The pull request carries a short
checklist for `routine` and `migrations`, and the drained-site procedure below
for `long` and `unknown`. Go by the marker and the file list, and ignore the
version number.

## When to ignore all that

The steps below exist because the v4.7.0 upgrade needed them. It found twenty
post-deployment migrations spanning three years that had never run, deadlocked
against an open DBeaver session, and offered a `VERSION=` flag that would have
migrated backwards. None of that is work a Kustomization ordering handles.

Use the manual path in three cases: the workflow says `long`; it says
`unknown` and the release notes leave you unsure; or the migration-status check
is red. Flux handles `migrations` on its own, which is what the ordering is for.

## v4.7.x to v5.0.0: hold migrate-post

v5.0.0 adds 18 pre-deployment and 2 post-deployment migrations. The Flux
ordering runs them, with no drain. One step needs holding back:
post-deployment `RemovePrivateKeyFromAccounts` drops `accounts.private_key`,
and that cannot be undone.

v4.7.x does not list `private_key` in `ignored_columns`, and with
`load_defaults 8.1` every INSERT names every column Rails has cached. So a
v4.7.x pod still running when the column goes cannot create accounts. Flux
leaves that window open: `apps` has `wait: false`, so `migrate-post` starts
as soon as do-production's manifests are applied, before the pods have
rolled, and `large` rolls on its own schedule because Flux cannot depend on
another cluster.

Hold `migrate-post` until no v4.7.x pods remain:

```sh
flux --context=do suspend kustomization migrate-post     # before merging
# merge: Flux runs migrate-pre, then rolls do-production
flux --context=lab reconcile kustomization apps --with-source
kubectl --context=do  -n mastodon get pods -l app.kubernetes.io/name=mastodon \
  -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image
kubectl --context=lab -n mastodon get pods -l app.kubernetes.io/name=mastodon \
  -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image
flux --context=do resume kustomization migrate-post      # runs the 2 post migrations
```

Before merging, confirm 4.7.x's `MigrateLocalAccountKeypairs` moved every local
key into `keypairs`. This must return 0:

```sql
SELECT count(*) FROM accounts WHERE domain IS NULL AND private_key IS NOT NULL;
```

If it does not, stop and `\copy` those rows out before going further.

The keys in `keypairs` are encrypted with the `ACTIVE_RECORD_ENCRYPTION_*`
secrets, so a database backup cannot be restored without them. Confirm the
SOPS-encrypted secrets are intact alongside the `pg_dump`.

v5.0.0 also includes v4.7.7's security fix, so skip v4.7.7.

## Before the window

1. **Check the migration backlog.** Post-deployment migrations went unapplied
   from 2023-08 to 2026-08-31, and nobody noticed until an upgrade failed on
   one of them. `cronjob-migration-status.yaml` checks weekly now. Confirm it
   is green.

2. **Read the release notes for every version between yours and the target.**
   Note anything about long migrations or invalidated sessions.

3. **Count duplicate account URIs** if you are upgrading to 4.7.x:

   ```sql
   SELECT count(*) FROM (
     SELECT uri FROM accounts WHERE uri IS NOT NULL
     GROUP BY uri HAVING count(*) > 1
   ) d;
   ```

   A non-zero result sends `AddUniqueIndexOnAccountsUri` into a row-by-row
   merge across roughly 30 tables, and the upgrade takes hours instead of
   minutes.

4. **Check disk headroom.** Migrations duplicate indexes and rebuild
   materialized views before dropping the originals. Budget a few GiB, more if
   a `statuses` index is involved.

   ```sql
   SELECT pg_size_pretty(pg_database_size(current_database()));
   ```

5. **Let the nightly backup finish.** `postgres-backup` starts at 01:30 UTC and
   runs about an hour. Its `pg_dump` holds a snapshot open, which blocks
   autovacuum from reclaiming and slows WAL recycling. Both of those work
   against a migration. If your window is nowhere near 01:30, take a fresh
   backup instead:

   ```sh
   kubectl -n mastodon create job --from=cronjob/postgres-backup pre-upgrade-backup
   ```

6. **Close every SQL client.** A DBeaver connection left open killed a
   migration 17 minutes into it. DBeaver refreshes its metadata on a timer,
   which takes ACCESS SHARE on tables the migration needs ACCESS EXCLUSIVE on,
   and Postgres resolves the deadlock by cancelling the migration. Disconnect,
   do not merely close the query tab.

## The window

7. **Drain both clusters.** The script takes the context as a required
   argument and suspends Flux itself:

   ```sh
   ./scale_for_upgrade.sh drain do
   ./scale_for_upgrade.sh drain lab
   ```

   It prints the cluster and the deployments it is about to touch. Read that
   line. Suspending Flux is the part that matters: both clusters reconcile
   `main` every ten minutes and every deployment declares its replica count in
   git, so a running Flux brings Rails back up against a half migrated schema.

   Only the Rails workloads scale down, selected by
   `app.kubernetes.io/name=mastodon`. The tunnels, nginx, libretranslate and
   welcome-webhook keep running.

8. **Migrate.** With the site down you can skip the pre/post split. Upstream
   recommends one pass with post-deployment migrations enabled when services
   are stopped. Apply a Job based on `k8s/migrate/job-migrate-pre.yaml`,
   replacing the command with:

   ```
   unset SKIP_POST_DEPLOYMENT_MIGRATIONS && exec bundle exec rails db:migrate
   ```

   Five things that cost time to learn:

   - **Never pass `VERSION=`.** Rails validates it against real migration
     versions. Pass a value below your current maximum applied version and
     Rails migrates *down*, reverting migrations you have already applied.
   - Migration Jobs must use the direct database port from `masto-direct-db`.
     Mastodon cannot run `db:migrate` through the pgbouncer pool, which runs in
     transaction mode.
   - `[strong_migrations] DANGER: No lock timeout set` is a warning, one per
     migration. Count them for a rough progress bar.
   - Rails wraps each migration in a transaction unless it declares
     `disable_ddl_transaction!`. A failure inside a transactional migration
     rolls back cleanly. A `CONCURRENTLY` index build that already completed
     does not.
   - Job names are immutable. Delete the Job before you re-apply it.

9. **Cut over.** Run the **Mastodon upgrade PR** workflow from the Actions tab
   with the target version. It confirms both upstream images exist, bumps the
   `images:` stanza in both cluster overlays, proves they still build, and
   opens a pull request carrying this checklist.

   Merge it here, in the window, with the migrations done. Flux is suspended by
   the drain, so the merge alone deploys nothing. Apply it:

   ```sh
   kubectl --context=do  apply -k k8s/clusters/do-production
   kubectl --context=lab apply -k k8s/clusters/large
   ```

   `kubectl --context=do diff -k k8s/clusters/do-production` answers whether the
   cluster matches the repo in one command.

10. **Fill.** `./scale_for_upgrade.sh fill do` and `fill lab`. This resumes
    Flux and forces a reconcile; Flux restores the replica counts from git,
    which is the only copy that stays correct when a deployment changes. Then
    confirm the rollout and load the site.

## After

11. **Purge the Cloudflare cache.** Run the **Purge Cloudflare cache** workflow
    once the new version is actually serving. It is a separate workflow because
    Flux does the deploy minutes after the merge and Actions cannot watch that
    happen; it also cannot reach either cluster, while Cloudflare is a public
    API it can reach.

12. Un-suspend whatever you paused, such as `timeline-health-check`.
13. Re-run the migration status check.
14. Expect disk usage to settle above where it started. Autovacuum reclaims the
    dead tuples for reuse but does not return the space to the operating system.
15. Check node memory. `mastodon-web` still grows to roughly 1.1 GiB over a few
    days of serving, but the cluster now has room for it: the sidekiq
    consolidation and the removal of vector took do-production from a node at
    103% to the current 71% of requests cluster-wide, and there have been no
    OOMKills or restarts since. `kubectl rollout restart` works again, provided
    one node has 1024 MiB free for the surge pod. See
    `docs/cluster-capacity.md`.

## What stays manual

Database migrations stay human-triggered. The v4.7.0 run hit a deadlock, and
the fix was to find the other lock holder. Retrying would have deadlocked again.
