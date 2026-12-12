# Sprint 8 plan

- Period: 2026-12-10 to 2027-01-06 (4 weeks, over the holidays)
- Status: planned
- Tracking: `Sprint 8` milestone in platform-docs, formula-insights-api,
  platform-gitops and platform-infrastructure

## Goal

The public site is served from S3 and CloudFront, created with Terraform in a
new AWS account under the ADR-004 controls, and published four times a day; a
partial import no longer stops a publication, and the site says when standings
lag the results.

The scope was decided in a planning session on 2026-12-09, from the Sprint 7
review and the architecture review of the same day. The spec is
platform-docs#62.

## Scope

| # | Item | Issue | Acceptance criteria (summary) |
| --- | --- | --- | --- |
| 1 | AWS account and access | platform-infrastructure#5 | A new AWS account, on the Free plan until an upgrade before 2027-06-12 (ADR-011 amendment of 2026-12-12); one IAM user with MFA and no access keys, used through `aws login`; the root user has MFA and no access keys. |
| 2 | Allow the always-on site resources | platform-docs#63 | The lab design and `runbooks/aws-cost-control.md` allow the bucket, distribution, function and role of ADR-011, with their tags; S3 prices in eu-north-1 are checked at the source and the monthly estimate is recorded. |
| 3 | Terraform state and cost controls | platform-infrastructure#6 | A bootstrap configuration creates the state bucket (versioned, encrypted, `use_lockfile`) and the AWS Budget of USD 20 with e-mail alerts at 50, 80 and 100%; a test alert is received; the ADR-004 checklist is complete in the pull request. |
| 4 | Checks for Terraform | platform-infrastructure#7 | CI runs `terraform fmt -check`, `validate`, TFLint and a configuration scan on every pull request. |
| 5 | Site infrastructure | platform-infrastructure#8 | Private bucket, one CloudFront distribution with OAC on the flat-rate Free plan, the CloudFront Function for index pages, and the OIDC role limited to the publication of formula-insights-api, this bucket and this distribution. |
| 6 | Publish to S3 | formula-insights-api#86 | The publication uploads to the bucket and invalidates `/*`, next to the GitHub Pages deployment; a failure drill on the new host leaves the previous site online. |
| 7 | Publication four times a day | formula-insights-api#87 | The schedule is `17 1,7,13,19 * * *`. |
| 8 | Switch the address | formula-insights-api#88 | After item 6 is verified, the GitHub Pages site shows only a link to the CloudFront address; READMEs and the about page name the new address. |
| 9 | Partial import | formula-insights-api#84 | Exit codes 0/1/2/3, `--summary`, the publication accepts 3 (ADR-006 amendment of 2026-12-09). |
| 10 | Standings lag note | formula-insights-api#85 | Standings rows carry `round`; the season page shows "Standings after round N" only when standings lag the results. |
| 11 | A failed import fails its step | formula-insights-api#82 | Fixed by the maintainer. |
| 12 | One failure per validator fixture | platform-gitops#32 | `test-validate.sh` fails a case whose output has a `FAIL:` line other than the expected one. |
| 13 | Coding standards for platform-gitops | platform-gitops#33 | `CODING_STANDARDS.md` holds the rule that a change to a `validate.sh` rule updates the two passages of `SPEC.md` that list the checks. |
| 14 | Sprint close runbook | platform-docs#64 | `runbooks/sprint-close.md` describes promotion, data dump, row-count comparison, publication and review; the comparison script lives in `formula-insights-api/scripts/`. |
| 15 | Triage of the feature ideas | formula-insights-api#78 to #81 | Each idea is closed, kept for later, or turned into a ready issue, with the reason in a comment. |
| 16 | Promotion, publication and review | platform-docs#65 | The exit criteria below, with evidence in `reviews/sprint-8-review.md`. |

## Order

- Item 1 comes first and only the maintainer can do it; items 3 and 5 wait for
  it.
- Item 2 is merged before any `terraform apply` (ADR-011: the lab design and
  the runbook must allow the resources first). Item 3 comes before item 5.
- Item 6 needs item 5; item 8 needs item 6 verified on the new host.
- Items 7, 9 to 15 are independent of the AWS work and can run in any order.
- Item 16 comes last: promote the image with items 6, 7, 9 and 10, run a
  publication on the new host, and write the review.

## Decisions

- **Region:** eu-north-1 (Stockholm) for the state bucket and the site
  bucket. CloudFront and AWS Budgets are global.
- **Terraform state:** an S3 bucket with native locking (`use_lockfile`), no
  DynamoDB table. A small bootstrap configuration creates it with local state,
  then moves its own state into the bucket.
- **Who applies:** the maintainer, from the laptop, through an IAM user
  signed in with `aws login` (an IAM Identity Center profile after the
  upgrade to the paid plan; ADR-011 amendment of 2026-12-12). CI only checks
  and plans. The root user is never used for
  work and has no access keys.
- **Budget alerts:** e-mail to the budget owner.
- **Layout and tags:** the state lives under `bootstrap/` and the site under
  `environments/public-site/` in platform-infrastructure. The site's resources
  carry `environment = public-site` and no `expires-at`, because ADR-011 makes
  them always on; the time-boxed `dev` lab keeps its rules.
- **Address:** CloudFront's default `*.cloudfront.net` name (ADR-011).

## Out of scope

- A custom domain, an ACM certificate and DNS.
- Portuguese and Spanish versions of the site (after the address changes).
- The time-boxed `dev` K3s lab and any Kubernetes in AWS.
- Applying Terraform from CI.
- The `libzstd1` patch: the base image still ships the unfixed package; the
  review of accepted base-image CVEs is due 2027-01-15, after this sprint.
- Building any of the feature ideas #78 to #81.

## Exit criteria

- Every scope item is merged with CI green, and item 1 is done.
- The ADR-004 checklist is complete, with the test alert received, before the
  first billable resource.
- The public site is served from CloudFront, published by a run of the new
  schedule, and the GitHub Pages site links to it.
- A failure drill on the new host leaves the previous site online.
- The first bill or Cost Explorer reading is recorded in the review.
- The Sprint 8 review is written, with the run evidence.

## Risks

- **The account is not ready:** item 1 depends on the maintainer and on AWS
  verifying the account. If it is not done in the first week, items 3, 5, 6
  and 8 move to Sprint 9 and the rest of the sprint goes on.
- **Region prices:** the hosting study priced US East (N. Virginia). Item 2
  checks eu-north-1 before the first apply; a monthly estimate above USD 5
  goes back to the maintainer.
- **Flat-rate plan in Terraform:** the subscription resource is recent (AWS
  provider 6.69.0). If it does not work, the plan is subscribed in the console
  and recorded as a documented exception to "Terraform only", or the move
  waits.
- **Holidays:** four weeks at a lower pace; the review is planned for the first
  days of January.
