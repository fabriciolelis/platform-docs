# Sprint 6 plan

- Period: 2026-12-03 to 2026-12-16 (2 weeks)
- Status: planned
- Tracking: `Sprint 6` milestone in platform-docs, formula-insights-api, and platform-gitops

## Goal

Portfolio visitors see who won every season at a glance, where every driver
and race is from, and only true claims about the platform.

The design comes from a prototype reviewed on 2026-12-02 (branch
`prototype/seasons-and-flags` in formula-insights-api) and from the Sprint 5
review. The spec is platform-docs#50; flags are recorded in the ADR-010
amendment of 2026-12-02.

## Scope

| # | Item | Issue | Acceptance criteria (summary) |
| --- | --- | --- | --- |
| 1 | Driver nationality in the API | formula-insights-api#60 | Driver standings and race results carry `nationality` as Jolpica publishes it. |
| 2 | Circuit locality and country | formula-insights-api#61 | Migration 0004; the races endpoint carries the circuit's `locality` and `country`. |
| 3 | Seasons page as a champions table | formula-insights-api#63 | One row per season with the drivers' and constructors' champions and the number of races; a season whose last round has no results shows its leaders. |
| 4 | Flags and a team column | formula-insights-api#62 | Flags beside drivers and races, from flag-icons SVGs served by the site; nationalities without a current country show no flag; driver standings show the last team. |
| 5 | True home and about texts | formula-insights-api#59 | Every claim can be checked against the repositories. |
| 6 | Pin actions and the base image | formula-insights-api#64 | Every action by commit SHA and the base image by digest; zizmor reports no unpinned reference. |
| 7 | Promotion, dump, publication and review | platform-docs#51 | The exit criteria below, with evidence in `reviews/sprint-6-review.md`. |

## Order

Items 1, 2, 3, 5 and 6 are independent. Item 4 needs items 1 and 2. Item 7
comes last: promote the image, renew the data dump (the races need their
country), run a publication, and write the review.

## Optional, if time allows

- formula-insights-api#30, #31, #32: cleanups from the October audit.

## Out of scope

- Colours for historical teams (grey stays).
- The scheduled publication (Sprint 5 review), F1DB (platform-docs#47),
  Portuguese and Spanish, and the other items carried over from Sprint 5.

## Exit criteria

- Every scope item is merged with CI green.
- After the promotion and the data dump renewal, one publication shows the
  seasons page with the champions of 1950 to 2025 and the leaders of 2026, and
  flags beside drivers and races back to 1950.
- Every claim on the home and about pages can be checked against the
  repositories.
- zizmor reports no unpinned action or image in formula-insights-api.
- The Sprint 6 review is written, with the run evidence.

## Risks

- **Nationalities and countries without a flag:** Jolpica's values are names,
  not codes; a value missing from the site's table shows no flag. A test lists
  every value in the data and fails on one that is neither mapped nor listed as
  having no flag.
- **Data dump renewal:** about an hour on Jolpica, after the promotion.
- **Publications by hand:** GitHub does not trigger the schedule, so the exit
  criteria rely on a publication started by hand.
