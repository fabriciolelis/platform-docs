# Sprint 8 review

- Date: 2026-12-19
- Period: 2026-12-10 to 2027-01-06 (closed early)
- Status: complete; one exit criterion not met (the test budget alert, platform-infrastructure#17)

## Outcome

Sprint 8 moved the public site to AWS, as ADR-011 decided and the plan set out
(`sprints/sprint-8-plan.md`, spec platform-docs#62).

- **The site is served from S3 and CloudFront** at
  <https://d3rccsqqedus2b.cloudfront.net/>. A new AWS account on the Free
  plan, managed through one IAM user and `aws login`, holds the Terraform
  state bucket, the USD 20 budget and the site's bucket, distribution,
  CloudFront Function and publication role, all created with Terraform and
  checked in CI. The GitHub Pages address now shows only a link to it.
- **The publication runs four times a day** and deploys to CloudFront from its
  own job, through OIDC with no stored credential. A failure drill on the new
  host left the previous site online.
- **A partial import no longer stops a publication:** the importer exits 3,
  the publication publishes what it has, and the season page says when the
  standings lag the results. A failed import now fails its own step.
- **Closing a sprint has a runbook,** with a script that compares the row
  counts of two data dumps.

Two parts of the plan changed on the way. The Free account plan cannot
subscribe to a CloudFront flat-rate plan, so the distribution runs on
pay-as-you-go pricing until the account is upgraded (platform-infrastructure#8).
And the budget alerts went nowhere for six days, because the local
`terraform.tfvars` still held the example address (see Corrections made).

## Evidence reviewed

| Exit criterion | Evidence | Result |
| --- | --- | --- |
| Every scope item merged with CI green, and item 1 done | formula-insights-api#89, #92, #93, #94, #95, #125, #130 (tickets #82, #84 to #88, all closed); platform-infrastructure#9, #10, #12, #13, #14, #15, #16 (#5, #6, #7, #8, #11 closed); platform-gitops#34, #36, #37 (#32, #33, #35); platform-docs#70, #71, #79 (#63, #64). Item 1: platform-infrastructure#5, closed 2026-12-12 | Met. Item 15: #78 and #79 kept for later, #80 closed, #81 closed and folded into #79. |
| The ADR-004 checklist is complete, with the test alert received, before the first billable resource | Checklist comment on platform-infrastructure#10 (2026-12-14); alert tests of 2026-12-14 and 2026-12-19 | Not met. The checklist was completed before the first billable resource, but no test alert has been received: the test of 2026-12-14 went to the example address, and the one of 2026-12-19 was in `ALARM` before the real address was verified and sent nothing. The test moves to platform-infrastructure#17. |
| The public site is served from CloudFront, published by a run of the new schedule, and the GitHub Pages site links to it | Scheduled publication 49999552614 (2026-12-17 07:18 UTC), the first after the role fix; formula-insights-api#130 | Met. |
| A failure drill on the new host leaves the previous site online | Drill run 49916524801 | Met. The run failed on purpose before the upload, and the site on CloudFront was unchanged. |
| The first bill or Cost Explorer reading is recorded in the review | AWS Budgets, 2026-12-18 | Met. USD 0.056 actual spend for December, before credits. |
| The Sprint 8 review is written, with the run evidence | This document | Met. |

Promotion, data dump and publications of the sprint:

| Run | What | Result |
| --- | --- | --- |
| platform-gitops#46 | Promotion of image e87c6ac | `gh attestation verify`: SLSA provenance v1, digest `sha256:0f8310a3`, signed by `api-checks.yml` on `refs/heads/main` from commit e87c6ac. No new migrations; Argo CD ran the migration Job (12 seconds), then rolled out the API; every Application Synced and Healthy at platform-gitops 580b12c. |
| 50385624235 | Image checks of e87c6ac | Trivy: no HIGH or CRITICAL vulnerability outside the 15 accepted in `.trivyignore`. |
| 50472839494 | Data dump, 1950 to 2026, image e87c6ac | Release `data-2026-12-19` in 3 hours 16 minutes, with no rate-limit retry. The dump of 2026-12-13 took as long: since the standings after every round (formula-insights-api#100) it makes about 1,630 requests, paced under Jolpica's 500 an hour. |
| 50492119037 | Publication restoring the new dump, image e87c6ac | Success in 2 minutes 20 seconds; "Data as of 2026-12-19 13:18 UTC" on CloudFront. The home, season, driver and about pages answer 200 and a missing page 404; the GitHub Pages address shows the page that links to CloudFront. |
| 49913508503 | First publication to CloudFront, started by hand | Success. Every page on CloudFront was byte-identical to the one on GitHub Pages, including the 77 season pages. |
| 49916524801 | Failure drill on CloudFront | Failed as intended; the site on CloudFront was unchanged. |
| 16 runs, 48421134590 to 50453003986 | Scheduled publications, 2026-12-09 to 2026-12-19 | 15 succeeded. 49912417210 (2026-12-16) built the site and deployed it to GitHub Pages, but could not assume the AWS role (see Corrections made). The runs started between 1 minute and 5 hours 18 minutes after their slot, and 19 of the 33 slots of the four-a-day schedule, from 2026-12-11 01:17 to 2026-12-19 01:17 UTC, had no run at all. |

Row counts of the two dumps:

| Table | `data-2026-12-13` | `data-2026-12-19` | Difference |
| --- | --- | --- | --- |
| `alembic_version` | 1 | 1 | 0 |
| `constructors` | 205 | 205 | 0 |
| `constructor_standings` | 924 | 924 | 0 |
| `driver_round_standings` | 35,147 | 35,147 | 0 |
| `drivers` | 820 | 820 | 0 |
| `driver_standing_constructors` | 3,472 | 3,472 | 0 |
| `driver_standings` | 3,131 | 3,131 | 0 |
| `race_results` | 26,379 | 26,379 | 0 |
| `races` | 1,172 | 1,172 | 0 |

No difference: no race was run between the two dumps, the 2026 season having
ended on 2026-12-06, and the importer changes of the sprint (formula-insights-api#89
and #95) wrote the same rows as before.

## Additional work

- **The site grew,** outside the sprint's scope: driver pages and standings
  after every round (ADR-006 amendment, platform-docs#77), drivers by
  nationality, an A-Z of drivers, previous and next races, a points chart, a
  favicon, Open Graph tags, a 404 page and accessibility fixes
  (formula-insights-api#97 to #108), checked in headless Chromium (#99).
- **Promotion became one command:** `scripts/promote.sh` in platform-gitops
  (#39), used for the five promotions after it.
- **Studies and decisions:** race prediction, tyre degradation, driver
  identification from telemetry, one repository or several
  (platform-docs#67, #68, #69, #73), and the Race Tracker replaying past
  races from OpenF1 (ADR-012, platform-docs#72).
- **Outside contributors:** formula-insights-api#118 and #121 (merged), #129
  (merged, closing #123), #122 (waiting for its author) and platform-gitops#45
  (merged, closing #44). formula-insights-api#109 added a contributing guide.
- **Base-image vulnerabilities:** formula-insights-api#91, #120 and #127
  patched or accepted new findings in `python:3.12-slim` (glibc, dpkg,
  shadow-utils, sqlite), each with an expiry date in `.trivyignore`.

## Corrections made

- **The budget alerts reached no one until 2026-12-19.** The local
  `bootstrap/terraform.tfvars` was copied from the example and kept
  `budget-owner@example.com`. The test alert of 2026-12-14 was also sent there;
  it was read as "no spend yet". Once the real address was set, AWS sent a
  verification e-mail: AWS Budgets now delivers through AWS User
  Notifications, which sends nothing to an unverified address. The
  address was verified the same day; the test alert moves to
  platform-infrastructure#17. platform-infrastructure#16 makes `plan` refuse the
  example address and adds the verification to the bootstrap README.
- **The first deploy to CloudFront could not assume its role.** The repository
  uses GitHub's immutable OIDC subject, which carries the owner's and the
  repository's IDs, so the trust policy written from the documented format did
  not match. platform-infrastructure#15 trusts the immutable subject; the
  scheduled run of 2026-12-16 had failed on it.
- **The flat-rate Free plan was not available.** The plan assumed the
  distribution would subscribe to it; accounts on the Free plan cannot. The
  distribution is on pay-as-you-go pricing and stays eligible for the plan
  after the upgrade. The always-free tier covers today's traffic, but each
  publication uploads about 2,200 files, so the S3 requests make the month cost
  about USD 1.30 instead of the USD 0.84 ADR-011 estimated.
- **The account uses an IAM user, not IAM Identity Center,** until the upgrade
  to the paid plan (ADR-011 amendment of 2026-12-12).
- **The image checks failed twice on main,** once on a Docker Hub rate limit
  (rerun) and once on two new HIGH findings in the base image, fixed by
  formula-insights-api#127.

## Carried over

- Receive a test alert from the monthly budget (platform-infrastructure#17).
- Decide whether the historical data dump imports only what changed
  (formula-insights-api#131): it takes about 3 hours 15 minutes since #100.
- Subscribe the distribution to the flat-rate Free plan when the account is
  upgraded to the paid plan, by 2027-06-12 (ADR-011 amendment).
- Redraw the architecture diagram with CloudFront (platform-docs#78).
- Remove the `libzstd1` patch once `python:3.12-slim` ships the fixed package;
  review the accepted base-image CVEs by 2027-01-15.
- Separate database roles for migrations and the application (ADR-007), with
  the first persistent environment.
- Alerting on the SLOs, with the first persistent environment (ADR-009).
- Before the API is exposed through an Ingress, block `/metrics` there or move
  it to a separate port.
- Portuguese and Spanish versions of the site (ADR-010 amendment).
- A live public API next to the static site.
- Colours for historical teams.

No longer carried over: building ADR-011, the publication four times a day,
formula-insights-api#82, and the triage of #78 to #81.

## Lessons

1. **An alert is tested only when someone receives it.** The budget looked
   configured for six days and the first test "passed" with no e-mail, because
   no spend was the expected explanation. A test that cannot fail tells
   nothing; the check now ends with the e-mail in hand.
2. **Check the identity format the provider actually sends.** The OIDC trust
   policy matched GitHub's documentation, not the token of this repository.
   Reading the claims of a real token would have caught it before the first
   deploy.
3. **Four slots a day do not mean four runs a day.** GitHub dropped more than half
   of the scheduled runs and delayed the rest by up to five hours; the site is
   fresher than before, but a review still relies on a run started by hand.
