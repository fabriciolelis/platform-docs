# F1DB as a source of historical data

- Issue: platform-docs#47
- Decision: ADR-002 amendment of 2026-12-09, option 1 (keep Jolpica).
- Date checked: 2026-12-06
- F1DB release compared: [`v2026.22.0`][f1db-rel-22] (2026-11-29), asset
  `f1db-sqlite.tgz`, SHA-256 `bd237caf…4c2f`, matching the release's
  [`checksums_sha256.txt`][f1db-rel-22]

## Summary

Recommendation: **keep Jolpica as the only source (option 1)**, and record in
an amendment to ADR-002 that F1DB was studied and is the alternative to move
to, as a whole, if one of the triggers in [When this would be
wrong](#when-this-would-be-wrong) happens. Do not mix the two sources
(option 2).

- F1DB is what the issue hoped: one maintained open dataset from 1950 to the
  last race, published as files (SQLite, PostgreSQL, CSV, JSON) after every
  race, under CC BY 4.0 with no extra project terms.
- In the two seasons compared in full, 1976 and 2021, the two sources agree on
  every race date, every points figure, and the final driver and constructor
  standings of every driver and constructor who scored. They differ in
  identifiers, in the words for position text and status, in a few
  classifications, and in which rows they include.
- Mixing the sources does not remove Jolpica's non-commercial and share-alike
  terms from the public site or the historical data dump, because the current
  season would still come from Jolpica. It only shortens the backfill, and it
  puts two identifier schemes in one database.
- Moving everything to F1DB (option 3) is the only option that changes the
  licence. It means a new importer, new identifiers for every driver and
  constructor, a different position text vocabulary, and a status derived
  from other columns. The data is not more correct, so the reason to do it
  would be the licence or Jolpica's limits, not quality.

Between options 1 and 3 this is a close call: it turns on how much a CC BY
licence for the public site and the historical data dump is worth to the
project. Option 2 is not close; it is the weakest of the three.

## The question

Formula Insights imports every season from Jolpica (ADR-002). Two things make
that costly for seasons that no longer change: Jolpica throttles at about 20
requests a minute, so a backfill takes about an hour (ADR-006 amendment), and
its data is CC BY-NC-SA 4.0, so the public site and the historical data dump
carry the non-commercial and share-alike terms (ADR-010). The question is
whether F1DB can replace or complement Jolpica for historical seasons, and on
what terms. No code changes come from this study.

## Coverage

| Question | Answer | Source |
| --- | --- | --- |
| Seasons | 1950 to the present. Release `v2026.22.0` has 77 seasons, 1950 to 2026, and all 1,172 races Jolpica lists for the same years, up to round 23 of 2026 (Abu Dhabi, run today, without results yet). | [README][f1db-readme]; the `season` and `race` tables of the release; [Jolpica races][j-all-races] |
| Races | Yes: date, time, Grand Prix, circuit and layout, laps, distance, session dates. The Indianapolis 500 is a round, as in Jolpica (checked for 1950; race counts match in every season). | [README][f1db-readme]; [schema][f1db-schema] |
| Results | Yes, with a numeric position, a position text and points per driver and car. F1DB also lists drivers who did not qualify or did not pre-qualify, which Jolpica's results do not. | `race_result` view; [example YAML][f1db-yaml-spa] |
| Position text | Yes, with its own vocabulary: a number, or `DNF`, `DSQ`, `NC`, `DNS`, `DNQ`, `DNPQ`, `EX`, `DNP`. | `race_data.position_text` in the release |
| Status | Not as a column. F1DB has a reason for retirement (`reason_retired`), a gap in laps (`gap_laps`) and the position text, from which a status like Jolpica's can be derived, with gaps (see [Fit with our model](#fit-with-our-model)). | [schema][f1db-schema]; `race_result` view |
| Driver standings | Yes, final per season (`season_driver_standing`) and after every race (`race_driver_standing`). Only drivers with points are listed, and there is no wins column. | release tables |
| Constructor standings | Yes, from 1958, per season and after every race, one row per constructor **and engine** (for example Lotus-Climax and Lotus-BRM in 1962). No wins column. | release tables |
| Constructors each driver raced for | Not as a list in the standings. It can be derived from the race results in round order, or from `season_entrant_driver`, which lists the rounds each driver entered with each entrant, constructor and engine. | release tables |
| Sprints | Yes, in separate tables; race points are Grand Prix points only, as in our model. | [README][f1db-readme]; 2021 comparison below |

F1DB covers more than we import: practice, qualifying, grids, fastest laps,
pit stops, driver of the day, chassis, engines and tyres
([README][f1db-readme]).

## Format and delivery

- **Formats.** Every release has the same 23 assets: CSV, JSON (one file or
  one per table), Smile, SQL dumps for MySQL, PostgreSQL and SQLite (with and
  without one insert per row), and a ready SQLite database
  ([README][f1db-readme], [release v2026.22.0][f1db-rel-22]). The compressed
  PostgreSQL dump is about 5.9 MB, the SQLite database about 15.7 MB
  compressed and 74 MB unpacked.
- **Where.** GitHub Releases of `f1db/f1db`, built by a GitHub Actions
  workflow when a version tag is pushed ([README, Releasing][f1db-readme]).
  Each release has a SHA-256 checksum file.
- **How often.** "New releases will be available as soon as possible after
  every race" ([README][f1db-readme]). The release history bears this out:
  39 releases in 2025 for 24 rounds, one per round plus pre-season and patch
  releases ([releases][f1db-releases]). Recent examples: the Qatar Grand Prix
  of 2026-11-29 was released the same evening
  ([v2026.22.0][f1db-rel-22]), São Paulo of 2026-11-08 the next morning
  ([v2026.20.0][f1db-rel-20]), Abu Dhabi of 2025-12-07 the same day
  ([v2025.24.0][f1db-rel-2524]). There is no API and no data between races.
- **Versioning.** Calendar versions `YYYY.RR.MICRO`, where `RR` is the round
  the release includes and `00` is pre-season ([README,
  Versioning][f1db-readme]).
- **Schema stability.** The JSON schema is versioned separately and its
  [changelog][f1db-changelog] lists every change. It had three major versions
  in two years: v4.0.0 with `v2024.0.0.beta1` (January 2024), v5.0.0 with
  `v2024.19.0` (October 2024, including a renamed object), and v6.0.0 with
  `v2025.0.2` (January 2025). Since then only minor versions, which add
  fields; the last, v6.5.0 from `v2026.8.2` (July 2026), added sprint lap
  counts. Changes to the SQL and CSV columns are not documented separately:
  not stated.
- **History of releases.** The repository was created in September 2021,
  but the oldest release on GitHub is `v2024.0.0.beta1` of 2024-01-12
  ([releases][f1db-releases]). Whether older releases existed is not stated.

## Licence and terms

- **Licence: CC BY 4.0, confirmed.** The README says F1DB "is licensed under a
  Creative Commons Attribution 4.0 International License"
  ([README, License][f1db-readme]), the [`LICENSE`][f1db-license] file is the
  CC BY 4.0 legal code, and GitHub reports `CC-BY-4.0` for the repository.
  The first `LICENSE` commit, on 2021-11-08, was CC0 and was replaced by
  CC BY 4.0 the same day ([LICENSE history][f1db-license-history]). One
  unused link definition at the end of the README points to the CC BY-SA
  legal code; the text, the badge and the `LICENSE` file all say CC BY.
- **Attribution asked for.** F1DB names no wording. The licence requires, when
  sharing the data or an adaptation of it: the creator's identification as
  supplied, a copyright notice if supplied, notices that refer to the licence
  and to the disclaimer, a link to the material where reasonably practicable,
  an indication of any modification, and the licence's name with a link to it
  (section 3(a)(1) of the [`LICENSE`][f1db-license]). A link to a page with
  that information is enough (3(a)(2)). For the public site this would be a
  footer credit like the one for Jolpica: "Data from F1DB, CC BY 4.0, changed
  to fit Formula Insights", with links to the repository and the licence.
- **Other restrictions.** None stated. Asked directly on 2026-11-25 about
  public websites, APIs and commercial use, the maintainer answered that F1DB
  "is published under the CC BY 4.0 license without additional
  project-specific restrictions", and that the project "cannot provide
  assurances regarding underlying third-party rights"
  ([discussion #187][f1db-d187]). Nothing in the repository restricts
  republishing on a public site or in a data dump. The licence itself forbids
  adding terms that restrict what downstream recipients may do with the F1DB
  material (section 2(a)(5)(B)).
- **Databases.** Where database rights apply, a database that includes all or
  a substantial part of F1DB's contents is an adaptation, and sharing it
  needs the same attribution (section 4 of the [`LICENSE`][f1db-license]).
  The historical data dump would be such a database.
- **Mixing with Jolpica's data.** Jolpica's data is CC BY-NC-SA 4.0, and
  Jolpica's terms also forbid reselling or charging for access to its data
  without a commercial licence ([Jolpica `TERMS.md`][j-terms]). CC BY allows
  an adaptation to carry another licence as long as recipients can still
  comply with CC BY (section 3(a)(4)); BY-NC-SA requires any adaptation of
  its material to stay under BY-NC-SA or a compatible licence (section
  3(b)(1) of the [BY-NC-SA legal code][cc-by-nc-sa]). So a site or dump that
  combines both is shared under CC BY-NC-SA 4.0, credits both sources, and
  marks F1DB's part as CC BY. Only a site or dump with no Jolpica data could
  be shared under CC BY alone.

Two facts changed since ADR-010 was written, both on Jolpica's side. Its
[`TERMS.md`][j-terms] was updated on 2026-12-05 (ADR-010 quotes the version
dated 2025-08-27): it now says reselling the data without consent and a
commercial licence is "strictly prohibited", including proxying it for a
charge ([commit 13970b9][j-terms-c1], [commit 04f1ebe][j-terms-c2]). The
public site charges nothing, so this does not affect it. The licence is
unchanged.

## Fit with our model

F1DB's SQLite release has 31 tables and 17 views. Ours has 7
(`app/models.py` in formula-insights-api). The mapping, with what it costs:

| Our table and column | F1DB source | Difference to handle |
| --- | --- | --- |
| `races.season`, `round`, `race_date` | `race.year`, `round`, `date` | None in 1976 and 2021. Across all 1,172 races, one date differs: the 2024 Las Vegas Grand Prix, 2024-11-23 in Jolpica and 2024-11-24 in F1DB. |
| `races.name` | `grand_prix.full_name` | Same name in 37 of 38 races compared; 2021 round 18 is "Mexico City Grand Prix" in Jolpica and "Mexican Grand Prix" in F1DB. `race.official_name` is the sponsored title. |
| `races.circuit_id` | `race.circuit_id` | Different identifiers for some circuits (`ricard` and `paul-ricard`, `red_bull_ring` and `spielberg`). |
| `races.circuit_name` | `circuit.full_name` | F1DB keeps the current name, with older names in `previous_names`: the 1976 Canadian Grand Prix is at "Canadian Tire Motorsport Park", not "Mosport International Raceway". |
| `races.circuit_locality` | `circuit.place_name` | F1DB gives the town ("Long Beach", "Watkins Glen"), Jolpica sometimes the region ("California", "New York State"). |
| `races.circuit_country` | `country.name` through `circuit.country_id` | "United Kingdom", "United States of America" and "United Arab Emirates" against Jolpica's "UK", "USA" and "UAE". The site's flag table is keyed by Jolpica's strings. |
| `drivers.id` | `driver.id` | Every identifier differs in form (`max_verstappen` and `max-verstappen`) and many in content (`hunt` and `james-hunt`). |
| `drivers.given_name`, `family_name` | `driver.first_name`, `last_name` | Suffixes differ: F1DB has "Carlos Sainz Jr.". |
| `drivers.nationality`, `constructors.nationality` | `country.demonym` through the nationality or country id | Same kind of value ("Dutch", "British"); not checked for every country. |
| `constructors.id`, `name` | `constructor.id`, `name` | F1DB separates the constructor from the engine. Jolpica's 1976 `brabham-alfa_romeo` and `brabham-ford` are both F1DB `brabham`; Jolpica's `williams` and `wolf` are both `wolf-williams`. The site's team colours are keyed by Jolpica's identifiers. |
| `race_results.number`, `constructor_id`, `points` | `race_result.driver_number`, `constructor_id`, `points` | Points are empty instead of 0 for non-scorers. F1DB includes non-qualifiers (`DNQ`, `DNPQ`, `DNP`), which would have to be left out to keep the same rows. |
| `race_results.position`, `position_text` | `race_result.position_number`, `position_text` | Different words: `DNF`, `DSQ`, `NC`, `DNS` against Jolpica's `R`, `D`, `N`, `W`. Jolpica uses `W` both for drivers who did not start and for drivers who started and withdrew, which F1DB calls `DNF` with reason "Withdrew". The public site shows the text as stored. |
| `race_results.status` | none; derived from `reason_retired`, `gap_laps` and `position_text` | "Finished" or "+N Laps" can be derived for classified drivers, the reason for the rest. Not always: Vettel, classified 17th at the 2021 Austrian Grand Prix after a collision, has no reason and no gap in F1DB. A disqualification gives its cause ("Fuel sample") instead of "Disqualified". |
| `driver_standings` | `season_driver_standing`, or `race_driver_standing` for the last round | No `round` (take the last race), no wins (count race wins), and no rows for drivers without points (27 of 47 in 1976). Ties share a position text ("19" twice in 1976) where Jolpica breaks them. |
| `driver_standing_constructors` | derived from `race_result` in round order | Matched Jolpica's list for every driver in both seasons once identifiers were mapped, but loses Jolpica's engine split (Stommelen's `brabham-alfa_romeo` becomes `brabham`). |
| `constructor_standings` | `season_constructor_standing` | One row per constructor and engine: 21 seasons have a constructor with two rows (Lotus-Climax and Lotus-BRM, 1962 to 1964), which breaks our unique key on season and constructor. No wins, no `round`, no zero-point rows. |

In short, an importer from F1DB is a new importer, not a new client for the
current one. It would read one release file instead of paging an API, and it
would have to rebuild three things Jolpica gives ready: the status, the wins,
and the standings rows of drivers and constructors without points.

## Maintenance

- **Who runs it.** Marcel Overdijk, "Creator and core maintainer"
  ([README][f1db-readme]). He made 1,052 of the repository's contributions;
  the next contributor made 5 ([contributors][f1db-contributors]). It is a
  one-person project with outside reports of data issues.
- **How active.** Data commits follow each session of a race weekend
  ("2026 Las Vegas Grand Prix FP1 + FP2", then qualifying, then the race),
  and reported corrections are fixed within days, for example
  [#184][f1db-i184] (1991), [#185][f1db-i185] (1979) and [#189][f1db-i189]
  (2026), all closed in November 2026 ([commits][f1db-commits]). The last
  commit before this study was on 2026-12-02. GitHub counts 673 stars.
- **How it sources its data.** By hand, from many sources. The maintainer
  wrote that he built the database over years from websites (Wikipedia,
  Motor Sport magazine, F1 Fandom), books and people in the sport, that most
  of the work was cross-checking sources that disagree, and that he adds each
  session's results himself ([discussion #6][f1db-d6],
  [discussion #29][f1db-d29]). In November 2026 he added that F1DB keeps no
  record of which source each data point came from
  ([discussion #187][f1db-d187]). The data lives as YAML files in the
  repository, one folder per race ([example][f1db-yaml-spa]).
- **Jolpica, for comparison.** A volunteer-run, donation-supported project
  that does not guarantee uptime or correctness, and whose rate limits "will
  decrease" ([`TERMS.md`][j-terms], [rate limits][j-rate-limits]).

## Comparison of 1976 and 2021

**Method.** F1DB: the SQLite database of release `v2026.22.0`. Jolpica: the
season-wide endpoints with `limit=100` and offset pagination, as the importer
reads them, requested on 2026-12-06 at least 4 seconds apart
([1976 races][j-1976-races], [1976 results][j-1976-results],
[1976 driver standings][j-1976-ds], [1976 constructor standings][j-1976-cs],
and the same four for [2021][j-2021-races]); plus the full race list
([all races][j-all-races]) to compare race counts and dates for every
season. Drivers were matched by name, results by season, round, driver and
car number. Position text was compared after translating Jolpica's letters
(`R` to `DNF`, `D` to `DSQ`, `W` to `DNS`); status after deriving one from
F1DB's columns as described above. Which source matches the official FIA
classification was not checked.

### Totals

| Item | 1976 Jolpica | 1976 F1DB | 2021 Jolpica | 2021 F1DB |
| --- | --- | --- | --- | --- |
| Races (rounds and dates) | 16 | 16, same | 22 | 22, same |
| Result rows | 399 | 436 | 440 | 440 |
| Results with different points | | 0 | | 0 |
| Driver standings rows | 47 | 20 | 21 | 21 |
| Constructor standings rows | 20 | 13 | 10 | 10 |
| Standings with different points or wins | | 0 | | 0 |

The 2021 Belgian Grand Prix, with half points, and the 2021 Abu Dhabi Grand
Prix, which decided the title, have the same positions and points in both
sources; both give Verstappen 395.5 points and Hamilton 387.5.

### Differences in 1976

| Where | Jolpica | F1DB |
| --- | --- | --- |
| Results, all rounds | No rows for non-qualifiers | 35 `DNQ` rows |
| Results, round 10 (Germany) | No row for Stommelen's second car | `DNS`, Brabham-Ford, "Car seized by police" |
| Results, round 16 (Japan) | No row for Kuwashima | `DNS`, no reason |
| Round 3 (United States West): Jones, Watson | `R`, "Not classified" | `NC`, 10 and 11 laps down |
| Round 11 (Austria): Kessel | `R`, "Not classified" | `NC`, 10 laps down |
| Round 15 (United States): Pescarolo | `R`, "Not classified" | `NC`, 11 laps down |
| Round 9 (Great Britain): Hunt | `D`, "Disqualified" | `DSQ`, "Received outside assistance" |
| Round 9: Regazzoni, Laffite | `R`, "Oil pressure" and "Suspension" | `DSQ`, "Illegal car change" |
| Round 16: Fittipaldi, Pace, Lauda, Perkins | `W`, "Withdrew" | `DNF`, "Withdrew" |
| Round 13 (Italy): Edwards, Merzario | `W`, "Withdrew" | `DNS`, no reason |
| Round 14 (Canada): Ertl, Amon | `W`, "Accident" | `DNS`, no reason |
| Round 10: Amon | `W`, "Retired" | `DNS`, "Withdrew" |
| Round 1 (Brazil): Hunt | "Accident" | "Throttle" |
| Round 3: Brambilla, Reutemann | "Accident" | "Collision" |
| Round 16: Pryce | "Physical" | "Oil pressure" |
| Driver standings | 27 drivers with 0 points, position text `-` | Not listed |
| Driver standings: Stommelen | Position 20 | Position text "19", tied with Brambilla on 1 point |
| Constructor standings | 7 constructors with 0 points, position text `-` | Not listed |
| Constructor identifiers | `brabham-alfa_romeo` and `brabham-ford`; `williams` and `wolf` | `brabham` with two engines; `wolf-williams` |

Outside our model: the order of unclassified drivers differs in rounds 3, 9,
11, 12 and 15, and three lap counts differ (Neve in round 5, 26 and 24; Evans
in round 9, 24 and 31; Jones in round 11, 30 and 40). We store neither.

### Differences in 2021

| Where | Jolpica | F1DB |
| --- | --- | --- |
| Round 6 (Azerbaijan): Russell, Verstappen | `R`, "Gearbox" and "Accident", no position | Classified 17th and 18th, reasons "Gearbox" and "Tyre"; 0 points either way |
| Round 9 (Austria): Vettel | 17th, "Collision" | 17th, no reason and no gap: status cannot be derived |
| Round 11 (Hungary): Vettel | `D`, "Disqualified" | `DSQ`, "Fuel sample" |
| Round 22 (Abu Dhabi): Mazepin | `W`, "Illness" | `DNS`, "Withdrew" |
| Retirement reasons, 17 results | "Retired", "Retired", "Collision", "Collision damage", "Driveshaft", "Accident", "Turbo", "Engine", "Retired", "Collision", "Gearbox", "Power Unit", "Hydraulics", "Accident", "Damage", "Engine", "Gearbox" | "Suspension", "Fuel system", "Accident", "Collision", "Driveshaft hub", "Tyre", "Turbocharger", "Power unit", "Overheating", "Collision damage", "Battery", "Engine", "Water leak", "Accident damage", "Puncture damage", "Oil pressure", "Hydraulics" |
| Race and circuit names | "Mexico City Grand Prix"; "Sochi Autodrom"; locality "Sochi" | "Mexican Grand Prix"; "Sirius Autodrom"; locality "Sirius" |

The 17 reasons are, by round: Gasly and Latifi (1), Latifi (2), Räikkönen
(3), Leclerc (5), Stroll and Ocon (6), Russell (8), Vettel (10), Norris (11),
Russell, Tsunoda and Mazepin (13), Latifi (15), Bottas (20), Pérez and
Giovinazzi (22), in the order of both cells. 2021 standings, wins and the
constructors of each driver are identical once identifiers are mapped.

Across all seasons, the race lists agree on the number of races in each of
the 77 seasons and on every date but one (2024 Las Vegas, above).

## Options

### Option 1: keep Jolpica

- No work. The importer, the tests, the site's team colours and flags, and
  ADR-006 stay as they are.
- The public site and the historical data dump stay under CC BY-NC-SA 4.0
  and Jolpica's terms, as ADR-010 already handles.
- A backfill still takes about an hour, but it runs only when the historical
  data dump is renewed (ADR-010) or for a re-import, not every day.
- The dependency on Jolpica's limits stays, and Jolpica says they will
  decrease ([rate limits][j-rate-limits]). Jolpica's own database dumps,
  free for non-commercial use 14 days after upload
  ([database dumps][j-dumps]), could replace the backfill without changing
  the source; their format follows Jolpica's internal schema, not the API,
  and was not studied here.

### Option 2: F1DB for history, Jolpica for the current season

- A backfill becomes one download of a few megabytes.
- The licence does not change in practice: every publication imports the
  current season from Jolpica, so the public site stays under CC BY-NC-SA
  4.0, with F1DB credited as well. Only the historical data dump on its own
  could be CC BY.
- Two identifier schemes meet in one database. A driver of 2025 and 2026
  would be `max-verstappen` in one season and `max_verstappen` in the next
  unless a mapping table, maintained by hand, joins them. Position text and
  status would use two vocabularies, with "R" in 2026 and "DNF" in 2025.
- Two importers to maintain, and a boundary that moves each year: a season
  passes from Jolpica to F1DB when F1DB releases its last round.
- A re-import of a past season would go to F1DB, a correction to the current
  season to Jolpica.

### Option 3: F1DB for everything

- The licence of the public site and the historical data dump can become
  CC BY 4.0, with an F1DB credit. This needs an amendment to ADR-010.
- The daily import becomes one download of the latest release, checked
  against its checksum. No rate limits apply beyond GitHub's, and ADR-006's
  pacing and retry rules no longer concern the data source. A backfill takes
  minutes, which could also make the historical data dump unnecessary.
- F1DB releases come from a few hours to a day after each race; Jolpica's
  delay after a race was not measured, so whether freshness changes is not
  known. F1DB publishes nothing between races.
- A new importer, with the costs in [Fit with our model](#fit-with-our-model):
  new identifiers for every driver, constructor and circuit, new position
  text, a derived status, wins and zero-point standings rows rebuilt or
  dropped, and a different unique key for constructor standings. The site's
  team colours and flag tables change keys. The database can be recreated
  by importing again, as there is no persistent environment, so no data
  migration is needed.
- F1DB is one person's project; if it stops, the move back to Jolpica is
  another importer change. Jolpica is volunteer-run too, with more
  contributors.
- The schema had three major versions in 2024 and 2025; an importer pinned to
  a schema version would need attention at each major one.

## Recommendation

Keep Jolpica (option 1) and record the study in an amendment to ADR-002.

1. The two costs in the issue are smaller in practice than they look. The
   backfill runs only when the historical data dump is renewed or for a
   re-import, and it is already automated and paced. The licence terms are
   already met on every page.
2. Option 2 removes the backfill time and nothing else. The share-alike
   terms stay on the public site, and the database gains two identifiers for
   the same driver.
3. Option 3 is the only real alternative, but it is a rewrite of the
   importer for data that agreed with Jolpica on every point and standing in
   the two seasons compared. Its gain is the licence and independence from
   Jolpica's limits; neither is needed today.

### When this would be wrong

- The project needs data it can share without the non-commercial or
  share-alike terms: a commercial use, or a third party who wants to reuse
  the historical data dump under CC BY.
- Jolpica lowers its limits or requires tokens so that a daily import or a
  backfill can no longer finish within its objectives (ADR-006).
- Re-imports or backfills become frequent, for example to pick up late
  corrections, so that the hour of paced requests is paid often.
- Jolpica's data turns out wrong where F1DB's is right in ways visitors
  notice. The two classifications at the 2021 Azerbaijan Grand Prix are the
  kind of case to check against the official classification first.

If any of these happens, the move should be option 3, not option 2.

## ADR outline

### For the recommendation: amendment to ADR-002

- **Date and title:** amendment of 2026-12-xx, "F1DB studied; Jolpica stays".
- **Context:** the costs raised in platform-docs#47, this study, and the
  licence facts of both sources as of 2026-12-06.
- **Decision:** Jolpica remains the only source of Formula 1 data. F1DB is the
  recorded alternative, to be adopted as a whole, never mixed with Jolpica.
- **Triggers to reopen:** the list in [When this would be
  wrong](#when-this-would-be-wrong).
- **Also:** ADR-010's reference to Jolpica's `TERMS.md` of 2025-08-27 is out
  of date; the terms were updated on 2026-12-05 without changing the licence.

### If option 3 is chosen instead: a new ADR superseding ADR-002

- **Title:** "Use F1DB as the source of Formula 1 data". Status Accepted;
  supersedes ADR-002; amends ADR-006 and ADR-010.
- **Context:** Jolpica's limits and licence, F1DB's coverage, release cadence
  and CC BY 4.0 licence, and the comparison in this study.
- **Decision:**
  - The importer reads one F1DB release asset (SQLite or PostgreSQL dump),
    verified against the release checksum, and maps it to our tables; an
    import names the release it used.
  - Identifiers, position text and status follow F1DB; the status is derived
    as described here, and the rules are written down.
  - Standings: wins counted from race results; whether drivers and
    constructors without points are shown is decided here.
  - The daily import takes the latest release; a re-import is an import of a
    newer release.
  - ADR-006: the pacing and retry rules for Jolpica no longer apply to
    ingestion.
  - ADR-010: the public site and the historical data dump are published
    under CC BY 4.0 with an F1DB credit, and whether the dump is still needed.
- **Consequences:** a new importer and fixtures, a site change for team
  colours and flags, a one-person upstream, schema major versions to follow,
  and glossary entries that name Jolpica (Ingestion, Historical data dump)
  updated.
- **Alternatives:** options 1 and 2 of this study.

## Sources

- F1DB
  - [Repository][f1db-repo]
  - [README][f1db-readme]
  - [`LICENSE`][f1db-license] and [its history][f1db-license-history]
  - [Releases][f1db-releases]; [v2026.22.0][f1db-rel-22],
    [v2026.20.0][f1db-rel-20], [v2025.24.0][f1db-rel-2524]
  - [JSON schema changelog][f1db-changelog] and
    [JSON schema][f1db-schema]
  - [Commits][f1db-commits] and [contributors][f1db-contributors]
  - [Example race data, 2021 Belgian Grand Prix][f1db-yaml-spa]
  - Discussions [#6][f1db-d6], [#29][f1db-d29] and [#187][f1db-d187]
  - Issues [#184][f1db-i184], [#185][f1db-i185] and [#189][f1db-i189]
- Jolpica
  - [`TERMS.md`][j-terms], changed in [13970b9][j-terms-c1] and
    [04f1ebe][j-terms-c2]
  - [Rate limits][j-rate-limits]
  - [Database dumps][j-dumps]
  - API: [all races][j-all-races]; 1976 [races][j-1976-races],
    [results][j-1976-results], [driver standings][j-1976-ds],
    [constructor standings][j-1976-cs]; 2021 [races][j-2021-races],
    [results][j-2021-results], [driver standings][j-2021-ds],
    [constructor standings][j-2021-cs]
- Creative Commons: [CC BY-NC-SA 4.0 legal code][cc-by-nc-sa]
- This project: ADR-002, ADR-006, ADR-010, `GLOSSARY.md`, and
  `app/models.py`, `app/importer.py` and `web/` in formula-insights-api

[f1db-repo]: https://github.com/f1db/f1db
[f1db-readme]: https://github.com/f1db/f1db/blob/main/README.md
[f1db-license]: https://github.com/f1db/f1db/blob/main/LICENSE
[f1db-license-history]: https://github.com/f1db/f1db/commits/main/LICENSE
[f1db-releases]: https://github.com/f1db/f1db/releases
[f1db-rel-22]: https://github.com/f1db/f1db/releases/tag/v2026.22.0
[f1db-rel-20]: https://github.com/f1db/f1db/releases/tag/v2026.20.0
[f1db-rel-2524]: https://github.com/f1db/f1db/releases/tag/v2025.24.0
[f1db-changelog]: https://github.com/f1db/f1db/blob/main/CHANGELOG.md
[f1db-schema]: https://github.com/f1db/f1db/blob/main/src/schema/current/single/f1db.schema.json
[f1db-commits]: https://github.com/f1db/f1db/commits/main
[f1db-contributors]: https://github.com/f1db/f1db/graphs/contributors
[f1db-yaml-spa]: https://github.com/f1db/f1db/blob/main/src/data/seasons/2021/races/12-belgium/race-results.yml
[f1db-d6]: https://github.com/f1db/f1db/discussions/6
[f1db-d29]: https://github.com/f1db/f1db/discussions/29
[f1db-d187]: https://github.com/f1db/f1db/discussions/187
[f1db-i184]: https://github.com/f1db/f1db/issues/184
[f1db-i185]: https://github.com/f1db/f1db/issues/185
[f1db-i189]: https://github.com/f1db/f1db/issues/189
[j-terms]: https://github.com/jolpica/jolpica-f1/blob/main/TERMS.md
[j-terms-c1]: https://github.com/jolpica/jolpica-f1/commit/13970b9db6012b59e95aed944acc3aa52d8426d1
[j-terms-c2]: https://github.com/jolpica/jolpica-f1/commit/04f1ebe6c404255a81c229d2e891af322f6357d9
[j-rate-limits]: https://github.com/jolpica/jolpica-f1/blob/main/docs/rate_limits.md
[j-dumps]: https://github.com/jolpica/jolpica-f1/blob/main/docs/database_dumps.md
[j-all-races]: https://api.jolpi.ca/ergast/f1/races/?limit=100&offset=0
[j-1976-races]: https://api.jolpi.ca/ergast/f1/1976/races/?limit=100
[j-1976-results]: https://api.jolpi.ca/ergast/f1/1976/results/?limit=100&offset=0
[j-1976-ds]: https://api.jolpi.ca/ergast/f1/1976/driverstandings/?limit=100
[j-1976-cs]: https://api.jolpi.ca/ergast/f1/1976/constructorstandings/?limit=100
[j-2021-races]: https://api.jolpi.ca/ergast/f1/2021/races/?limit=100
[j-2021-results]: https://api.jolpi.ca/ergast/f1/2021/results/?limit=100&offset=0
[j-2021-ds]: https://api.jolpi.ca/ergast/f1/2021/driverstandings/?limit=100
[j-2021-cs]: https://api.jolpi.ca/ergast/f1/2021/constructorstandings/?limit=100
[cc-by-nc-sa]: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en
