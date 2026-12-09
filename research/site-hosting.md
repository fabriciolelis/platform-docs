# Where to host the public site: GitHub Pages, S3 and CloudFront, or Lambda

- Issue: platform-docs#53
- Decision: ADR-011 (2026-12-09), option 2 with four publications a day.
- Sources checked: 2026-12-06. Prices are for AWS region US East
  (N. Virginia) unless stated otherwise.

## Summary

**Recommendation:** move the public site to an S3 bucket behind CloudFront,
created with Terraform, and keep the static site and its publications as
ADR-010 defines them. Do not render pages in Lambda. Fix freshness in the
publication schedule, which does not depend on the host.

- The data is late because GitHub starts the scheduled publication late. The
  host does not cause it. Options 1 and 2 have the same freshness. Running
  the publication several times a day fixes most of it for free on any host.
- S3 and CloudFront cost about USD 0.21 a month for this site (arithmetic
  below). It is the first real use of `platform-infrastructure`. It adds no
  database, no running code and no stored secret.
- Lambda rendering costs close to nothing with Neon's free plan. But every
  page then needs Lambda, the database and their quotas to work at request
  time. The renderer would have to be rewritten. With RDS instead of Neon, it
  costs about USD 17.92 a month, 90% of the ADR-004 ceiling.
- Only options 1 and 2 keep the site online when Jolpica, the historical data
  dump or a database is down.

The move needs a new ADR-011; its outline is at the end.

## The question

The public site is about 1,252 static pages (seasons 1950 to 2026). It is on
GitHub Pages at <https://fabriciolelis.github.io/formula-insights-api/>
(ADR-010). A publication renders it in GitHub Actions and takes about a
minute. The publication is scheduled at `17 7 * * *` (07:17 UTC), but GitHub
started it 1 h 51 min late on 2026-12-03 and 8 h 43 min late on 2026-12-04
(Sprint 6 review). The data is from Jolpica, under CC BY-NC-SA 4.0.

The maintainer asked whether AWS should host the site. Hosting on AWS would
also be the first real use of `platform-infrastructure` and Terraform
(ADR-004). This study compares three options on cost, freshness, security,
operations, effort, portfolio value and fit with the ADRs.

### Facts about the site used in the estimates

Measured on 2026-12-06 from the live site with `curl`:

| Item | Value |
| --- | --- |
| Pages | 1,252 (Sprint 6 review: 1 home, 1 about, 1 seasons list, 77 seasons, 1,172 races) |
| Race page | about 20 KB of HTML (19.5 KB for 1950 round 1, 22 KB for 1990 round 5), about 3.3 KB compressed |
| Season page | 28 KB to 49 KB |
| Seasons list | 50 KB, about 3.9 KB compressed |
| Flags | 48 SVG files, 376 KB in all; a race page uses about 16 |
| Whole site | about 27 MB (1,172 × 20 KB + 77 × 40 KB + flags), an estimate from these samples |
| Styles and scripts | CSS is inline in each page; there is no JavaScript |
| Historical data dump | 336 KB (`data-2026-12-05`, PostgreSQL custom format) |
| Cache header from GitHub Pages | `cache-control: max-age=600` |

**Traffic assumed:** 10,000 page views a month, about 330 a day. This is a
generous guess for a portfolio site; nothing measures traffic today. Each view
loads one HTML page and, on the first visit, about 10 flags. That gives about
100,000 requests and 0.3 GB a month (30 KB per view).

## Terms

- **CloudFront:** AWS's content delivery network (CDN). It keeps copies of
  files in data centres near visitors ("edge locations") and fetches them
  from an origin, such as an S3 bucket, when it has no copy.
- **S3 bucket:** AWS's file storage. Here it would hold the pages and stay
  private. Only CloudFront could read it, through origin access control
  (OAC).
- **Lambda function:** code that AWS runs only when a request or an event
  arrives. You pay per request and per time running.
- **Function URL:** an HTTPS address that AWS gives to one Lambda function, so
  a browser can call it directly ([Lambda docs][lambda-url]).
- **Cold start:** the time Lambda spends preparing a new copy of the function
  (downloading code, starting Python, importing libraries) before the first
  request. AWS says it ranges "from under 100 ms to over 1 second"
  ([Lambda docs][lambda-env]).
