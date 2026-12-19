# Sprint 9 plan

- Period: 2026-12-20 to 2027-01-16 (4 weeks, over the holidays)
- Status: planned
- Tracking: `Sprint 9` milestone in platform-docs, formula-insights-api,
  platform-gitops and platform-infrastructure

## Goal

The historical data dump takes minutes instead of hours, the importer handles
renumbered seasons and unexpected errors, the image check keeps passing after
the accepted vulnerabilities expire on 2027-01-15, and Race Tracker has a
design ready to build in the next sprint.

The scope was decided in a planning session on 2026-12-19, from the Sprint 8
review. The spec is platform-docs#82.

## Scope

| # | Item | Issue | Acceptance criteria (summary) |
| --- | --- | --- | --- |
| 1 | Base-image vulnerability review | formula-insights-api#134 | Every `.trivyignore` entry is removed or renewed with a dated reason; the Dockerfile upgrades only packages the base image has not fixed; the image check passes before 2027-01-15. |
| 2 | Incremental data dump | formula-insights-api#131 | By default the dump restores the latest Release and re-imports from its last season; a `full` input re-imports everything; a schema migration stops an incremental dump; the summary and Release notes state the kind; the runbook gives both durations and when to choose a full dump. |
| 3 | Renumbered seasons | formula-insights-api#111 | A rerun after a cancellation leaves exactly the rounds Jolpica lists; an empty race list deletes nothing. |
| 4 | Unexpected import errors | formula-insights-api#112 | An unexpected error writes the summary line and the `--summary` file, with exit code 1. |
| 5 | Rate limiter answer | formula-insights-api#113 | The client asks the limiter to block and fails loudly if it refuses. |
| 6 | Test helper | formula-insights-api#128 | The driver page tests use one `plain_text` helper. |
| 7 | Architecture diagram | platform-docs#78 | The diagram shows the public site on S3 and CloudFront. |
| 8 | Race Tracker design | platform-docs#83 | platform-docs#74 is triaged; an ADR decides the transport, the replay clock, the backend and how it runs on demand, where the code lives, and the first slice; a spec issue for the build sprint exists. |
| 9 | Verification and review | platform-docs#84 | The exit criteria below, with evidence in `reviews/sprint-9-review.md`. |

## Order

- Item 1 must merge before 2027-01-15, when the accepted entries expire.
- Items 3 to 5 touch the importer and can go in any order; item 2 changes the
  dump workflow and script, not the importer, so it does not wait for them.
- Item 8 starts with the triage of platform-docs#74, then the ADR, then the
  spec issue.
- Item 9 comes last: promote the image with items 1, 3, 4 and 5, run both
  dumps, publish, and write the review.

## Decisions

- **Dump at the close:** the close runs a full dump, because item 3 can delete
  phantom rounds from old seasons that an incremental dump never touches, and
  an incremental dump from the previous Release. Their row counts must match;
  that comparison is the proof for item 2.
- **Race Tracker this sprint:** design only, no code and no new repository.
  The ADR decides where the code lives.
- **Good first issues:** formula-insights-api#110, #115, #116 and #117 stay
  open for outside contributors; #122 waits on its author.

## Out of scope

- Building Race Tracker.
- Portuguese and Spanish versions of the site.
- A live public API.
- Separate database roles and SLO alerting, both waiting for a persistent
  environment.
- The flat-rate plan subscription, due by 2027-06-12 (ADR-011 amendment).

## Exit criteria

- Every scope item is merged with CI green.
- The image with items 1, 3, 4 and 5 is promoted to `local`.
- A full dump and an incremental dump from the previous Release give the same
  row counts, and both durations are recorded.
- A publication restores the new Release and serves the site from CloudFront.
- The month's Cost Explorer reading is recorded in the review.
- The Sprint 9 review is written, with the run evidence.

## Risks

- **A vulnerability with no fix and real exposure:** item 1 may find an entry
  that can no longer be accepted. It then goes back to the maintainer before
  2027-01-15, and a base-image change may join the sprint.
- **The Race Tracker ADR needs a study:** if a question cannot be answered
  from what is known (for example OpenF1's limits for a replay), the study
  joins the sprint and the spec issue moves to the next planning.
- **Holidays:** four weeks at a lower pace; the close is planned for the week
  of 2027-01-11, with time for the 3-hour full dump.
