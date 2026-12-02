# Sprint 5 review

- Date: 2026-12-02
- Period: 2026-11-28 to 2026-12-02
- Status: complete, with one exit criterion not met (scheduled publication)

## Outcome

Sprint 5 gave portfolio visitors a public site, as planned
(`sprints/sprint-5-plan.md`, spec platform-docs#43, ADR-010). The site is
static HTML rendered from the API, published to GitHub Pages at
<https://fabriciolelis.github.io/formula-insights-api/>, and covers every season
from 1950 to 2026: 1,252 pages with each season's champions and standings, a
page per race with its podium and classification, and the date of the data on
every page. It costs nothing, needs no cluster to be reachable, and a failed
publication leaves the previous site online.

The site publishes itself only when someone starts a publication: GitHub never
triggered the scheduled one (below). No AWS resources were created.

## Evidence reviewed

| Exit criterion | Evidence | Result |
| --- | --- | --- |
| Every scope item merged with CI green | formula-insights-api#46, #48, #53, #55, #57 (with #47, #50, #52, #54, #56); platform-docs#42, #45, #46; platform-gitops#23, #24. Tickets #40 to #45, #49 and #51 closed | Met. |
| A scheduled publication appears at the public address with no manual step | `Publication` runs of formula-insights-api; workflow on `main` with `cron: "17 7 * * *"` | **Not met.** The repository has never received a `schedule` event: no run at 07:00 UTC on 2026-12-01 nor at 07:17 UTC on 2026-12-02 (below). |
| A promotion to `local` changes the public site at the next publication | platform-gitops#24 promoted image 89e60ef; the next publication, run 46751160588 | Met. Before the promotion the site had 4 pages and a calendar only (run 46520326681, image faabe6d); after it, the race and championship pages of the same commit, with helmets in each driver's last team colour. |
| A failed publication leaves the previous publication online | Drill run 46520608858 (`simulate_failure`) | Met. The run rendered data of 21:49:12 UTC, failed before deployment, and the deployment job was skipped; the site still showed "Data as of 2026-11-30 21:47 UTC". |
| The review is written with the run evidence | This document | Met. |

Publications and data dumps of the sprint:

| Run | What | Result |
| --- | --- | --- |
| 46197376556 | Data dump, test range 2023 to 2024 | Dump verified and kept as an artifact; no Release, as designed for a partial range. |
| 46197605777 | Data dump, 1950 to 2026 | Failed after 17 requests on a Jolpica `429`; no Release created. |
| 46290475869 | Data dump, 1950 to 2026, after #49 | Release `data-2026-11-29`, 77 seasons in 65 minutes, 24 `429` answers, each retried once. |
| 46520326681 | Publication, current season only | Site live with 4 pages in about a minute. |
| 46520608858 | Publication drill | Failed before deployment; previous site kept. |
| 46527300118 | Data dump, after #45 and #51 | Release `data-2026-11-30` with each driver's constructors, 64 minutes, no `429`. |
| 46751160588 | Publication restoring the dump | 1,252 pages, 1950 to 2026, in 77 seconds. |

<details>
<summary>The missing scheduled publication</summary>

```text
workflow  .github/workflows/publication.yml on main, state: active
schedule  "0 7 * * *" from 2026-11-30 21:46 UTC; "17 7 * * *" from 2026-12-01 21:09 UTC
runs      push 30, pull_request 44, workflow_dispatch 7, schedule 0
expected  2026-12-01 07:00 UTC, 2026-12-02 07:17 UTC: neither started
ruled out workflow not on the default branch, workflow disabled, Actions
          disabled, invalid YAML (manual runs work), 60-day inactivity,
          a GitHub Actions incident on those mornings (githubstatus.com)
```

GitHub documents that scheduled runs can be delayed or, under high load,
dropped, most at the start of the hour, so the first fix moved the schedule
to 07:17 (formula-insights-api#56). That fix was also a commit to the default
branch that changed the schedule, which GitHub staff gave as the way to resync
a stalled schedule (community discussion #185355); it did not help. Other
GitHub users report the same symptom in 2026, a new workflow whose schedule
never fires while manual runs work (community discussions #185355,
#201738 and #202602), with no confirmed fix; the workaround they report is an
external scheduler that calls `workflow_dispatch`.

Decision of 2026-12-02: the schedule stays in the workflow, so the site
updates itself if GitHub starts triggering it, and publications are started by
hand meanwhile. An external trigger would need a token kept by another service,
a security decision left for later.

</details>

## Additional work

- **Driver standings carry each driver's constructors** (formula-insights-api#45,
  migration 0003), so the site colours a driver by the last team of the season;
  Jolpica lists them in the order the driver raced for them (Albon, 2019: Toro
  Rosso, then Red Bull).
- **Jolpica pacing:** the importer honours `Retry-After` on a `429` within
  fixed limits (#49) and paces itself at 18 requests a minute (#51), both in
  the ADR-006 amendment.
- **Image scan:** CVE-2026-124851 (`libzstd1`) is patched in the image like
  `zlib1g`; CVE-2026-107494 (OpenSSL QUIC frames, no Debian fix) is accepted
  until 2027-01-15, since the API uses no QUIC (#47).
- **Docs CI:** platform-docs now lints Markdown and checks internal links
  (platform-docs#41), an item carried over from Sprint 4.
- **Data source review:** OpenF1, RaceHooks, F1 API, Blacktop and When's the
  Race were compared with Jolpica; none covers 1950 onwards for free with open
  terms. F1DB, credited by one of them, is to be researched after this sprint
  (platform-docs#47).

## Corrections made

- **Jolpica throttles at about 20 requests a minute,** which its documentation
  does not state. The first full dump failed on it, and the second showed a
  `429` after exactly 20 requests in every minute. The ADR-006 amendment first
  blamed GitHub's shared runner IPs and was rewritten before merging with the
  measured cause.
- **The dump reads the image `local` runs,** so the first retry after #49 would
  have used the old importer; the image was promoted first (platform-gitops#23).
- **The renderer is checked out at the image's commit,** so a contract change
  (#45) cannot break the publication before its promotion.
- **Jolpica reports some disqualifications with a numeric position text:**
  Russell at Spa 2024 is `20`, not `D`; the site shows the official text as
  published.
- **Long given names squeezed the podium** ("Andrea Kimi Antonelli"); the
  podium now puts the helmet above, the given name small and the surname large.
- **On phones,** the sidebar's race list pushed the content a screen down and
  wide tables overflowed; the list is hidden on small screens and tables scroll
  inside their card.
- **The daily import failed on an inconsistent Jolpica update** (driver
  standings for round 22, results to round 21) after the local cluster was
  started late; the importer refused to store it, as ADR-006 requires.

## Carried over

- The scheduled publication: GitHub's scheduler has not triggered it.
  Publications are started by hand until it does, or until an external trigger
  is decided.
- formula-insights-api#30, #31, #32: cleanups from the October audit.
- Pin `actions/checkout`, `actions/setup-python`, and the base image by digest
  in formula-insights-api (found by zizmor).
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
- A live public API next to the static site, discussed and deferred on
  2026-11-28.

## Lessons

1. **Measure the dependency instead of trusting its documentation.** Jolpica
   documents 4 requests a second and 500 an hour; the log of one run showed a
   limit of 20 a minute, to the second. The first explanation, a shared IP,
   fitted the documentation and was wrong.
2. **A schedule is a dependency too.** Every other step of the publication was
   tested locally and on GitHub; the one that only GitHub controls is the one
   that did not work, and there is no log of a run that never started.
3. **Release the client with the server.** Checking out the renderer at the
   image's commit made the site change only with a promotion, which is also
   what made a promotion visible to visitors.
