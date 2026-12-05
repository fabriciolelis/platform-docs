# Sprint 6 review

- Date: 2026-12-05
- Period: 2026-12-03 to 2026-12-16 (closed early)
- Status: complete, every exit criterion met

## Outcome

Sprint 6 gave portfolio visitors the history of the championship at a glance,
as planned (`sprints/sprint-6-plan.md`, spec platform-docs#50, ADR-010
amendment of 2026-12-02). The seasons page is a table of champions, one row per
season with the drivers' and constructors' champions and the number of races,
and the unfinished season shows its leaders. Flags stand beside drivers and
races, driver standings show each driver's team, and the home and about pages
claim only what the platform does.

The publication of 2026-12-05 shows it on the public site for every season from
1950 to 2026, from a data dump in which every race has its circuit's country.

## Evidence reviewed

| Exit criterion | Evidence | Result |
| --- | --- | --- |
| Every scope item merged with CI green | formula-insights-api#65 to #70 (tickets #59 to #64, all closed); platform-docs#52; platform-gitops#26 | Met. Every pull request passed its checks before merging. |
| One publication shows the champions of 1950 to 2025, the leaders of 2026, and flags back to 1950 | Promotion platform-gitops#26 (image 29999e1); data dump run 47508722726; publication run 47514917054 | Met. The seasons page lists 77 seasons, 1950 to 2026: champions to 2025 (constructors from 1958, Vanwall), Antonelli and Mercedes marked as 2026 leaders, and a flag on every row. The 1950 British Grand Prix page shows the flag of every driver. |
| Every claim on the home and about pages can be checked against the repositories | `web/templates/home.html` and `about.html` at 29999e1 (below) | Met. |
| zizmor reports no unpinned action or image in formula-insights-api | `uvx zizmor --offline .github/workflows` (zizmor 1.33.1) at 29999e1; `Dockerfile` | Met. No findings; both `FROM` lines pin `python:3.12-slim` by digest. |
| The review is written with the run evidence | This document | Met. |

Promotion, data dump and publications of the sprint:

| Run | What | Result |
| --- | --- | --- |
| 47073009759 | Scheduled publication, 2026-12-03 | Started at 09:08 UTC for the 07:17 schedule, about 1 h 51 min late; success with the Sprint 5 image. |
| 47371029672 | Scheduled publication, 2026-12-04 | Started at 16:00 UTC, about 8 h 43 min late; success with the Sprint 5 image. |
| platform-gitops#26 | Promotion of image 29999e1 | `gh attestation verify`: SLSA provenance v1, digest `sha256:764306a8`, signed by `api-checks.yml` on `refs/heads/main` from commit 29999e1. Argo CD ran migration 0004 and rolled out the API in about 40 seconds. |
| 47508722726 | Data dump, 1950 to 2026, after migration 0004 | Release `data-2026-12-05`, made with image 29999e1: 77 seasons, 1,172 races, 26,357 results in 64 minutes, no `429`. Every race has its circuit's country (34 countries, from Silverstone, UK, in 1950); every country and all 40 driver nationalities have a flag in `web/flags.py`, except East German and Rhodesian (3 drivers each), which show none by design. |
| 47514917054 | Publication restoring the new dump, image 29999e1 | 1,252 pages in about a minute; "Data as of 2026-12-05 11:32 UTC". Flags and their licence are served by the site (`flags/`), and the about page credits flag-icons. |

<details>
<summary>Home and about claims checked</summary>

| Claim | Where it can be checked |
| --- | --- |
| Every season since 1950, from Jolpica F1 | `data-dump.yml` imports from 1950; `app/jolpica.py` |
| Pages are static files rebuilt in CI from the API release the local environment runs | `publication.yml` reads `newTag` from the platform-gitops `local` overlay |
| Argo CD deploys the API and its importer from Git; Prometheus monitors them | platform-gitops `applications/formula-insights`, `applications/monitoring`; ADR-003, ADR-009 |
| Each page's footer shows when its data was taken | `web/templates/base.html`; Sprint 5 review |
| Jolpica data under CC BY-NC-SA 4.0; flags from flag-icons under MIT | ADR-010 and its amendment of 2026-12-02 |
| Scheduled once a day, sometimes started late, can be run by hand | `publication.yml` (`schedule` and `workflow_dispatch`); runs 47073009759 and 47371029672 |
| A failed run leaves the previous pages online | Drill run 46520608858 (Sprint 5 review) |
| The local environment is a k3d cluster on the maintainer's laptop, with PostgreSQL, the API, a daily import and Prometheus tracking the SLOs | platform-gitops `bootstrap/k3d-local.yaml` and `applications/`; ADR-009 |
| Nothing runs in the cloud yet; AWS waits for cost controls | ADR-004; platform-infrastructure creates no resource |

