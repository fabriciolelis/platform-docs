# Sprint 7 review

- Date: 2026-12-09
- Period: 2026-12-06 to 2026-12-19 (closed early)
- Status: complete, every exit criterion met

## Outcome

Sprint 7 answered the two open questions that shape the next sprints and
finished the hardening carried over since the October audit, as planned
(`sprints/sprint-7-plan.md`, spec platform-docs#55).

- **Where the site lives:** it moves to S3 and CloudFront, created with
  Terraform, and the publication runs four times a day (ADR-011). Nothing is
  built yet.
- **Where the data comes from:** Jolpica stays the only source. F1DB is the
  recorded alternative, to be adopted as a whole if one of the listed triggers
  happens, never mixed with Jolpica (ADR-002 amendment of 2026-12-09).
- **Hardening:** the importer reads every Jolpica list through one pagination
  loop and imports both standings through one function, migrations use the
  app's database engine, the Dockerfile patches only `libzstd1`, and the GitOps
  validator rejects workloads that may run as root or write to their root
  filesystem.

The historical data dump renewed with the promoted image has the same rows as
the dump of 2026-12-05, apart from the race run since, so the refactors changed
no data. The publication of 2026-12-09 shows it on the public site.

## Evidence reviewed

| Exit criterion | Evidence | Result |
| --- | --- | --- |
| Every scope item merged with CI green | formula-insights-api#74 to #77 (tickets #30, #31, #32, #73, all closed); platform-gitops#30 (#29); platform-docs#58 (#53) and #59 (#47) | Met. Every pull request passed its checks before merging. |
| Each study's decision is in a merged ADR or amendment | ADR-011 (platform-docs#58); ADR-002 amendment of 2026-12-09 (platform-docs#59); `research/site-hosting.md` and `research/f1db.md` | Met. |
| After the promotion, the historical data dump has the same row count per table as `data-2026-12-05`, or each difference is explained | Data dump run 48385905094; both dumps restored into PostgreSQL 16 and counted (below) | Met. One difference, explained by a race Jolpica added since. |
| A publication run after the promotion succeeds | Publication run 48398898692 | Met. |
| The review is written with the run evidence | This document | Met. |

Promotion, data dump and publications of the sprint:

| Run | What | Result |
| --- | --- | --- |
| platform-gitops#31 | Promotion of image e61fbe1 | `gh attestation verify`: SLSA provenance v1, digest `sha256:97b19715`, signed by `api-checks.yml` on `refs/heads/main` from commit e61fbe1. Argo CD ran the migration Job (14 seconds), then rolled out the API; every Application Synced and Healthy at platform-gitops 8200a98. |
| 47906859998 | Image checks of e61fbe1 (formula-insights-api#77) | Trivy: no HIGH or CRITICAL vulnerability outside the 13 accepted in `.trivyignore`, as before the change. |
| 48385905094 | Data dump, 1950 to 2026, image e61fbe1 | Release `data-2026-12-09` in 65 minutes. |
| 48398898692 | Publication restoring the new dump, image e61fbe1 | Success in about a minute; "Data as of 2026-12-09 20:33 UTC". The 2026 Abu Dhabi Grand Prix page lists 22 results. |
| 47541900592, 47672969359, 47915992842, 48143835454 | Scheduled publications, 2026-12-05 to 2026-12-08 | Started 9 h 08 min, 9 h 08 min, 13 h 33 min and 12 h 18 min after 07:17 UTC. The run of 2026-12-06 failed (see Corrections made); the others succeeded. |

Row counts of the two dumps:

| Table | `data-2026-12-05` | `data-2026-12-09` | Difference |
| --- | --- | --- | --- |
| `alembic_version` | 1 | 1 | 0 |
| `constructors` | 205 | 205 | 0 |
| `constructor_standings` | 924 | 924 | 0 |
| `drivers` | 820 | 820 | 0 |
| `driver_standing_constructors` | 3,472 | 3,472 | 0 |
| `driver_standings` | 3,131 | 3,131 | 0 |
| `race_results` | 26,357 | 26,379 | +22 |
| `races` | 1,172 | 1,172 | 0 |

All 22 new results belong to round 23 of 2026, the Abu Dhabi Grand Prix, run
on 2026-12-06: it had no results in the earlier dump. Every other race has the
same number of results in both dumps.

## Additional work

- **Four feature ideas recorded** for triage: race result prediction, tyre
  degradation, driver identification from telemetry, and weather against lap
  times (formula-insights-api#78 to #81, `needs-triage`).
- **An outside contributor** opened formula-insights-api#83 for #82 minutes
  after it was filed. It is left open: the maintainer will fix #82.

## Corrections made

- **A scheduled publication failed and its run did not say why.** On
  2026-12-06 Jolpica had the driver standings of round 23 but results only to
  round 22, and the importer refused them, as it should. The workflow step pipes
  the script into `tee` under GitHub's default shell, which has no `pipefail`,
  so the step passed and the run failed two steps later with `tar: site:
  Cannot open`. The previous site stayed online. Filed as
  formula-insights-api#82.
- **The two studies were written on 2026-12-06 but committed on 2026-12-09.**
  They stayed as uncommitted files on the maintainer's machine until each
  decision was recorded; they reached `main` with platform-docs#58 and #59.
- **The publication schedule decision changed.** After Sprint 6 the schedule
  was to stay once a day; ADR-011 moves it to four runs a day, because the
  start delay grew to between 9 and 13 hours in this sprint.

## Carried over

- Build ADR-011: a paid AWS account with the ADR-004 checklist, the Terraform
  state backend, the bucket, the distribution and the OIDC role, then the
  switch of address.
- The publication four times a day (ADR-011); until then, publications that a
  review relies on are started by hand.
- formula-insights-api#82: a failed import must fail the step that runs it.
- Remove the `libzstd1` patch once `python:3.12-slim` ships the fixed package;
  review the accepted base-image CVEs by 2027-01-15.
- Separate database roles for migrations and the application (ADR-007), with
  the first persistent environment.
- Alerting on the SLOs, with the first persistent environment (ADR-009).
- Before the API is exposed through an Ingress, block `/metrics` there or move
  it to a separate port.
- Portuguese and Spanish versions of the site (ADR-010 amendment), now that the
  hosting is decided.
- A live public API next to the static site, discussed and deferred on
  2026-11-28.
- Colours for historical teams.
- Triage of formula-insights-api#78 to #81.

No longer carried over: formula-insights-api#30, #31 and #32, the `zlib1g`
patch, the validator rule for non-root workloads, and both studies.

## Lessons

1. **A file on disk is not a delivery.** Both studies existed for three days
   before anyone could read them, and one status report called a study merged
   when it was only on disk. Status now comes from Git (`git status`, `git log
   origin/main`), not from the working tree.
2. **A guard is only as good as the signal it sends.** The importer refused
   inconsistent standings exactly as designed, and the site stayed correct, but
   a shell default turned that refusal into a misleading packaging error.
3. **Row counts make a refactor's claim checkable.** "No change to the
   imported data" became one table of counts and one explained difference,
   traced to a single race.
