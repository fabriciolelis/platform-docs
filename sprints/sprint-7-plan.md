# Sprint 7 plan

- Period: 2026-12-06 to 2026-12-19 (2 weeks)
- Status: planned
- Tracking: `Sprint 7` milestone in platform-docs, formula-insights-api, and platform-gitops

## Goal

The maintainer decides where the public site is hosted and whether F1DB feeds
the historical data, and the platform carries no stale patch, no carried-over
audit cleanup, and no way for a new workload to run as root unnoticed.

The scope was decided in a planning session on 2026-12-05, from the Sprint 6
review. The spec is platform-docs#55.

## Scope

| # | Item | Issue | Acceptance criteria (summary) |
| --- | --- | --- | --- |
| 1 | Study: where to host the public site | platform-docs#53 | `research/site-hosting.md` answers every point for each option; the decision is in a merged ADR or amendment. |
| 2 | Study: F1DB as a source of historical data | platform-docs#47 | `research/f1db.md` answers the issue's questions; the decision is in a merged ADR or amendment. |
| 3 | Merge the three pagination loops | formula-insights-api#30 | One pagination loop in the Jolpica client; no change to the imported data. |
| 4 | Merge the standings import | formula-insights-api#31 | Driver and constructor standings share one import path; no change to the imported data. |
| 5 | Reuse the app's engine in migrations | formula-insights-api#32 | `migrations/env.py` uses the app's database engine. |
| 6 | Remove the `zlib1g` patch | formula-insights-api#73 | The Dockerfile patches only `libzstd1`; the image scan reports no new CVE. |
| 7 | Validator rule for non-root and a read-only root filesystem | platform-gitops#29 | `validate.sh` fails on a workload without `runAsNonRoot: true` or a container without `readOnlyRootFilesystem: true`, with fixtures. |
| 8 | Promotion, dump, publication and review | platform-docs#56 | The exit criteria below, with evidence in `reviews/sprint-7-review.md`. |

## Order

Items 1 to 7 are independent. Item 8 comes last: promote the image with items
3 to 6, renew the historical data dump and compare it with
`data-2026-12-05`, run a publication, and write the review.

## Decisions

- A study ends with the maintainer's decision recorded in an ADR or an
  amendment. "Keep it as it is" is a valid decision and is recorded too.
- Studies live in a new `research/` folder, separate from the decisions in
  `adr/`.
- No code and no AWS resources come from the studies in this sprint.
- formula-insights-api#30 to #32 are no longer optional: they had been carried
  over since the October audit.

## Out of scope

- Building any hosting option or adopting F1DB: they follow the decisions, in
  a later sprint.
- Portuguese and Spanish (planned after the hosting decision).
- Blocking `/metrics`, separate database roles and SLO alerting: they wait for
  an Ingress or the first persistent environment.
- The `libzstd1` patch: the base image still ships `1.5.7+dfsg-1`.
- A live public API and colours for historical teams.

## Exit criteria

- Every scope item is merged with CI green.
- Each study's decision is in a merged ADR or amendment.
- After the promotion, the historical data dump for 1950 to 2026 has the same
  row count per table as `data-2026-12-05`, or each difference is explained by
  data Jolpica added since.
- A publication run after the promotion succeeds.
- The Sprint 7 review is written, with the run evidence.

## Risks

- **Rushed decisions:** a study that ends the sprint without a clear answer
  records "keep it as it is" with what is still unknown, rather than a choice
  made to close the item.
- **Refactors that change data:** the dump comparison is the check; a
  difference that Jolpica does not explain blocks the promotion's review.
- **Free tiers that changed:** the hosting study cites prices at their source
  and marks what the source does not state.
- **Data dump renewal:** about an hour on Jolpica, after the promotion.
