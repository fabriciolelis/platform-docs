# Sprint 10 plan

- Period: 2027-01-03 to 2027-01-30 (4 weeks)
- Status: planned
- Tracking: `Sprint 10` milestone in platform-docs, formula-insights-api,
  platform-gitops and, once it exists, race-tracker

## Goal

Race Tracker replays a past race from the local cluster, as the platform's
second workload. The importer repeats a request that Jolpica does not answer,
and a new historical data dump is compared before the public site uses it.

The scope was decided in a planning session on 2027-01-02, from the Sprint 9
review. There is no spec for the whole sprint: platform-docs#87 is the spec of
Race Tracker, and every other item has its own issue.

## Scope

| # | Item | Issue | Acceptance criteria (summary) |
| --- | --- | --- | --- |
| 1 | Retry a request that gets no answer | formula-insights-api#150 | The ADR-006 amendment of 2027-01-02 is implemented: a request that fails once and then works does not fail or shorten the import, every repeat goes through the rate limiter, and the summary counts these retries apart from the `429` ones. |
| 2 | Race Tracker, first slice | platform-docs#87, split into tickets | The spec's user stories work on the page served from the local cluster. |
| 3 | Compare the rows of two dumps | formula-insights-api#151 | The script prints every row that differs, without the internal IDs, and fails on a table it does not know. |
| 4 | Keep a new dump's Release as a draft until it is compared | formula-insights-api#157 | A publication and an incremental dump ignore the draft; the runbook says how to compare and release it. |
| 5 | Sprint close runbook | platform-docs#92 | The four additions from the Sprint 9 close. |
| 6 | Verification and review | platform-docs#93 | The exit criteria below, with evidence in `reviews/sprint-10-review.md`. |

Optional, only if time is left, in this order. They are not exit criteria:

| Item | Issue |
| --- | --- |
| Check shell scripts and workflows in CI | formula-insights-api#153, then platform-gitops#50 |
| Coding standards, starting with retries | formula-insights-api#152 |

## Order

1. Item 1, because it is small: the ADR-006 amendment first, then the code.
2. Item 2, starting with the repository, its CI, the signed image and a
   minimal page running in the cluster. The replay's functions follow one at a
   time. A throwaway prototype of the screen is made in parallel with this
   start, and before the real page's functions.
3. Items 3, 4 and 5, in that order, at any time before the close.
4. Item 6 comes last.

## Decisions

- **The deployment comes early:** a minimal page reaches the cluster before the
  replay is built, so a problem with the image or the cluster shows at the
  start of the sprint and not at the end.
- **Look of the page:** a prototype with invented data, based on the public
  site's `DESIGN.md`, decides it. The spec says what the page shows, not how it
  looks.
- **In the cluster:** Race Tracker has its own namespace and its own Argo CD
  project, and is reached through `kubectl port-forward`, like the API. It has
  Kubernetes health probes, but no SLO and no alert.
- **Repository:** `race-tracker` is public from the start, like platform-gitops.
- **Dump at the close:** incremental only. It tests the draft Release from end
  to end. The full dump, due by 2027-04-02, is not part of this sprint.

## What to cut first

If time runs short, cut in this order. What is cut becomes an issue for the
next sprint, and platform-docs#87 stays open until all of it is delivered.

1. The optional items.
2. The weather panel.
3. The 2x and 16x speeds.
4. The flags and the safety car.

The leaderboard with positions and gaps, play and pause, the seek bar and the
deployment are never cut.

## Out of scope

- A public address for Race Tracker: a portfolio visitor cannot open it yet.
- The track map, the models of formula-insights-api#78 and #79, and a backend.
- An SLO and alerts for Race Tracker.
- The full data dump.
- The good first issues, which stay open for outside contributors, and
  formula-insights-api#117, which waits for a decision.

## Exit criteria

- Every scope item, except the optional ones, is merged with CI green.
- The API image with item 1 is promoted to `local`.
- The Race Tracker image is scanned, signed and promoted through
  platform-gitops, and its Argo CD Application is Synced and Healthy.
- The maintainer plays a real Grand Prix and a real Sprint to the chequered
  flag, on the page served from the cluster.
- The comparison of `data-2027-01-01` with `data-2027-01-02` finds exactly the
  two results already known to differ: George Russell in the 2024 Australian
  Grand Prix and Lando Norris in the 2025 Canadian Grand Prix.
- The Release of a new incremental dump stays a draft until it is compared, and
  a publication restores it only after that.
- The Sprint 10 review is written, with the run evidence and the cost of
  January to date.

## Risks

- **OpenF1 is down, or stops accepting requests from browsers:** Race Tracker
  then has no data, and a proxy or a backend needs a new ADR (ADR-013). On
  2027-01-02 it still accepted them.
- **A new stack takes longer than expected:** this is the platform's first
  React and TypeScript code. The cuts above protect the goal.
- **The retry is not proven on a long run:** an incremental dump makes few
  requests, so only the tests may exercise item 1 before the full dump.
