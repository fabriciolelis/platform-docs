# Formula Platform

A platform that runs Formula Insights, a service serving historical and current Formula 1 data imported from Jolpica, delivered to Kubernetes through GitOps.

## Product

**Workload**:
One product the platform runs, with one owner, which may have several deployable parts. Formula Insights is the one workload of Release 1; Race Tracker is a planned second (ADR-012). Not the Kubernetes sense of a Deployment or a Job.
_Avoid_: Application, service (for the whole product)

**Race Tracker**:
The planned second workload: a page that follows one Formula 1 race lap by lap, with its order, gaps, pit stops, tyres, flags and weather, fed by a replay of OpenF1's historical data (ADR-012).
_Avoid_: Live app, second app

**Race**:
In Race Tracker, a Grand Prix or a Sprint from 2023 on, never qualifying or practice.
_Avoid_: Session, event, Grand Prix (for both kinds)

**Replay**:
Race Tracker playing a past race back, at real speed or faster, as if it were live. It is never live data.
_Avoid_: Live, stream, simulation

**Race time**:
A moment in a replay, counted from the start of lap 1 to the chequered flag. Seeking moves the replay to another race time.
_Avoid_: Session time, clock, timestamp

**Portfolio visitor**:
An anonymous person who reads Formula Insights data in a web browser, without an account and without changing anything.
_Avoid_: User, customer, end user

**Public site**:
The static publication of Formula Insights data for portfolio visitors, showing the date its data was taken. It is not an environment.
_Avoid_: Frontend, web app, production

**Publication**:
One generation of the public site from the release the `local` environment runs, with the current season imported again; the site keeps its previous publication when one fails.
_Avoid_: Deploy, release, build

**Historical data dump**:
A copy of Formula Insights data from 1950 to the season current when it was taken, kept as a release asset, that each publication restores instead of importing every season from Jolpica again. It can be recreated from Jolpica, so it is not a backup.
_Avoid_: Backup, snapshot, seed

## Ingestion

**Ingestion**:
The capability of bringing Formula 1 data from Jolpica into the database, including its pacing, failure and signal rules (ADR-006).
_Avoid_: Sync, data load

**Import**:
One run of the importer over a range of seasons.
_Avoid_: Ingestion run, fetch

**Daily import**:
The scheduled import of the current season, once a day, in an environment. The import a publication runs is not a daily import.
_Avoid_: Incremental refresh, daily run, scheduled run

**Backfill**:
A manual, paced import of historical seasons, always run as a single season range.
_Avoid_: Historical load, full import

**Partial import**:
An import in which races and results were saved but the stored standings were kept, because the new ones were missing, incomplete or from another round; it always carries the reason.
_Avoid_: Standings kept, incomplete import

**Ingestion signal**:
The success or failure outcome of each daily import, with its reason; a day without a daily import counts as a failure. The ingestion success-rate SLO is measured over it; manual imports do not count.
_Avoid_: Import metric, ingestion status

**Re-import**:
A manual import of a past season to pick up a late correction.
_Avoid_: Refresh, reload

## Delivery

**Bootstrap**:
The one-time manual setup that lets a new cluster follow Git; after it, everything that runs in the environment comes from Git (ADR-008).
_Avoid_: Install, provisioning

**Environment**:
A named target that Formula Insights is deployed to from Git: `local` (k3d on the maintainer's machine) now, `dev` (the AWS lab) later. The public site is not an environment.
_Avoid_: Stage, cluster

**Persistent environment**:
An environment whose data must survive cluster rebuilds and releases because it cannot be recreated by importing from Jolpica again. No persistent environment exists yet.
_Avoid_: Production-like, long-lived environment

**Promotion**:
Moving an environment to a new release by changing, in a reviewed pull request, which image that environment runs.
_Avoid_: Deploy, release (as a verb)

**Rollback**:
Restoring an environment's previous release by reverting its promotion in Git; the database schema is never reverted (ADR-007).
_Avoid_: Downgrade, undo, Argo CD rollback
