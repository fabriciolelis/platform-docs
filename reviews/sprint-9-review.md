# Sprint 9 review

- Date: 2027-01-02
- Period: 2026-12-20 to 2027-01-16 (closed early)
- Status: complete; every exit criterion met

## Outcome

Sprint 9 made the historical data dump fast, fixed the importer's known gaps
and decided how Race Tracker will work, as the plan set out
(`sprints/sprint-9-plan.md`, spec platform-docs#82).

- **The data dump takes two minutes instead of more than three hours.** By
  default it starts from the latest Release and imports only from that
  Release's last season. A full dump is an option, for when the importer
  changes what it stores and at least every three months (ADR-010 amendment).
- **The importer handles three more cases:** it deletes a race that Jolpica no
  longer lists after a cancellation, it ends with its summary line even on an
  unexpected error, and it stops if the rate limiter refuses a request.
- **The image checks pass beyond 2027-01-15.** Every accepted vulnerability was
  checked again and expires on 2027-04-15; the patches the base image now ships
  are gone from the Dockerfile.
- **Race Tracker has a design:** a static page that replays a past race from
  OpenF1 in the browser, with no backend (ADR-013), and a spec for the sprint
  that builds it (platform-docs#87).
- **The architecture diagram** shows the public site on S3 and CloudFront.

The plan set the close for the week of 2027-01-11. Every other ticket was
closed on 2027-01-01, so the maintainer decided to start the close that day.

## Evidence reviewed

| Exit criterion | Evidence | Result |
| --- | --- | --- |
| Every scope item is merged with CI green | formula-insights-api#141 (#134), #147 (#131), #142 (#111), #143 (#112), #144 (#113), #146 (#128); platform-docs#90 (#78), #86 (#83, #74), #89 | Met. |
| The image with items 1, 3, 4 and 5 is promoted to `local` | platform-gitops#48 | Met. |
| A full dump and an incremental dump from the previous Release give the same row counts, and both durations are recorded | Runs 53133738424 (incremental, 2 minutes) and 53201660064 (full, 3 hours 16 minutes) | Met. Every table has the same number of rows; two results differ in their status, which Jolpica changed (see below). |
| A publication restores the new Release and serves the site from CloudFront | Scheduled publication 53267936590 | Met. |
| The month's Cost Explorer reading is recorded in the review | Cost Explorer, 2027-01-01 | Met. USD 0.45 of usage in December, all covered by credits; see below. |
| The Sprint 9 review is written, with the run evidence | This document | Met. |

Promotion, data dumps and publications of the sprint:

| Run | What | Result |
| --- | --- | --- |
| platform-gitops#48 | Promotion of image 79d8248 | `gh attestation verify`: SLSA provenance v1, digest `sha256:94ed59ff`, signed by `api-checks.yml` on `refs/heads/main` from commit 79d8248. No new migrations; Argo CD ran the migration Job (14 seconds), then rolled out the API; every Application Synced and Healthy at platform-gitops 1bb5e38. |
| 53131493563 | Image checks of 79d8248 | Trivy: no HIGH or CRITICAL vulnerability outside the 17 accepted in `.trivyignore`. |
| 53133738424 | Incremental data dump, seasons 2026 to 2027 on top of `data-2026-12-19`, image 79d8248 | Release `data-2027-01-01` in 2 minutes, with no rate-limit retry and no partial season. It fetched the 527 driver standings by round of 2026 again. |
| 53134128986 | Full data dump, 1950 to 2027, image 79d8248 | Failed after 2 hours 10 minutes on a timeout in season 2006 and created no Release (see Corrections made). |
| 53201660064 | Full data dump, 1950 to 2027, image 79d8248 | Release `data-2027-01-02` in 3 hours 16 minutes, with 1,637 requests, no rate-limit retry, no failed season and no partial season. |
| 53267936590 | Publication restoring the full dump, image 79d8248 | Success in 1 minute 56 seconds; "Data as of 2027-01-02 07:45 UTC" on CloudFront. The home, season, race, drivers and about pages answer 200; a missing page and the 2027 season, which has no data, answer 404. |
| 34 runs, 50518631898 to 53267936590 | Scheduled publications, 2026-12-19 to 2027-01-02 | All succeeded. They started between 0 minutes and 5 hours 59 minutes after their slot, and 22 of the 55 slots had no run at all. |

The Release flow of formula-insights-api#131 ran from `main` for the first time
at this close. The title of each Release states the kind of dump, and its notes
state the Release it started from and the seasons imported.
The full dump ended after midnight UTC, so the `-2` suffix for a second Release
on one day was not needed and is still untested on GitHub.

Publication 53267936590 was a scheduled run, not one started by hand as the
runbook says. It took the full dump seven hours after its Release, before the
two dumps had been compared. The comparison below was made with the data
already online.

Row counts of the previous Release, the incremental dump made from it, and the
full dump:

| Table | `data-2026-12-19` | `data-2027-01-01` (incremental) | `data-2027-01-02` (full) | Difference |
| --- | --- | --- | --- | --- |
| `alembic_version` | 1 | 1 | 1 | 0 |
| `constructors` | 205 | 205 | 205 | 0 |
| `constructor_standings` | 924 | 924 | 924 | 0 |
| `driver_round_standings` | 35,147 | 35,147 | 35,147 | 0 |
| `drivers` | 820 | 820 | 820 | 0 |
| `driver_standing_constructors` | 3,472 | 3,472 | 3,472 | 0 |
| `driver_standings` | 3,131 | 3,131 | 3,131 | 0 |
| `race_results` | 26,379 | 26,379 | 26,379 | 0 |
| `races` | 1,172 | 1,172 | 1,172 | 0 |

No race was run between the dumps, Jolpica has no data for 2027 yet, and the
deletion of cancelled races (formula-insights-api#111) found none in the old
seasons.

Equal counts do not prove equal rows, so every row of the two new dumps was also
compared, leaving out the internal IDs. Two of the 26,379 results differ, and
nothing else:

| Result | Incremental | Full |
| --- | --- | --- |
| 2024 Australian Grand Prix, George Russell, 17th | `Retired` | `Finished` |
| 2025 Canadian Grand Prix, Lando Norris, 18th | `Retired` | `Finished` |

Jolpica changed both after 2026-12-19: every dump checked up to that date has
`Retired`, and its API answered `Finished` on 2027-01-02. The full dump stored
what Jolpica sends, and the incremental one kept the old value because it does
not read 2024 and 2025 again, as designed. Positions, points and standings are
the same. The new value looks wrong: both drivers stopped before the end and
were classified for the distance they had covered, with 56 and 66 laps, fewer
than the lapped drivers ahead of them. The site shows `Finished` for both.

Cost of December 2026, from Cost Explorer on 2027-01-01, while AWS still marked
it as estimated:

| Item | USD |
| --- | --- |
| S3 | 0.438 |
| Cost Explorer requests | 0.010 |
| Everything else | 0.001 |
| **Usage** | **0.449** |
| Credits | -0.449 |
| **Net** | **0.00** |

The site was on CloudFront for about half of the month, so the reading cannot
be compared yet with the USD 1.30 a month estimated in the Sprint 8 review.
AWS Glue, Secrets Manager, Payment Cryptography and Location Service appear in
the bill although nothing here uses them: CloudTrail shows that every call to
them came from AWS Resource Explorer, the account's own resource inventory.

## Additional work

- **The image is scanned every Monday** and the checks warn 14 days before an
  accepted vulnerability expires (formula-insights-api#136), so a new finding
  shows on `main` before it blocks a pull request.
- **The API checks give each job only the permissions it needs** and cancel
  runs that a newer push replaced (formula-insights-api#138, #139).
- **A script reports how late the scheduled publications start**
  (formula-insights-api#132), used for the table above.
- **Outside contributors:** formula-insights-api#122, by a first-time
  contributor, added the macOS and Linux commands to the README (#110). Its
  one review point was fixed by the maintainer on the contributor's branch.
  formula-insights-api#145 fixed a metrics test that failed when a measured
  value happened to contain `1987` (#135).
- **A rule for duplicate pull requests:** before a merge that closes an issue,
  look for an earlier pull request for it (formula-insights-api#137,
  platform-docs#88, platform-gitops#47, platform-infrastructure#19).
- **The test budget alert arrived** on 2026-12-19, hours after the Sprint 8
  review was merged (platform-infrastructure#17), which closes the criterion
  that sprint did not meet.

## Corrections made

- **The data dump repeats a season after any timeout.** Jolpica sometimes does
  not answer within 30 seconds. Because of it, two attempts to test the
  incremental dump on 2026-12-30 ended as partial imports, so
  formula-insights-api#147 made the dump import partial seasons again. That covered only the standings: the
  first full dump of this close stopped at a timeout in the results of 2006.
  formula-insights-api#149 makes the dump continue from the season that failed,
  after waiting for a new hour of Jolpica's request limit. The second full dump
  had no timeout, so only the tests have exercised this.
- **The promotion pull request linked to the wrong repository.** The script
  copied titles such as "Merge pull request #147" without naming the API's
  repository. They were removed by hand from platform-gitops#48, and
  platform-gitops#49 fixed the script and gave it a test.
- **`main` was red from 2026-12-30 to 2027-01-01.** CVE-2026-159452, in the
  SQLite library of the base image, appeared between the weekly scan of
  2026-12-28 and the merge of formula-insights-api#145, and failed the image
  check on `main` and on every open pull request. Debian has no fix and the API never opens a
  SQLite database, so formula-insights-api#148 accepted it.
- **GitHub Actions delayed the work of 2026-12-30.** Runners started late from
  20:05 to 00:19 UTC (GitHub's incident "Run start delays for Actions
  runners"). The checks of formula-insights-api#148 and the test of the
  incremental dump waited more than an hour, so the last merges moved to 2027-01-01.

## Carried over

- Retry a Jolpica request that times out (formula-insights-api#150). The dump
  repeats seasons, but the daily import and the publication do not repeat a
  request.
- **Refresh 2026 with a full dump.** The latest Release ends in 2027, so the
  next incremental dump starts there and misses a late correction to 2026.
- Report to Jolpica the two results it now marks as `Finished`; once they are
  corrected there, the next full dump brings them to the site.
- Compare the content of two dumps, not only the row counts, in
  `scripts/compare-dumps.sh` and the sprint close runbook.
- Build the first slice of Race Tracker (platform-docs#87).
- Review the accepted base-image vulnerabilities by 2027-04-15.
- Read a full month of the site's cost.
- Subscribe the distribution to the flat-rate Free plan when the account is
  upgraded to the paid plan, by 2027-06-12 (ADR-011 amendment).
- Separate database roles for migrations and the application (ADR-007), with
  the first persistent environment.
- Alerting on the SLOs, with the first persistent environment (ADR-009).
- Before the API is exposed through an Ingress, block `/metrics` there or move
  it to a separate port.
- Portuguese and Spanish versions of the site (ADR-010 amendment).
- A live public API next to the static site.
- Colours for historical teams.

No longer carried over: the test budget alert, the incremental data dump, the
architecture diagram, the `libzstd1` patch and the vulnerability review due on
2027-01-15.

## Lessons

1. **A retry must cover every step that can fail the same way.** The timeout
   had been seen in the standings, so only the standings were repeated. The
   same timeout in the results cost a full dump.
2. **Run the long path before relying on it.** The incremental dump and the
   test of the workflow made about thirty requests; the full one makes more
   than 1,600, and a rare failure shows only there.
3. **The close crossed a year.** The dump and the publication take the current
   season from the date, and the tests before the close ran in 2026. An empty
   2027 was harmless, but it moved where the next incremental dump starts.
4. **Equal counts are not equal data.** The plan took equal row counts as the
   proof, and they hid two changed results. Comparing the rows found them in
   seconds.
