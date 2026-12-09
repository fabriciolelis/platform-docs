# Modelling lap time and tyre degradation

- Issue: formula-insights-api#79
- Decision: kept for later (maintainer, 2026-12-09); formula-insights-api#79 stays open.
- Date checked: 2026-12-09
- Jolpica requests sent for this study: 7, each with `limit=1` except one
  page of 100 laps, to read totals and fields (listed in [Sources](#sources)).
  Other requests: 1 to `livetiming.formula1.com` and 2 to FastF1's mirror,
  without credentials, to see whether the data is open. FastF1 was not run:
  it now needs a Formula 1 account (see below). No season was downloaded.

## Summary

Recommendation: **keep the issue for later, and do not adopt FastF1 for the
public site.** If the idea is picked up, narrow it to a ready issue for a
descriptive page built from Jolpica only: lap times and pit stops per race,
stints drawn from the pit stops, and a pace-per-stint chart, with no compound
and no "one stop versus two stops" verdict.

- **FastF1's lap data is no longer open.** Since October 2026, Formula 1
  requires authentication on the data API that FastF1 reads, and FastF1 3.9
  added sign-in with an F1 TV Access account or higher
  ([FastF1 v3.9 changelog][ff1-cl39]). A request without credentials to
  `livetiming.formula1.com` returned `401` on 2026-12-09. FastF1 itself is MIT
  licensed, but the data is not: Formula 1's site terms call timing data and
  historical race data protected by copyright and database rights, and the
  F1 TV terms forbid data mining, redistribution and sharing access codes
  ([legal notices][f1-legal], [F1 TV terms][f1tv-terms]). A public site fed by
  a publication job that signs in to F1 TV would need a subscription stored
  as a CI secret and would run against those terms.
- **FastF1 is a second source in the sense of the ADR-002 amendment**, which
  says "Jolpica remains the only source of Formula 1 data". It also uses a
  second identifier scheme (three-letter codes and car numbers), and FastF1
  already merges Jolpica data into its own tables. Adopting it needs a new ADR.
- **Jolpica has part of the data.** Lap times by driver and lap from 1996,
  and pit stops (lap, stop number, duration) from 2011
  ([laps][j-doc-laps], [pit stops][j-doc-pitstops]). It has no compound, no
  tyre age, no track status and no weather. A race has about 1,100 lap rows,
  for example 1,129 for Bahrain 2024 ([probe][j-laps2024]).
- **Without compounds, the issue's main question cannot be answered well.**
  A one-stop versus two-stop comparison depends on how each compound
  degrades. Jolpica alone can show stints and pace drop per lap in a stint,
  but not which tyre was on the car, nor whether a set was new.
- **The cost in our pipeline is real either way.** Stored laps from 1996 are
  about 650,000 rows and about 7,700 paced Jolpica requests, about 17 hours
  at 450 an hour (ADR-006). The current season alone is about 310 requests,
  which a publication would repeat four times a day unless the importer
  fetches only races it lacks.

This is a close call between "keep for later" and "close". It turns on
whether a Jolpica-only page without compounds is still worth building. If the
maintainer wants the issue as written, with compounds and a strategy model,
the honest answer today is to close it, or to keep the modelling as a
private notebook outside the platform.

## The question

The issue proposes loading race sessions with FastF1 (every lap's time, tyre
compound, tyre age, stint and weather), plotting each driver's strategy,
cleaning the data (pit laps, safety car laps, outliers), training a
regression of lap time on tyre age, compound, lap number (as a stand-in for
fuel) and track temperature, and using it to compare a one-stop with a
two-stop strategy. It asks two questions for triage: store lap data in
PostgreSQL or keep it in FastF1's cache and serve results only, and whether
FastF1's range from 2018 is enough. No code changes come from this study.

## What the database stores today

Read from `app/models.py` in formula-insights-api: `Race`, `Driver`,
`Constructor`, `RaceResult`, `DriverStanding`, `DriverStandingConstructor`
and `ConstructorStanding`. There is no lap, pit stop, stint, tyre, track
status or weather table. `RaceResult` has position, position text, points and
status. Lap-level data would be new tables, a migration (ADR-007), a backfill
and a renewed historical data dump (ADR-010).

## FastF1: data, coverage, source and terms

**What it provides.** FastF1 3.10.0 (released 2026-11-28, MIT licence,
[repository][ff1-repo], [licence on PyPI][pypi-ff1]) returns a `Laps` table
per session. Its documented columns include `LapTime`, `LapNumber`, `Stint`,
`PitInTime`, `PitOutTime`, sector times, `Compound`, `TyreLife`,
`FreshTyre`, `TrackStatus`, `Position`, `Deleted` and `IsAccurate`
([timing data reference][ff1-timing]). Key details from that reference:

- `Compound` is SOFT, MEDIUM, HARD, INTERMEDIATE, WET or an unknown value.
  "The actual underlying compounds C1 to C5 are not differentiated."
- `TyreLife` counts laps on the set, including "laps in other sessions for
  used sets of tires". `FreshTyre` marks a set that was new at stint start.
- `TrackStatus` is a string of every status code seen during the lap.
- `IsAccurate` is false for in and out laps, laps under safety car or
  virtual safety car, the first lap after a safety car period, and laps with
  missing or inconsistent sector times.

Weather comes as a separate table per session, sampled once a minute: air
and track temperature, humidity, pressure, rainfall, wind direction and
speed ([`weather_data`][ff1-api-src]). It is per session time, not per lap,
so a lap model must join it by time.

**From which season.** The data reference says timing data, session
information, telemetry and position data "are available from 2018 onwards"
([data reference][ff1-dataref]). In the source, every event before 2018 has
`F1ApiSupport` false ([`events.py`][ff1-events-src]), and `Session.load`
then loads no laps, track status, weather or race control messages at all
([`core.py`][ff1-core-src]). So the 2018 limit is one gate for every field
the issue needs, not a per-field date. Gaps inside the range exist: the
changelogs fix missing or wrong tyre data in the 2018 Azerbaijan Grand Prix
and the 2024 Qatar Sprint, both caused by delayed source data
([v3.8 changelog][ff1-cl38], [v3.10 changelog][ff1-cl310]). Before 2018,
FastF1 serves only schedules and results, from Jolpica.

**Where the data comes from.** Lap, tyre, track status and weather data come
from Formula 1's live timing service at `https://livetiming.formula1.com`,
with an "experimental" fallback mirror at `livetiming-mirror.fastf1.dev`
"provided without any guarantees" ([`_api.py`][ff1-api-src],
[v3.4 changelog][ff1-cl34]). `Session.load` also fills results, driver
details and first-lap times from Jolpica, and its documentation says FastF1
"partially mixes data from multiple endpoints and data sources"
([`core.py`][ff1-core-src]).

**Authentication since October 2026.** FastF1 3.9.0 (2026-10-24) added
sign-in "after Formula 1 added a requirement for authentication to their
data APIs in October 2026" ([v3.9 changelog][ff1-cl39]). The documentation
says FastF1 "requires an active F1TV Access/Pro/Premium subscription to
access most of the available data". Tokens are "usually valid for four days"
and cannot be refreshed; unattended use means putting the account's email and
password in `F1_USERNAME` and `F1_PASSWORD` ([accounts][ff1-auth]). In the
source, every request to `livetiming.formula1.com` goes through an adapter
that adds the account's token ([`transport.py`][ff1-transport-src]). A probe
without credentials on 2026-12-09:

| URL | Status |
| --- | --- |
| `livetiming.formula1.com/static/2024/Index.json` | 401 |
| `livetiming-mirror.fastf1.dev/static/2024/Index.json` | 404 |
| the mirror's `TimingAppData.jsonStream` for the 2024 Bahrain race | 404 |

What the mirror holds, and under which terms, was not found.

**Terms of the data.** FastF1's MIT licence covers its code only. Its README
says FastF1 is "unofficial and are not associated in any way with the
Formula 1 companies" ([README][ff1-readme]). For the data:

- Formula 1's legal notices list "live timing data, historical race data"
  among material protected by "copyrights, database rights, trademarks". The
  site's material is "for your personal, non-commercial use only", and other
  uses need permission from Formula 1 ([legal notices][f1-legal]).
- The F1 TV subscription terms (last updated August 2025) say subscribers
  must not use the service "other than for personal, non-commercial
  purposes", must not use "any text or data mining or web scraping in
  relation to the Site or the Service" (9.2(k)), must not copy, store or
  distribute it (9.2(c)), and must "never share passwords or other access
  codes with anyone" (9.2(b)). Clause 9.2(f) limits use of "timing data,
  commentary feed or other application programming interface (API)"
  ([F1 TV terms][f1tv-terms]).

The site is non-commercial, but it is public, and a publication job would
download, store and redistribute derived timing data from an F1 TV account
held in a CI secret. That reads as outside these terms. Whether derived
numbers (a degradation rate, a stint chart) count as the data itself is a
legal question this study cannot settle; it is listed under
[Not verified](#not-verified). Before October 2026 the same data was
reachable without an account, which is why the issue's sources, and public
projects such as Armchair Strategist ([FastF1 docs][ff1-index]), could use it
freely.

**Rate limits and cache.** FastF1 throttles every API to one request per
0.25 s, raises an error above 500 calls an hour, and above 200 an hour to
`jolpi.ca` ([`req.py`][ff1-req-src]). Those Jolpica calls share our IP's
budget of 500 an hour with the importer, which paces itself to 450
(ADR-006). Caching is on by default in two stages, raw HTTP responses and
parsed data ([`req.py`][ff1-req-src]). A comment in the documentation source,
not rendered on the site, says a session is "~50-100mb"
([docs `index.rst`][ff1-index]); that includes telemetry. The size of a
laps-only cache for one season was not measured, because loading a session
now needs an F1 TV account. Data is "usually available within 30-120 minutes
after the end of a session" ([data reference][ff1-dataref]).

**Dependency cost.** `fastf1` 3.10.0 is a 0.1 MB wheel, but it requires
pandas (12.0 MB for Python 3.12 on Linux x86_64), matplotlib (9.9 MB), scipy
and numpy (35.3 and 15.7 MB, measured in `research/race-prediction.md`),
plus `cryptography`, `pydantic`, `pyjwt`, `requests-cache`, `signalrcore` and
`websockets` ([`pyproject.toml`][ff1-pyproject], [pandas][pypi-pandas],
[matplotlib][pypi-mpl]). As with the model in `race-prediction.md`, this
would run as a separate extra on the GitHub runner, like the renderer's
`web` extra in `scripts/publish-site.sh`, so the API image and its Trivy scan
(`api-checks.yml`, failing on HIGH or CRITICAL) would not change.

## ADR-002: the conflict

ADR-002's decision covers "historical season, race, driver, constructor, and
results data" from Jolpica, defers OpenF1 "as an optional future live-data
source", and says "A future live-data feature will require a new ADR and
separate cost/security review". Its amendment of 2026-12-09 says:

- "Jolpica remains the only source of Formula 1 data."
- "Never mixed." The reasons given are the licence of the public site and
  that "one database would hold two identifier schemes for the same drivers
  and constructors".
- "If the project moves, it moves as a whole, in a new ADR that supersedes
  this one."

**Is FastF1 a second source, or a separate dataset for a separate feature?**
Laps are not in the ADR's list of data types, so one could argue a lap
feature is outside its scope. The amendment closes that reading: it speaks of
"Formula 1 data", not of results. FastF1 also fails the two reasons the
amendment gives. Its tables identify drivers by three-letter code and car
number, not Jolpica's `driverId`, so a page joining laps to our results needs
a mapping between schemes. And its timing data carries Formula 1's terms
next to Jolpica's CC BY-NC-SA 4.0 on the same page. FastF1 even mixes the two
inside one session load. The precise conflict: **the issue, as written,
adds Formula 1 live timing as a second source of Formula 1 data, which the
amendment rejects; doing it needs a new ADR, and that ADR would now also have
to accept an authenticated, subscription-only source.**

**Jolpica only.** Measured on 2026-12-09:

| Probe | Result |
| --- | --- |
| Laps, 1995 round 1 | 0 rows ([probe][j-laps1995]) |
| Laps, 1996 round 1 | 812 rows ([probe][j-laps1996]) |
| Laps, 2024 round 1 (Bahrain) | 1,129 rows; a page of 100 returned 100 ([probe][j-laps2024]) |
| Laps, 2026 last round (Abu Dhabi, 2026-12-06, round 23) | 1,154 rows, three days after the race ([probe][j-laps2026]) |
| Pit stops, 2010 round 1 | 0 rows ([probe][j-pit2010]) |
| Pit stops, 2011 round 1 | 45 rows ([probe][j-pit2011]) |
| Pit stops, 2024 round 1 | 43 rows ([probe][j-pit2024]) |

This matches the documentation: laps from 1996, pit stops from 2011
([laps][j-doc-laps], [pit stops][j-doc-pitstops]). A lap row has `driverId`,
`position` and `time`. A pit stop row has `driverId`, `lap`, `stop`, `time`
of day and `duration`, which includes pit entry and exit. Neither endpoint
has compound, tyre age, new or used set, track status, or weather. The laps
endpoint needs a season and a round, with at most 100 rows a page
([query parameters][j-readme-docs]), and Jolpica's rate limit page suggests
exactly that pattern ([rate limits][j-rate]).

With Jolpica only, a stint is the run of laps between two pit stops, and
"tyre age" becomes laps since the last stop. That assumes a new set at every
stop, which is often false: FastF1's own `TyreLife` counts laps from earlier
sessions on used sets. Safety car laps must be guessed from field-wide slow
laps, because there is no track status. What can be built: a stint chart
without colours, lap times per driver, pace drop per lap within each stint,
and pit stop durations, from 2011. What cannot: degradation per compound, and
therefore a one-stop versus two-stop comparison that means anything.

## Method

**Published lap time models.** The main peer-reviewed work on Formula 1 race
strategy simulation is from the Technical University of Munich:

- Heilmeier and colleagues model each lap as a base lap time plus separate
  terms for tyres, fuel mass, car, driver, grid position and pit stops
  ([Heilmeier et al. 2020a][h2020a]). Their open-source simulation offers
  linear, quadratic, cubic and logarithmic degradation in tyre age, each per
  compound ([`calc_tire_degradation.py`][tum-degr]). It adds a fixed loss for
  cold tyres on the first lap of a stint ([`tireset.py`][tum-tireset]).
- In the follow-up paper the authors write that "the linear degradation
  model is mostly used anyway, as it is the most robust model". They warn
  that changes between seasons (new compounds in 2016 and 2018, compounds
  removed in 2019, larger tyres from 2017) make training on several seasons
  difficult ([Heilmeier et al. 2020b][h2020b]).
- **Fuel.** The simulation models fuel as a mass sensitivity times the fuel
  left. One fitted parameter file, Spa 2015, uses 0.045 s per kg
  ([`pars_Spa_2015.ini`][tum-spa]). The same file has pit losses of about
  3.4 s on the in-lap and 12.8 s on the out-lap, and a cold-tyre loss of
  1.0 s. These are values for one race, not general constants. The fuel load
  falls about linearly with lap number, so in a regression "lap number"
  stands in for fuel, as the issue says.
- **Data.** Their database covers 2014 to 2019, 131,527 laps in 121 races,
  built on Ergast lap times and pit stops, with compounds and safety car
  phases added by hand ([Heilmeier et al. 2020a][h2020a],
  [Heilmeier et al. 2020b][h2020b], [f1-timing-database][tum-db]). That is
  about 1,090 laps a race, which agrees with the Jolpica probes above.
- **One stop versus two.** In their example race, the best one-stop took
  5,237.65 s and the best two-stop 5,240.95 s, a gap of 3.3 s over the race.
  They only prefer an extra stop if it saves at least 2 s, because each stop
  adds risk ([Heilmeier et al. 2020b][h2020b]). Gaps of a few seconds over a
  race are well within the error of a simple regression.

**Cleaning with FastF1.** The tools the issue needs exist in the API
([`core.py`][ff1-core-src]):

- `pick_wo_box()` drops in-laps and out-laps (`PitInTime` or `PitOutTime`
  set); `pick_box_laps()` returns them.
- `pick_track_status(status, how)` filters on the codes in `TrackStatus`:
  `1` track clear, `2` yellow, `4` safety car, `5` red flag, `6` virtual
  safety car, `7` virtual safety car ending ([`track_status_data`][ff1-api-src]).
  `how="none"` with `"4567"` keeps laps with none of those codes.
- `pick_quicklaps()` keeps laps under 107% of the fastest by default.
- `pick_accurate()` keeps laps that pass the accuracy check above, and
  `pick_not_deleted()` drops laps deleted by the stewards.
- The gallery example for strategy plots groups laps by driver, stint and
  compound and counts laps per group ([`plot_strategy.py`][ff1-ex-strategy]).

**Is a linear regression sound for this comparison?** For the shape of
degradation within a stint, the TUM work supports a linear model as the
robust choice. For a one-stop versus two-stop verdict, it is fragile:

- **Fuel and tyre age are confounded.** Within the first stint, lap number
  and tyre age rise together. They can be told apart only across stints,
  where tyre age resets and lap number does not. A model fitted on one
  driver's one-stop race has one reset to learn from.
- **Track evolution has the same sign as fuel.** Both make laps faster as
  the race goes on, so the "fuel" coefficient also absorbs a rubbering-in
  track. No primary source quantifying this was found.
- **Traffic and tyre management.** Lap time reflects how hard the driver
  pushes, not only the tyre. Drivers stuck behind a slower car, or managing
  tyres to reach a planned stop, show less degradation than the tyre has.
  The TUM simulation has no explicit traffic model ([Heilmeier et al.
  2020a][h2020a]).
- **Warm-up.** The out-lap and the first flying lap of a stint are slower
  for reasons unrelated to wear; the simulation adds a fixed cold-tyre loss.
- **Compounds across races and years.** FastF1's SOFT, MEDIUM and HARD are
  the labels of the weekend; since 2019 Pirelli nominates three of five
  compounds, C1 to C5, for each race ([Pirelli 2019][pirelli-2019]), and
  FastF1 does not say which. Pooling "SOFT" across races mixes different
  rubber. The model should be fitted per race, or per race and compound.
- **Safety cars decide strategies.** A stop under a safety car or virtual
  safety car costs much less (the Spa 2015 file has 0.6 s and 3.6 s in and
  out under a safety car, against 3.4 s and 12.8 s under green). A
  comparison of planned strategies on green-flag pace ignores the event that
  often decides the real one.
- **Small differences.** If the two strategies differ by a few seconds, the
  page must show the uncertainty, or it will present noise as an answer.

## Storage, pipeline and cost

**Row counts.** About 1,100 lap rows a race (1,129 and 1,154 in the probes,
about 1,090 on average in the TUM database). Pit stops are about 40 to 50 a
race. Estimates, from round counts not checked season by season:

| Range | Races (approx.) | Lap rows (approx.) | Jolpica requests (12 a race + 1 for pit stops) |
| --- | --- | --- | --- |
| One season (24 races) | 24 | 26,000 | about 310 |
| FastF1's range, 2018 to 2026 | about 196 | 215,000 | about 2,500 |
| Jolpica's range, 1996 to 2026 | about 590 | 650,000 | about 7,700 |

At 450 requests an hour (ADR-006), a backfill of 1996 to 2026 takes about
17 hours; of 2011 on (where pit stops exist, about 330 races), about 10 hours. The table size
in PostgreSQL is small, tens of MB for every lap since 1996, but this was
estimated, not measured.

**The three options in the issue.**

1. **PostgreSQL tables** (`laps`, `pit_stops`, keyed on our race and
   `driverId`). Fits ADR-010: the publication restores the dump, renders
   from the API, and the page shows the date of the data. Changes: a
   migration, a new importer step, a backfill, a renewed historical data
   dump, and API endpoints for the renderer. In each publication the
   importer re-imports the current season (`app.cli current` in
   `scripts/publish-site.sh`); with laps that is about 300 more requests,
   17 minutes at 18 a minute, against a 30-minute timeout in
   `publication.yml`. Four publications a day (ADR-011) would be about 1,200
   requests a day for data that changes once a race weekend. The importer
   would have to fetch laps only for races that have none stored.
2. **FastF1's cache.** Not an option for the public site: the cache only
   avoids repeat downloads on one machine, the publication runs on a fresh
   GitHub runner each time, and filling the cache needs an F1 TV account.
   Committing or uploading the cache would redistribute raw timing data.
3. **Precomputed results only.** A small file per race (stints, fitted
   degradation per stint) computed offline and rendered by the site. It
   keeps the publication fast and the database unchanged, but the numbers
   would still be derived from FastF1 data, so the terms question above
   remains. With Jolpica as the input, this option is the same as 1 with
   the computation moved earlier.

**The throwaway database.** Unlike the predictions of #78, this page is
descriptive: it explains past races. Recomputing it in every publication
from restored data is correct, because nothing must be frozen before an
event. So the publication's ephemeral PostgreSQL is not a problem here; the
cost is the dump size and the requests.

**Network calls during a publication.** With Jolpica, only Jolpica, as now.
With FastF1, three hosts: Formula 1's authentication service, live timing,
and Jolpica (from inside FastF1, at up to 200 calls an hour, which shares our
IP's budget). FastF1 data is usually ready 30 to 120 minutes after a session;
Jolpica had the Abu Dhabi laps three days after the race, but how soon they
appear was not measured.

**Current schedule.** `publication.yml` in the clone checked runs once a day
(`17 7 * * *`); ADR-011 moves it to four a day.

## Presentation

What a page could show, per race, on the static site:

- **Strategy chart** (Jolpica): one bar per driver, split at each pit stop,
  like FastF1's gallery example but without compound colours. From 2011.
- **Lap time chart** (Jolpica): lap times per driver, with pit laps marked
  and slow laps under a likely safety car shaded or removed by a stated rule.
- **Pace drop per stint** (Jolpica): the slope of lap time against laps in
  the stint, after removing in-laps, out-laps and the first lap, with a
  fuel correction stated on the page (for example "laps corrected by a
  fixed X s per lap, an assumption").
- **Degradation curves by compound and a one-stop versus two-stop
  comparison**: only with compound data, so only with FastF1 or another
  source and a new ADR.

**Risk of showing model output as fact.** A degradation slope is an estimate
from a few dozen noisy laps, confounded with fuel, track evolution and
traffic. A "one stop was 3 s faster" line would look like a fact and be
inside the error. The page should label fitted values as estimates, show
the laps they come from, state the cleaning rules and the fuel assumption,
and show a range rather than one number. A comparison of strategies should
not be shown unless the range excludes zero. Visitors also compare with
what the broadcast said; a model that disagrees with the teams' known
choices needs a stated reason, or it reads as an error.

## Options for triage

1. **Close.** The issue as written depends on FastF1 data that now needs an
   F1 TV account and conflicts with ADR-002 and the F1 TV terms. Nothing
   changes on the site.
2. **Keep for later (recommended for now).** Record the facts above in the
   issue, and reopen on one of the triggers below.
3. **Turn into a ready issue, narrowed to Jolpica (the close alternative).**
   Store laps and pit stops from 2011, fetch laps only for races without
   them, backfill (about 10 hours), renew the dump, and add a race page with
   a strategy chart, lap times and pace drop per stint, all labelled. No
   compound and no strategy verdict.
4. **Turn into a ready issue as written, with FastF1.** Not recommended. It
   needs a new ADR superseding ADR-002, a paid account in CI, and a reading
   of Formula 1's terms that this study does not support.

A fifth path sits outside the platform: the maintainer can run the FastF1
analysis in a personal notebook with their own F1 TV account for personal,
non-commercial study, and publish nothing from it on the site.

## When this would be wrong

- **Formula 1 grants permission, or publishes timing data under an open
  licence.** Then the terms obstacle goes, and the question is only ADR-002.
- **Jolpica adds tyre compounds or stints.** Then option 3 can answer the
  issue's question without a second source.
- **The project moves to a source with tyre data, as a whole (ADR-002
  triggers).** The comparison changes; F1DB was studied for results, and
  whether it has compounds was not checked here.
- **The maintainer reads the terms differently**, for example that derived
  slopes are not the data, and wants to accept that risk. That is a legal
  judgement, not a technical one.
- **The goal is the method, not the page.** Then the private notebook path
  gives the learning without touching the platform.

## Not verified

- Whether a public, non-commercial site showing numbers derived from F1
  live timing data breaches Formula 1's terms. The terms were read; no
  legal advice was taken.
- Whether "the Service" in the F1 TV terms covers the live timing API that
  FastF1 reads with the account's token.
- What FastF1's mirror holds, who runs it, and its terms.
- The size of a FastF1 cache for one season with laps and weather only.
  Loading a session needs an F1 TV account, which this study did not use.
- Field-level gaps inside 2018 to 2026 beyond those in FastF1's changelogs.
- Round counts per season other than 2024 (24, from the fixture) and 2026
  (23, from Jolpica); the row and request estimates use approximate counts.
- Jolpica lap and pit stop coverage season by season: only round 1 of 1995,
  1996, 2010, 2011 and 2024, and the last round of 2026, were checked.
- How soon after a race Jolpica publishes laps and pit stops.
- The size of the lap tables in PostgreSQL and in the dump.
- A primary source quantifying track evolution or traffic effects on lap
  time; none was found.
- Pirelli's compound nominations race by race.
- Whether OpenF1, named in ADR-002, still serves lap and stint data without
  authentication after October 2026.

## Sources

- This project: ADR-002 and its amendment, ADR-006 and its amendment,
  ADR-007, ADR-010, ADR-011, `GLOSSARY.md`, `research/race-prediction.md`; in
  formula-insights-api `app/models.py`, `scripts/publish-site.sh`,
  `pyproject.toml`, `.github/workflows/publication.yml`,
  `.github/workflows/api-checks.yml`
- FastF1
  - [Repository][ff1-repo], [README][ff1-readme],
    [`pyproject.toml`][ff1-pyproject], [PyPI][pypi-ff1]
  - Documentation: [index][ff1-index], [data reference][ff1-dataref],
    [timing data][ff1-timing], [accounts][ff1-auth]
  - Changelogs: [v3.4][ff1-cl34], [v3.8][ff1-cl38], [v3.9][ff1-cl39],
    [v3.10][ff1-cl310]
  - Source: [`core.py`][ff1-core-src], [`_api.py`][ff1-api-src],
    [`events.py`][ff1-events-src], [`req.py`][ff1-req-src],
    [`transport.py`][ff1-transport-src],
    [`plot_strategy.py`][ff1-ex-strategy]
- Formula 1: [legal notices][f1-legal], [F1 TV subscription terms][f1tv-terms]
- Jolpica
  - Docs: [laps][j-doc-laps], [pit stops][j-doc-pitstops],
    [query parameters][j-readme-docs], [rate limits][j-rate]
  - API requests sent on 2026-12-09: laps [1995][j-laps1995],
    [1996][j-laps1996], [2024][j-laps2024], [2026][j-laps2026]; pit stops
    [2010][j-pit2010], [2011][j-pit2011], [2024][j-pit2024]
- TUM race simulation: [Heilmeier et al. 2020a][h2020a],
  [Heilmeier et al. 2020b][h2020b], [`calc_tire_degradation.py`][tum-degr],
  [`tireset.py`][tum-tireset], [`pars_Spa_2015.ini`][tum-spa],
  [f1-timing-database][tum-db]
- Pirelli: [2019 tyres][pirelli-2019]
- PyPI: [pandas][pypi-pandas], [matplotlib][pypi-mpl]

[ff1-repo]: https://github.com/theOehrly/Fast-F1
[ff1-readme]: https://github.com/theOehrly/Fast-F1/blob/main/README.md
[ff1-pyproject]: https://github.com/theOehrly/Fast-F1/blob/main/pyproject.toml
[pypi-ff1]: https://pypi.org/project/fastf1/3.10.0/
[ff1-index]: https://github.com/theOehrly/Fast-F1/blob/main/docs/index.rst
[ff1-dataref]: https://docs.fastf1.dev/data_reference/index.html
[ff1-timing]: https://docs.fastf1.dev/api_reference/timing_data.html
[ff1-auth]: https://docs.fastf1.dev/api_reference/accounts_auth.html
[ff1-cl34]: https://github.com/theOehrly/Fast-F1/blob/main/docs/changelog/v3.4.x.rst
[ff1-cl38]: https://github.com/theOehrly/Fast-F1/blob/main/docs/changelog/v3.8.x.rst
[ff1-cl39]: https://github.com/theOehrly/Fast-F1/blob/main/docs/changelog/v3.9.x.rst
[ff1-cl310]: https://github.com/theOehrly/Fast-F1/blob/main/docs/changelog/current.rst
[ff1-core-src]: https://github.com/theOehrly/Fast-F1/blob/main/fastf1/core.py
[ff1-api-src]: https://github.com/theOehrly/Fast-F1/blob/main/fastf1/_api.py
[ff1-events-src]: https://github.com/theOehrly/Fast-F1/blob/main/fastf1/events.py
[ff1-req-src]: https://github.com/theOehrly/Fast-F1/blob/main/fastf1/req.py
[ff1-transport-src]: https://github.com/theOehrly/Fast-F1/blob/main/fastf1/internals/f1account/transport.py
[ff1-ex-strategy]: https://github.com/theOehrly/Fast-F1/blob/main/examples/results_strategy/plot_strategy.py
[f1-legal]: https://formula1.com/en/information/legal-notices.7egvZU48hzrypubGBNcQKt
[f1tv-terms]: https://www.formula1.com/en/information/f1-tv-subscription-terms.384sQqjslhQ2Rhm1LdKgfD
[j-doc-laps]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/laps.md
[j-doc-pitstops]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/pitstops.md
[j-readme-docs]: https://github.com/jolpica/jolpica-f1/blob/main/docs/README.md
[j-rate]: https://github.com/jolpica/jolpica-f1/blob/main/docs/rate_limits.md
[j-laps1995]: https://api.jolpi.ca/ergast/f1/1995/1/laps.json?limit=1
[j-laps1996]: https://api.jolpi.ca/ergast/f1/1996/1/laps.json?limit=1
[j-laps2024]: https://api.jolpi.ca/ergast/f1/2024/1/laps.json?limit=100
[j-laps2026]: https://api.jolpi.ca/ergast/f1/2026/last/laps.json?limit=1
[j-pit2010]: https://api.jolpi.ca/ergast/f1/2010/1/pitstops.json?limit=1
[j-pit2011]: https://api.jolpi.ca/ergast/f1/2011/1/pitstops.json?limit=1
[j-pit2024]: https://api.jolpi.ca/ergast/f1/2024/1/pitstops.json?limit=1
[h2020a]: https://doi.org/10.3390/app10124229
[h2020b]: https://doi.org/10.3390/app10217805
[tum-degr]: https://github.com/TUMFTM/race-simulation/blob/master/helper_funcs/src/calc_tire_degradation.py
[tum-tireset]: https://github.com/TUMFTM/race-simulation/blob/master/racesim/src/tireset.py
[tum-spa]: https://github.com/TUMFTM/race-simulation/blob/master/racesim/input/parameters/pars_Spa_2015.ini
[tum-db]: https://github.com/TUMFTM/f1-timing-database
[pirelli-2019]: https://press.pirelli.com/whats-new-with-pirellis-2019-formula-1-tyres/
[pypi-pandas]: https://pypi.org/project/pandas/3.1.2/
[pypi-mpl]: https://pypi.org/project/matplotlib/3.11.2/
