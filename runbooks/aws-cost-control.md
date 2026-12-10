# AWS cost-control runbook

## Purpose

This runbook protects the Formula Insights project from unplanned AWS spend. It
implements the guardrails required by ADR-004 before any AWS environment is
provisioned. The approved environment shape and lifecycle are defined in
[`aws-time-boxed-validation-environment.md`](../architecture/aws-time-boxed-validation-environment.md).

Two kinds of AWS resources are allowed:

- **The `dev` lab:** time-boxed sessions, destroyed in the same session, tagged
  `environment = dev` with an `expires-at` time.
- **The public site of ADR-011:** a fixed list of always-on resources (the
  Terraform state bucket, the budget and its alerts, the site bucket, the
  CloudFront distribution, the CloudFront Function and the OIDC role), tagged
  `environment = public-site` without `expires-at`. The list, its rules and
  its teardown are in the lab design's
  [always-on section](../architecture/aws-time-boxed-validation-environment.md#always-on-public-site-resources).

## Approved cost boundary

| Control | Decision |
| --- | --- |
| Monthly ceiling | USD 20 per calendar month |
| Budget owner | Fabricio Lelis |
| Billing currency | USD |
| Scope | All Formula Insights AWS resources in the selected AWS account |
| Provisioning method | Terraform only |
| Exception | Further spend requires explicit approval recorded in the relevant pull request or issue |

The ceiling is a stop-and-review control, not a target to spend.

## Required controls before provisioning

1. Create an AWS Budget for USD 20 on actual monthly cost.
2. Configure notifications to the budget owner at 50%, 80%, and 100%.
3. Verify that each notification destination receives a test notification.
4. Ensure Terraform applies the required project, environment, managed-by, and
   owner tags to every supported resource. `dev` lab resources also carry
   `expires-at`; public site resources carry `environment = public-site` and
   no `expires-at`. Activate `environment` as a cost allocation tag in the
   Billing console, so Cost Explorer can filter by it.
5. Record the AWS account, region, budget identifier, notification
   destinations, planned session duration (lab only), and expected cost in the
   implementation pull request. Do not record secrets.
6. Keep the teardown commands and resource inventory with the relevant Terraform
   environment documentation.
7. Confirm the proposed infrastructure conforms to the time-boxed validation
   design, or is on the list of always-on public site resources. A topology
   change, or a new always-on resource, requires a new cost review.

No Terraform apply may create billable AWS resources until this checklist is
complete and reviewed.

## Public site cost estimate

Region eu-north-1 (Europe, Stockholm), prices checked on 2026-12-10 in the AWS
price lists for [S3][s3-pl-eun1] and [data transfer][dt-pl-eun1] (both
published 2026-12-10). The eu-north-1 prices for the items below are the same
as the US East prices used in `research/site-hosting.md`.

| Price | eu-north-1 |
| --- | --- |
| S3 Standard storage, first 50 TB | USD 0.023 per GB-month |
| PUT, COPY, POST or LIST requests | USD 0.005 per 1,000 |
| GET and all other requests | USD 0.004 per 10,000 (USD 0.0004 per 1,000) |
| Data from S3 to CloudFront | USD 0 per GB |

Traffic and publication assumptions are those of the hosting study: about
1,300 files and 0.027 GB per publication, every file uploaded each time,
four publications a day (`17 1,7,13,19 * * *`), 30 days a month, and 100,000
visitor requests a month.

| Item | Arithmetic | USD a month |
| --- | --- | --- |
| S3 storage | 0.027 GB × USD 0.023 | 0.0006 |
| S3 uploads | 1,300 files × 4 × 30 = 156,000 PUT × USD 0.005 per 1,000 | 0.78 |
| S3 reads by CloudFront | 156,000 GET × USD 0.0004 per 1,000 (an upper bound per edge location) | 0.06 |
| Data from S3 to CloudFront | free | 0 |
| CloudFront requests, transfer and Function | within the flat-rate Free plan's 1,000,000 requests and 100 GB, with no overage charges ([CloudFront flat-rate plans][cf-flat]) | 0 |
| Invalidations | 120 paths (`/*` counts as one) within 1,000 free ([CloudFront docs][cf-inval]) | 0 |
| AWS Budget and alerts | free ([Budgets pricing][budgets-price]) | 0 |
| Terraform state bucket | a few KB and a few requests per apply | about 0 |
| **Total** | | **about 0.84** |

The estimate is below the USD 5 limit set in the
[Sprint 8 plan](../sprints/sprint-8-plan.md), so the first `terraform apply`
does not need to go back to the budget owner for cost. The review of the
sprint that builds the site records the first month's bill against this
estimate.

## Threshold response

### 50% — USD 10

- Review the AWS Cost Explorer breakdown and resource inventory.
- Confirm that the spend corresponds to an approved experiment.
- Check whether idle resources can be stopped or destroyed.
- Add the finding to the active issue or pull request.

### 80% — USD 16

- Stop starting new billable experiments.
- Identify the resources responsible for the increase.
- Schedule teardown of nonessential resources.
- Decide whether the work can continue locally for the rest of the month.
- Escalate to the budget owner before any cost-increasing change.

### 100% — USD 20

- Stop nonessential workloads immediately.
- Run the documented Terraform destroy procedure for the affected environment,
  after confirming its exact target and state. Stop the `dev` lab first.
  The public site follows the teardown steps in the lab design's always-on
  section, unless the budget owner approves further spend.
- Preserve only resources explicitly approved as necessary for investigation.
- Record the cause, estimated final monthly cost, and teardown result.
- Resume billable work only after the budget owner gives explicit approval.

## Emergency teardown procedure

1. Confirm the AWS account, region, Terraform workspace, and environment root.
2. Run a read-only Terraform plan to identify the exact resources targeted for
   deletion.
3. Stop or disable workload sources first: scheduled jobs, deployments, test
   runners, and any externally triggered automation.
4. Run the environment's reviewed Terraform destroy command.
5. Verify in AWS Cost Explorer and the provider console that billable resources
   are gone or intentionally retained.
6. Update the resource inventory and record the result in the incident or
   tracking issue.
7. If the teardown did not complete, keep the workload disabled and open a
   follow-up issue with the remaining resources and owner.

## Monthly review

Before beginning a new month of AWS work, review the prior month's actual cost,
remaining resources, and teardown evidence. Compare the public site's cost
(`environment = public-site` in Cost Explorer) with the estimate above.
Adjust the ceiling only through a reviewed documentation change and explicit
approval.

[s3-pl-eun1]: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/eu-north-1/index.json
[dt-pl-eun1]: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/eu-north-1/index.json
[cf-flat]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html
[cf-inval]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PayingForInvalidation.html
[budgets-price]: https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/