</details>

## Additional work

- **The maintainer's machine moved from Windows to Ubuntu** (2026-12-05). The
  SOPS age key was not copied: a new key encrypts the secrets, and the local
  PostgreSQL Secret was re-created with a new password (platform-gitops#25).
  The README of platform-gitops gives the key path on Linux. The cluster was
  rebuilt from Git with the new key, and every Application came up Synced and
  Healthy within a minute.
- **The numeric column headers are right-aligned** on the public site
  (formula-insights-api#58), a bug found on the live site during the Sprint 6
  prototype; it reached the site with this promotion.

## Corrections made

- **GitHub does trigger the publication schedule, late.** The Sprint 5 review
  found no `schedule` event and concluded that GitHub never triggered it. It
  started on 2026-12-03 and 2026-12-04, 1 h 51 min and 8 h 43 min after
  07:17 UTC: what Sprint 5 saw was a delay or a drop, not a schedule that never
  fires.
- **`gh attestation verify` prints nothing outside a terminal** (gh 2.106.1):
  it exits 0 with no output, so the output the platform-gitops README asks to
  paste into a promotion is empty when the command runs in a script.
  The evidence for platform-gitops#26 came from `--format json` (predicate
  type, subject digest, signer workflow and source commit); the README is to
  be fixed in platform-gitops#27.
- **The `DATABASE_URL` was rebuilt without the original.** Without the old age
  key the old value could not be read, so the new one was built from the
  manifests (user, database, Service and port) and the API's README (the
  `postgresql+psycopg` scheme). The migration Job and the API's `/ready`
  confirmed it on the rebuilt cluster.

## Carried over

- The scheduled publication: GitHub now triggers it, but late (1 h 51 min on
  2026-12-03, 8 h 43 min on 2026-12-04), so the site's data can be most of a
  day old. Publications that a review relies on are still started by hand.
- formula-insights-api#30, #31, #32: cleanups from the October audit (optional
  in this sprint, not started).
- Remove the `zlib1g` and `libzstd1` patches from the Dockerfile once
  `python:3.12-slim` ships the fixed packages; review the accepted base-image
  CVEs by 2027-01-15.
- Separate database roles for migrations and the application (ADR-007), with
  the first persistent environment.
- Alerting on the SLOs, with the first persistent environment (ADR-009).
- Before the API is exposed through an Ingress, block `/metrics` there or move
  it to a separate port.
- A validator rule that requires non-root and a read-only root filesystem.
- Portuguese and Spanish versions of the site (ADR-010 amendment).
- F1DB as a source of historical data (platform-docs#47).
- Where to host the site: GitHub Pages, S3 and CloudFront, or Lambda
  (platform-docs#53).
- A live public API next to the static site, discussed and deferred on
  2026-11-28.
- Colours for historical teams (grey stays, out of scope in the plan).

No longer carried over: the pinning found by zizmor (done in
formula-insights-api#64).

## Lessons

1. **A prototype reviewed before the plan shortens the work.** The seasons
   table, the flags and the leader rule were decided on a running prototype on
   2026-12-02; the six code pull requests then merged within an hour and a half
   on 2026-12-03, with no failed CI run.
2. **Two missed runs do not prove that a run never happens.** Sprint 5 saw no
   scheduled publication on two mornings and concluded that GitHub never
   triggers the schedule; in this sprint it ran twice, late. The observation was
   right and the conclusion went further than it.
3. **A check that passes and prints nothing is not evidence.**
   `gh attestation verify` exited 0 with empty output outside a terminal, and
   the README asks to paste that output. Evidence in a review names something
   that can be checked again: a digest, a commit, a run.