- **Neon:** a hosted, serverless PostgreSQL. Its compute stops after 5
  minutes without queries and starts again on the next query.
- **OIDC role:** an AWS role that a GitHub Actions job can use for a short
  time without any stored AWS key ([GitHub docs][gh-oidc]).

## The three options

### Option 1: keep GitHub Pages (today)

Nothing changes. `publication.yml` restores the historical data dump into a
PostgreSQL started for the run. It imports the current season with the image
the `local` environment runs and renders every page from that image's API.
`actions/deploy-pages` then publishes the files to GitHub Pages. A failed
publication stops before that step, so the previous publication stays online.

### Option 2: S3 and CloudFront

The same files and the same publication. Only the last step changes: the job
uses an OIDC role to upload the files to a private S3 bucket. Then it clears
CloudFront's copies with one invalidation of `/*`. Terraform in
`platform-infrastructure` creates:

- the bucket;
- the CloudFront distribution with OAC;
- a CloudFront Function that maps `/seasons/2024/` to
  `/seasons/2024/index.html`, because CloudFront's default root object
  applies only to the root of the site ([CloudFront docs][cf-root]);
- the OIDC role;
- the AWS Budget required by ADR-004.

No Lambda is needed.

### Option 3: Lambda renders each page on request

A Lambda function renders each page when a visitor asks for it. It reads a
database that is always reachable: Neon's free plan or RDS. The visitor
reaches the function through a Function URL, or through CloudFront in front
of it. There are no more publications. A second Lambda function runs the
import of the current season. EventBridge Scheduler (AWS's cron service)
starts it on a schedule.

**The renderer cannot be reused as it is.** `web/render.py` renders the whole
site in one pass (`render_site`). It reads only the API's HTTP endpoints and
never the database. Option 3 needs:

- a function that renders one page;
- the API inside the Lambda, called in-process, or new queries straight to
  the database;
- an image in Amazon ECR, because Lambda does not pull images from
  GitHub's registry ([Lambda docs][lambda-image]).

The seasons list alone calls the API 308 times: races, last-race results,
and driver and constructor standings for 77 seasons.

AWS now also offers Lambda Web Functions, which run a normal Python web
application ([Lambda docs][lambda-web]). They bill memory for as long as an
instance lives, including idle time. The pricing page does not state how
long an idle instance lives, so their cost cannot be estimated here
([Lambda pricing][lambda-price]).

## Free tiers checked at the source

- **AWS, new accounts:** new customers from 15 July 2025 get "up to $200 in
  AWS Free Tier credits" ([Secrets Manager pricing][sm-price]). The Free Tier
  page says USD 100 at sign-up and up to USD 100 more for using some
  services.
  - A **Free plan** account "closes on its own 6 months after you open it or
    when your credits run out, whichever comes first", and only some
    services are available ([AWS Free Tier][aws-free]).
  - A **Paid plan** account keeps all services and uses the credits first.
  - The sources disagree on when credits expire: 6 months in the general
    FAQ, 12 months in the Free plan FAQ ([Free Tier FAQ][aws-free-faq]) and
    on the S3 and Secrets Manager pricing pages.

  **Consequence:** a site that must stay online cannot live on a Free plan
  account. Credits run out, so the estimates below ignore them.
- **AWS, older accounts:** the repositories do not say when the AWS account
  was opened. The terms for accounts opened before 15 July 2025 are not
  stated on the pages checked.
- **Always-free offers:** AWS lists "30+ AWS services" as always free within
  monthly limits, on both plans ([AWS Free Tier][aws-free]). The figures
  below come from each service's pricing page:
  - **CloudFront, pay as you go:** "Always free" 1 TB of data out, 10,000,000
    requests and 2,000,000 CloudFront Function calls a month
    ([CloudFront pricing][cf-payg]).
  - **CloudFront flat-rate Free plan:** USD 0 a month for one distribution,
    with 1,000,000 requests, 100 GB of data and 5 GB of S3 storage credit. It
    has "no overage charges" ([CloudFront pricing][cf-price],
    [CloudFront docs][cf-flat]). Above the allowance, delivery "might be
    adjusted" (slower), but nothing is billed. An account can have at most 3
    Free plans.
  - **Lambda:** "one million requests and 400,000 GB-seconds per month". The
    pricing page does not say whether this is permanent
    ([Lambda pricing][lambda-price]).
  - **S3:** no free allowance is stated on the S3 pricing page
    ([S3 pricing][s3-price]).
  - **EventBridge Scheduler:** 14,000,000 invocations a month free
    ([EventBridge pricing][eb-price]).
  - **CloudWatch:** 5 GB of logs and 10 alarm metrics free
    ([CloudWatch pricing][cw-price]).
  - **Systems Manager Parameter Store:** standard parameters "at no
    additional charge" ([Systems Manager pricing][ssm-price]).
  - **AWS Budgets:** monitoring and notifications free of charge
    ([Budgets pricing][budgets-price]).
- **Neon Free plan:** USD 0, "permanent (not a trial)", no credit card
  ([Neon pricing][neon-price]). Limits per project:
  - 100 CU-hours of compute a month (one CU is about 4 GB of memory; the
    smallest compute is 0.25 CU) ([Neon docs][neon-compute]);
  - 1 GB of storage;
  - 5 GB of network transfer.

  When compute hours or transfer run out, the compute is "suspended until
  the next billing period or until you upgrade". The Free plan has no uptime
  SLA ([Neon plans][neon-plans]).
- **GitHub:** standard GitHub-hosted runners are free in public repositories
  ([GitHub Actions billing][gh-billing]). Pages limits: 1 GB per site, a soft
  limit of 100 GB of bandwidth a month, 10 minutes per publication, and no
  stated SLA ([GitHub Pages limits][gh-pages-limits]).

## Cost

The ceiling in ADR-004 is USD 20 a month for AWS. The estimates leave credits
out and use the traffic assumed above.

### Cost of option 1: GitHub Pages

USD 0. Publications use free runners. The site uses 27 MB of the 1 GB limit
and about 0.3 GB of the 100 GB soft bandwidth limit.

### Cost of option 2: S3 and CloudFront

Every publication rewrites every page, because each footer shows the date
the data was taken. So each publication uploads all of about 1,300 files.

| Item | Arithmetic | USD a month |
| --- | --- | --- |
| S3 storage | 0.027 GB × USD 0.023 per GB ([S3 price list][s3-pl]) | 0.0006 |
| S3 uploads | 1,300 files × 30 publications = 39,000 PUT × USD 0.005 per 1,000 | 0.195 |
| S3 reads by CloudFront | at most 1,300 files × 30 days = 39,000 GET × USD 0.0004 per 1,000 (an upper bound per edge location) | 0.016 |
| CloudFront | 100,000 requests and 0.3 GB, within the always-free 10,000,000 requests and 1 TB ([CloudFront pricing][cf-payg]) | 0 |
| CloudFront Function (index pages) | at most 100,000 calls, within the free 2,000,000 | 0 |
| Invalidations | 30 paths (`/*` counts as one path) within 1,000 free ([CloudFront docs][cf-inval]) | 0 |
| Data from S3 to CloudFront | free ([S3 pricing][s3-price]) | 0 |
| AWS Budget and alerts | free ([Budgets pricing][budgets-price]) | 0 |
| Terraform state bucket | a few KB | about 0 |
| **Total** | | **about 0.21** |

Four publications a day (see Freshness) multiply uploads and reads by four:
USD 0.78 + USD 0.06, a total of about USD 0.84.

**Worst case.** A flood of requests is billed with pay-as-you-go pricing:
50,000,000 requests a month would cost (50,000,000 − 10,000,000) ÷ 10,000 ×
USD 0.01 = USD 40 for requests alone. The flat-rate Free plan has no overage
charges. Subscribing the distribution to it removes that risk; S3 uploads
are still billed. Terraform can manage the subscription: the AWS provider
added `aws_pricingplanmanager_subscription` in version 6.69.0
(14 October 2026, [provider changelog][tf-changelog]).

### Cost of option 3: Lambda with Neon

Assumptions:

- 512 MB of memory;
- 0.2 s per request when warm (not measured: the seasons list needs about
  300 queries);
- no CloudFront cache, so every request, flags included, calls the function;
- 300 s per import of the current season, a margin over ADR-006's pacing
  (about 15 requests at 18 a minute).

| Item | Arithmetic | USD a month |
| --- | --- | --- |
| Lambda requests | 100,000 × USD 0.20 per million ([Lambda price list][lambda-pl]) | 0.02 (0 within the free tier) |
| Lambda compute, pages | 100,000 × 0.2 s × 0.5 GB = 10,000 GB-s × USD 0.0000166667 | 0.17 (0 within the free tier) |
| Lambda compute, import | 30 runs × 300 s × 0.5 GB = 4,500 GB-s | 0.08 (0 within the free tier) |
| EventBridge Scheduler | 30 invocations, within 14,000,000 free | 0 |
| ECR image | about 0.2 GB (not measured) × USD 0.10 per GB ([ECR pricing][ecr-price]) | 0.02 |
| Database password | SSM standard parameter | 0 |
| CloudWatch logs | about 1 KB per request × 100,000 = 0.1 GB, within 5 GB | 0 |
| Neon Free plan | within its quotas, see below | 0 |
| **Total** | | **0.02 to 0.29** |

**Neon's quota is the real limit, not cost.** The compute stays on for 5
minutes after each query. 330 views a day spread over the day would keep it
on almost all the time: 0.25 CU × 24 h × 30 days = 180 CU-hours, nearly twice
the free 100. The site would then go down until the next month. 100 views a
day, each waking it alone, come to 100 × 5 min × 30 × 0.25 CU = 62.5
CU-hours. A crawler that
reads every page once a day can keep the compute awake for hours.

**Neon's paid Launch plan** charges USD 0.106 per CU-hour
([Neon pricing][neon-price]). Always on, that is 0.25 × 730 h × 0.106 =
USD 19.35 a month. Neon is not AWS, so it falls outside the letter of
ADR-004, but it is still project spend.

### Cost of option 3 with RDS instead of Neon

| Item | Arithmetic | USD a month |
| --- | --- | --- |
| db.t4g.micro, PostgreSQL, Single-AZ | USD 0.016 per hour × 730 h ([RDS price list][rds-pl]) | 11.68 |
| Storage, gp3 | 20 GB (assumed allocation) × USD 0.115 | 2.30 |
| Public IPv4 address | USD 0.005 per hour × 730 h ([VPC price list][vpc-pl]) | 3.65 |
| Lambda and the rest | as above | 0.29 |
| **Total** | | **about 17.92** |

Without a public address, the database needs a private network. The import
function then needs a NAT gateway to reach Jolpica, which the time-boxed lab
design forbids. At USD 17.92, the 80% alert (USD 16) of
`runbooks/aws-cost-control.md` would fire every month. The runbook would then
stop every other AWS experiment. T-series instances can also add CPU-credit
charges of USD 0.075 per vCPU-hour ([RDS pricing][rds-price]). The RDS page
says new accounts get 750 free hours "for one year". It does not say how
this fits the 2025 credit model.

### Cost summary

| | Option 1 | Option 2 | Option 3, Neon | Option 3, RDS |
| --- | --- | --- | --- | --- |
| USD a month, assumed traffic | 0 | about 0.21 | 0.02 to 0.29 (Neon 0) | about 17.92 |
| Share of the USD 20 ceiling | 0% | 1% | under 2% | 90% |
| Request flood | GitHub may stop serving | capped with the flat-rate Free plan | capped only by reserved concurrency; Neon quota runs out | same as Neon, plus RDS load |

## Freshness

The data on the site can be "most of a day old" for three reasons:

- the publication runs only once a day;
- GitHub starts scheduled runs late. Its docs say the `schedule` event "can
  be delayed during periods of high loads", and that queued jobs may be
  dropped ([GitHub docs][gh-schedule]);
- the data changes only when a race or a correction happens. That is about
  24 weekends a year; on other days a late publication shows the same data.

| | How new data reaches the visitor | Delay after a race |
| --- | --- | --- |
| Option 1 | Next publication; GitHub caches pages for 10 minutes (`max-age=600`) | up to 1 day plus GitHub's start delay (up to 8 h 43 min seen) |
| Option 2 | Next publication, then an invalidation clears CloudFront | same as option 1: the publication still runs in GitHub Actions |
| Option 3 | Next import; the next request reads the database | up to the import interval plus any CloudFront cache time |

EventBridge Scheduler has an option to run at the exact time (flexible time
window `OFF`). Its docs do not state how late a run can start
([EventBridge docs][eb-flex]).

**What fixes freshness on any host:**

- **More publications.** Schedule several a day, for example
  `17 1,7,13,19 * * *`. Each takes about a minute on a free runner and sends
  about 15 requests to Jolpica, far under ADR-006's 450 an hour. A late or
  dropped run is then covered by the next one, at most 6 hours later.
- **An external trigger.** An EventBridge schedule could call GitHub's
  `workflow_dispatch` API. It would need a GitHub token stored in AWS: a new
  credential for little gain over more frequent runs.

## Security

| | Option 1 | Option 2 | Option 3 |
| --- | --- | --- | --- |
| What is public | Static files; the historical data dump (Release) | Static files through CloudFront; the bucket stays private (OAC) | The function (Function URL or CloudFront); the database endpoint on the internet |
| Code running for visitors | None | One CloudFront Function (path rewrite) | The renderer and the API code, on every request |
| Credentials | `GITHUB_TOKEN` with `pages: write` and `id-token: write` in the publication's deploy job only; none stored | OIDC role, limited to the publication job of this repository and to writing one bucket and invalidating one distribution; no stored AWS key; maintainer's AWS sign-in with MFA (lab design) | Same as option 2, plus three database roles (migration, import, read-only) whose passwords live in SSM Parameter Store or Secrets Manager (USD 0.40 per secret a month, [Secrets Manager pricing][sm-price]); a Neon API key if Terraform manages Neon |
| Block `/metrics` (carried over) | Not needed: no API is public | Not needed | Needed: the API inside the function must not route `/metrics` |
| Separate database roles (ADR-007, carried over) | Not needed: the database lives only for the run | Not needed | Needed: the first long-lived database |
| Alerting (ADR-009, carried over) | GitHub's failed-run email | GitHub's email plus AWS Budget alerts | Needed for the live path: CloudWatch alarms on errors and duration (10 free) |

A Function URL with auth type `NONE` lets anyone call the function directly,
bypassing any cache ([Lambda docs][lambda-url]). Putting CloudFront in front
with OAC requires auth type `AWS_IAM` ([CloudFront docs][cf-lambda-oac]).
Reserved concurrency caps the number of copies running at once; above the
cap, the URL returns `429` ([Lambda docs][lambda-url]). That limits the bill
but turns a flood into an outage.

The import function would call Jolpica from a shared AWS address. ADR-006
already retries a `429` because Jolpica's limits may be "shared by IP".

## Operations

**What happens when something fails:**

| Failure | Option 1 | Option 2 | Option 3 |
| --- | --- | --- | --- |
| Jolpica down | Publication fails; previous publication stays online | Same as option 1 | Import fails; pages keep showing the last imported data |
| Historical data dump unavailable | Publication fails; site stays | Same | Not used after the first load |
| Database down, or Neon quota used up | No lasting database; the site is unaffected | Same | Every page not in a CDN cache fails; `stale-if-error` serves cached copies for a while, but at low traffic most pages are not cached ([CloudFront docs][cf-expire]) |
| Publication fails halfway through uploading | Not applicable: Pages receives the site as one artifact | Some pages new, some old, until the next publication; only pages of the current season differ | No publications |
| Bad image promoted to `local` | Publication fails its checks, or publishes the bad pages until the next one | Same | The function code is a separate rollout; it can break every page at once |
| Host outage | Site down; no SLA ([GitHub Pages limits][gh-pages-limits]) | Site down; no uptime SLA on the flat-rate Free plan ([CloudFront docs][cf-flat]) | Site down if Lambda, the region or Neon is down; Neon Free has no SLA ([Neon plans][neon-plans]) |

**Which options keep the site online when the data source or the database is
down:**

- Options 1 and 2 do, always: the pages are files, and visitors never reach
  Jolpica, the dump or a database.
- Option 3 survives a Jolpica outage, because it serves the last import. It
  does not survive a database outage.

**Cold starts (option 3).**

- Lambda cold starts take "from under 100 ms to over 1 second". They are more
  common for functions called rarely, like this one ([Lambda docs][lambda-env]).
- A sleeping Neon compute adds "a few hundred milliseconds"
  ([Neon docs][neon-s2z]).
- A container image that is not called for weeks becomes `Inactive`. Lambda
  rejects its first call while it prepares the image again
  ([Lambda docs][lambda-image]).

The first visitor after a quiet spell would wait one to a few seconds, or
get an error.

**Day-to-day running:**

- Option 1: nothing to run.
- Option 2: the monthly cost review in the runbook, and a check that Terraform
  shows no drift.
- Option 3: Neon quotas, database migrations on a long-lived database
  (ADR-007), the function image in ECR, alarms, and a runtime that serves
  every request.

## Effort

The author's estimates, not measured:

| | To build | To keep running |
| --- | --- | --- |
| Option 1 | None. More publications a day: one line in `publication.yml` | None |
| Option 2 | 3 to 5 days: the ADR-004 checklist (Budget, alerts with a test notification, tags, Terraform state), Terraform for the bucket, distribution, OAC, CloudFront Function, flat-rate subscription and OIDC role, the change to `publication.yml`, a failure drill, and the switch of address | Monthly cost review; provider and action upgrades |
| Option 3 | 2 to 3 weeks: everything in option 2 except the bucket, plus a per-page renderer, a Lambda image and its delivery pipeline, the import function and schedule, Neon roles and migrations, secrets, alarms, and load tests of the seasons list | Database and quota monitoring, migrations, image updates, alarm follow-up |

The address changes with options 2 and 3, to a `*.cloudfront.net` name or a
custom domain. A custom domain needs DNS, which this study did not price.
The old address can point to the new one through a small page that links
or redirects there.

## Portfolio value

- **Option 1:** shows a delivery path: the site comes from the image the
  `local` environment runs, with provenance verified at promotion. It does
  not show cloud infrastructure.
- **Option 2:** shows Terraform applied to real, always-on resources:
  - OIDC with no stored AWS keys;
  - cost controls with evidence (Budget, alerts, a flat-rate plan with no
    overage);
  - a private bucket behind a CDN;
  - tagging, and a teardown that has been tried.

  The pattern is common, so it is not novel. But it is the evidence that
  ADR-004 and the lab design ask for, and it can be checked at little cost.
- **Option 3:** shows serverless compute, a managed database, secrets and
  CloudWatch alarms, so more surface. But it runs outside the
  Kubernetes-and-GitOps path that is the centre of the platform, and its
  weak points (cold starts, free quotas) would be visible to every visitor.

## Fit with the ADRs

| ADR | Option 1 | Option 2 | Option 3 |
| --- | --- | --- | --- |
| ADR-004: USD 20, Terraform only, controls before any apply | Out of scope (its 2026-11-28 amendment) | Fits: about 1% of the ceiling, all in Terraform; the checklist in `runbooks/aws-cost-control.md` must be done first; the amendment of 2026-11-28 must be replaced | With Neon: AWS part fits, but Neon is outside Terraform-on-AWS and outside the budget; with RDS: 90% of the ceiling, and against the lab design's ban on RDS |
| Lab design (`aws-time-boxed-validation-environment.md`) | Not affected | Conflicts: it "does not authorize a persistent AWS environment"; the site is not an environment (glossary), but its resources stay on, so the design must say so | Conflicts more: an always-on runtime and database |
| ADR-008: GitOps for environments | Not affected: the site is not an environment | Not affected: infrastructure by Terraform, files pushed by the publication as today | The function becomes a running service outside Argo CD; either a new kind of environment or an exception to ADR-008 |
| ADR-010: static site, publication, data dump | Fits | Fits, except its hosting bullet | Reverses it: no static site, no publications; the glossary terms "public site" and "publication" change |
| ADR-007: migrations and roles | Not affected | Not affected | Separate roles become required now |
| ADR-009: observability, alerting later | Not affected | Not affected | Alerting needed now, outside Prometheus |

## Recommendation

**Choose option 2:** S3 and CloudFront, with Terraform, keeping the static
site and its publications. In the same change, schedule the publication
several times a day.

**Reasons:**

- It answers both reasons behind the issue. Freshness improves through the
  schedule, and AWS gets its first real use, with Terraform.
- The site keeps running when Jolpica, the dump or any database is down,
  exactly as today.
- It costs about USD 0.21 a month. The flat-rate Free plan removes the bill
  from a request flood.
- It needs no database, no secret and no new running code. The items carried
  over (block `/metrics`, separate roles, alerting) stay tied to the first
  public API and the first persistent environment.
- It changes one bullet of ADR-010 and the lab design's scope. It does not
  change the model of a static site.

**When this would be wrong:**

- **The AWS account is on the Free plan, or nobody will run the ADR-004
  controls.** A Free plan account closes after 6 months at most, and the
  controls are what make AWS safe here. Without them, stay on GitHub Pages
  and only add the extra publications.
- **The site must show results within minutes of a race, or per-visitor
  content.** That needs a live API (deferred on 2026-11-28) or option 3.
  It should be decided with the first persistent environment, not for
  hosting alone.
- **Portfolio value counts for little.** Then option 1 with more frequent
  publications gives the same freshness for no work.

Option 3 is not recommended. It is the most work and it makes every page
depend on a database and free quotas. Its main gain, fresher data, comes
cheaper from the schedule.

## Outline of the ADR the change needs

A new **ADR-011**, because the change replaces a decision of ADR-010 and an
amendment of ADR-004, and brings the first AWS resources. Amending ADR-010
alone would hide that.

- **Title:** Host the public site on S3 and CloudFront, created with
  Terraform.
- **Context:**
  - publications start hours late (Sprint 6 review);
  - this study;
  - the wish for a first real use of `platform-infrastructure`;
  - ADR-004's amendment of 2026-11-28 kept the site off AWS.
- **Decision:**
  - a private S3 bucket and one CloudFront distribution on the flat-rate
    Free plan, with OAC and a CloudFront Function for index pages, all in
    `platform-infrastructure`;
  - the publication uploads with an OIDC role limited to this repository,
    this bucket and this distribution, then invalidates `/*`;
  - the publication runs four times a day;
  - the address chosen (CloudFront default name or a custom domain);
  - GitHub Pages stays until the new site is verified, then shows a link to
    the new address.
- **What stays:**
  - the rest of ADR-010: static pages, the publication steps, the
    historical data dump, the licence;
  - a failed publication leaves the previous one online.
- **Alternatives:** GitHub Pages with more publications; Lambda rendering
  with Neon or RDS; Cloudflare Pages (already rejected in ADR-010).
- **Consequences:**
  - ADR-004's amendment of 2026-11-28 is superseded;
  - the lab design and `runbooks/aws-cost-control.md` must allow these
    always-on resources;
  - the ADR-004 checklist runs before the first apply;
  - Terraform state and its backend come first;
  - the site's address changes;
  - a failure drill is repeated on the new host;
  - the review records the cost of the first month.

## Sources

Checked on 2026-12-06.

- AWS Free Tier: <https://aws.amazon.com/free/>
- AWS Free Tier FAQ: <https://aws.amazon.com/free/free-tier-faqs/>
- CloudFront pricing (flat-rate plans):
  <https://aws.amazon.com/cloudfront/pricing/>
- CloudFront pay-as-you-go pricing:
  <https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/>
- CloudFront flat-rate plans (docs):
  <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html>
- CloudFront invalidation pricing:
  <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PayingForInvalidation.html>
- CloudFront default root object:
  <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html>
- CloudFront cache expiration and stale content:
  <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html>
- CloudFront OAC for Lambda function URLs:
  <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-lambda.html>
- S3 pricing: <https://aws.amazon.com/s3/pricing/>
- S3 price list, US East, published 2026-11-29:
  <https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-east-1/index.json>
- Lambda pricing: <https://aws.amazon.com/lambda/pricing/>
- Lambda price list, US East, published 2026-11-25:
  <https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/us-east-1/index.json>
- Lambda function URLs:
  <https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html>
- Lambda execution environment and cold starts:
  <https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html>
- Lambda container images:
  <https://docs.aws.amazon.com/lambda/latest/dg/images-create.html>
- Lambda Web Functions:
  <https://docs.aws.amazon.com/lambda/latest/dg/web-functions.html>
- ECR pricing: <https://aws.amazon.com/ecr/pricing/>
- EventBridge pricing: <https://aws.amazon.com/eventbridge/pricing/>
- EventBridge Scheduler flexible time windows:
  <https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-flexible-time-windows.html>
- CloudWatch pricing: <https://aws.amazon.com/cloudwatch/pricing/>
- Systems Manager pricing: <https://aws.amazon.com/systems-manager/pricing/>
- Secrets Manager pricing: <https://aws.amazon.com/secrets-manager/pricing/>
- AWS Budgets pricing:
  <https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/>
- RDS for PostgreSQL pricing: <https://aws.amazon.com/rds/postgresql/pricing/>
- RDS price list, US East, published 2026-12-02:
  <https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv>
- VPC price list (public IPv4), US East:
  <https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/us-east-1/index.csv>
- Terraform AWS provider changelog:
  <https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md>
- Neon pricing: <https://neon.com/pricing>
- Neon plans: <https://neon.com/docs/introduction/plans>
- Neon scale to zero: <https://neon.com/docs/introduction/scale-to-zero>
- Neon compute sizes: <https://neon.com/docs/manage/computes>
- GitHub Actions `schedule` event:
  <https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule>
- GitHub Actions billing:
  <https://docs.github.com/en/billing/concepts/product-billing/github-actions>
- GitHub Pages limits:
  <https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits>
- GitHub OIDC with AWS:
  <https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws>

Not stated in the sources checked:

- the terms for AWS accounts opened before 15 July 2025;
- whether Lambda's free tier is permanent;
- when AWS credits expire (the sources disagree: 6 or 12 months);
- how late EventBridge Scheduler can start a run;
- how long a Lambda Web Function instance lives when idle;
- an uptime SLA for GitHub Pages or the CloudFront flat-rate Free plan.

[aws-free]: https://aws.amazon.com/free/
[aws-free-faq]: https://aws.amazon.com/free/free-tier-faqs/
[cf-price]: https://aws.amazon.com/cloudfront/pricing/
[cf-payg]: https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/
[cf-flat]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html
[cf-inval]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PayingForInvalidation.html
[cf-root]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html
[cf-expire]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html
[cf-lambda-oac]: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-lambda.html
[s3-price]: https://aws.amazon.com/s3/pricing/
[s3-pl]: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-east-1/index.json
[lambda-price]: https://aws.amazon.com/lambda/pricing/
[lambda-pl]: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/us-east-1/index.json
[lambda-url]: https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html
[lambda-env]: https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html
[lambda-image]: https://docs.aws.amazon.com/lambda/latest/dg/images-create.html
[lambda-web]: https://docs.aws.amazon.com/lambda/latest/dg/web-functions.html
[ecr-price]: https://aws.amazon.com/ecr/pricing/
[eb-price]: https://aws.amazon.com/eventbridge/pricing/
[eb-flex]: https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-flexible-time-windows.html
[cw-price]: https://aws.amazon.com/cloudwatch/pricing/
[ssm-price]: https://aws.amazon.com/systems-manager/pricing/
[sm-price]: https://aws.amazon.com/secrets-manager/pricing/
[budgets-price]: https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/
[rds-price]: https://aws.amazon.com/rds/postgresql/pricing/
[rds-pl]: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv
[vpc-pl]: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/us-east-1/index.csv
[tf-changelog]: https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md
[neon-price]: https://neon.com/pricing
[neon-plans]: https://neon.com/docs/introduction/plans
[neon-s2z]: https://neon.com/docs/introduction/scale-to-zero
[neon-compute]: https://neon.com/docs/manage/computes
[gh-schedule]: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule
[gh-billing]: https://docs.github.com/en/billing/concepts/product-billing/github-actions
[gh-pages-limits]: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
[gh-oidc]: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
