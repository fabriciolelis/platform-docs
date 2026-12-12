# Identifying the driver from one lap of telemetry

- Issue: formula-insights-api#80
- Decision: option 1, closed as a feature of the public site (maintainer,
  2026-12-11); formula-insights-api#80 closed as `wontfix`. ADR-012, decided
  the same day, allows OpenF1 for Race Tracker only, so the idea could
  return there, in a new issue.
- Date checked: 2026-12-11
- OpenF1 API requests sent for this study: 4, without credentials, for one
  race, one driver and one lap: the session, the lap, the car data and the
  location of that lap (listed in [Sources](#sources)). Other requests:
  11 read-only calls to GitHub's API to read OpenF1's and FastF1's source,
  10 documentation, legal and paper pages, and 2 web searches. FastF1 was
  not run: it needs a Formula 1 account. No session was downloaded in full.
- Follow-up checks on 2026-12-11, to close the points first left open: 9
  more OpenF1 API requests (race sessions of 2025 and 2026, lap 10 of both
  Abu Dhabi races, one lap of car data in each and its location in 2026, and the full 2026 Abu Dhabi
  race of one driver: car data and location), 1 request to
  `livetiming.formula1.com` without credentials, 5 pages of openf1.org,
  Formula 1's legal notices, the paper's repository record, the arXiv API
  for one abstract, and 1 web search. The full race of one driver was loaded
  into a throwaway `postgres:16-alpine` container to measure its size.

## Summary

Recommendation: **close the issue as a feature of the public site, and do
not adopt OpenF1 or FastF1.** If the maintainer wants the learning, the
analysis can be done in a private notebook with OpenF1, and nothing from it
published on the site.

- **Both sources serve the same Formula 1 live timing data.** OpenF1's
  ingestor reads `livetiming.formula1.com`, and since 2026-10-29 it sends an
  "F1TV subscription token" to do so ([OpenF1 commit `f30eb5c`][of1-f30eb5c],
  [`historical/main.py`][of1-hist-main]). FastF1 reads the same service and
  the same `CarData.z` stream, and needs an F1 TV account since October 2026
  ([`_api.py`][ff1-api-src], [FastF1 v3.9 changelog][ff1-cl39]). So Formula
  1's terms apply to the data either way. They call live timing data and
  historical race data protected by "database rights" and allow "personal,
  non-commercial use only" ([legal notices][f1-legal]). The same clause
  covers the historical race data the site already shows from Jolpica, so
  the terms alone do not decide this; the token and ADR-002 do.
- **OpenF1 is open to read, but not free to republish.** Historical data
  from 2023 "is free and accessible without authentication"; live data needs
  a paid tier of EUR 9.90 a month ([docs][of1-docs], [home page][of1-home]).
  The site is labelled CC BY-NC-SA 4.0, and OpenF1 says it "does not claim
  ownership of Formula 1 data" ([home page][of1-home]). It cannot grant
  rights it does not hold.
- **It is a second source under ADR-002.** The 2026-12-09 amendment says
  "Jolpica remains the only source of Formula 1 data", and rejects mixing
  sources. OpenF1 and FastF1 identify drivers by car number, not by
  Jolpica's `driverId`. Jolpica has no telemetry, so unlike #79 there is no
  Jolpica-only version of this idea.
- **A one-lap classifier mostly learns the car.** Top speed, RPM, gear use
  and DRS differ by team. Only a teammate comparison (same car, same
  session) isolates the driver. The one published Formula 1 attempt found
  reports 78.3% accuracy from season-level features, not from one lap, and
  says car performance dominates ([Taylor and Secco 2026][taylor2026]).
- **Telemetry would dwarf the database.** The full 2026 Abu Dhabi race
  session of one driver is 67,701 rows and 10.1 MB as JSON, 6.4 MB in
  PostgreSQL with an index, and 0.54 MB in a `pg_dump` (measured). The
  whole historical data dump of 1950 to 2026 is 0.34 MB. One race for 22
  drivers would make the dump about 35 times larger; a season of races,
  about 850 times (derived, see [Storage](#storage-pipeline-and-cost)).
- **2026 cars have no DRS.** The 2026 rules replaced DRS with active
  aerodynamics and an Overtake Mode ([FIA][fia-2026]). In OpenF1, `drs` is
  empty in every 2026 race sample measured. A model trained on 2023 to 2025
  laps would use a channel that no longer exists.

This is a close call between "close" and "keep for later". Keeping it open
makes sense only if the maintainer expects one of the triggers in
[When this would be wrong](#when-this-would-be-wrong) to happen. All of them
depend on Formula 1, OpenF1 or a new ADR, not on work in this project.

## The question

The issue proposes pulling telemetry for every driver from OpenF1 (2023
onwards) or FastF1. Telemetry is the car's sensor data along a lap: speed,
RPM, gear, throttle, brake and DRS. The plan is to overlay two drivers'
speed traces on the same lap, turn each lap into features (braking points,
minimum corner speed, time at full throttle), train a classifier that
predicts the driver from one lap, and show which features matter most as
"each driver's style". It asks two questions for triage: OpenF1 or FastF1,
and what to store, if anything. No code changes come from this study.

## What the database stores today

Read from `app/models.py` in formula-insights-api: `Race`, `Driver`,
`Constructor`, `RaceResult`, `DriverStanding`, `DriverStandingConstructor`
and `ConstructorStanding`. There is no session, lap, telemetry or position
table. Drivers are keyed by Jolpica's `driverId` (for example
`max_verstappen`); `RaceResult.number` holds the car number as text. Every
telemetry source keys data by car number and by its own session key, so a
join to our data needs a mapping per season. Any stored telemetry or
features would be new tables, a migration (ADR-007), an import step and a
renewed historical data dump (ADR-010).

## Data sources

### OpenF1

**What it provides.** The `car_data` endpoint returns "Some data about each
car, at a sample rate of about 3.7 Hz": `brake`, `date`, `driver_number`,
`drs`, `meeting_key`, `n_gear`, `rpm`, `session_key`, `speed` (km/h) and
`throttle` (percent). `brake` is "pressed (`100`) or not (`0`)". The DRS
values are mapped from FastF1, and some (2, 3, 9) are marked unknown. The
`location` endpoint gives `x`, `y` and `z` at about 3.7 Hz. It is "Useful
for gauging their progress along the track, but lacks details about lateral
placement", and its origin "appears to be arbitrary" ([docs][of1-docs]). In
the source, `car_data` reads the live timing topic `CarData.z` and keeps
channels 0, 2, 3, 4, 5 and 45 ([`car_data.py`][of1-cardata]).

**Probe.** One lap of one driver: Max Verstappen (car 1), lap 10 of the 2024
Bahrain Grand Prix (session 9472), 96.96 s.

| Request | Rows | Bytes (JSON) | Notes |
| --- | --- | --- | --- |
| [session][of1-p-session] | 1 | 352 | session key 9472 |
| [lap 10][of1-p-lap] | 1 | 499 | sectors, three speed traps, mini-sectors |
| [car data in the lap][of1-p-car] | 366 | 61,176 | 3.77 rows a second; gaps 0.16 to 0.68 s, median 0.24 s; `brake` only 0 or 100 |
| [location in the lap][of1-p-loc] | 374 | 47,294 | about 3.86 rows a second |

At 280 km/h a car covers about 78 m a second, so at 0.24 s between samples
it moves about 19 m. A braking point read from this data is only known to
within about 20 m on a fast straight. The brake channel is on or off, so
brake pressure is not available.

**Coverage.** "Data is available from the 2023 season onwards"
([home page][of1-home]). Commit `2ad526e` (2026-11-27) makes the historical
ingestor "Skip unavailable historical live timing topics on HTTP 403"
([commits][of1-commits]). Some topics may therefore be missing for sessions
ingested after Formula 1 added authentication. The follow-up probes found
24 race sessions for 2025 and 25 for 2026, the last being Abu Dhabi on
2026-12-06 ([2025][of1-p-s2025], [2026][of1-p-s2026]). Lap 10 of both Abu
Dhabi races had laps for 20 and 21 drivers, and one lap of car data for one
driver in each race came back complete (337 and 331 rows). The full 2026
race of car 12 returned 33,424 car data rows and 34,277 location rows, from
12:09 to 14:39 UTC, so the formation and the time on the grid are included
([car data][of1-p-full], [location][of1-p-fullloc]). The topics this study
needs were therefore present for the latest race. Which other topics are
missing after the `403` change was not checked.

**Data quirks found in the probes.** In the 2026 race, `drs` is `null` in
all 33,424 rows. `brake` takes the value `104` in 2,958 rows, which the docs
do not list (they give only `0` and `100`). In 2024 and 2025 `drs` has
values.

**Authentication and paid tier.** "Historical data (from 2023 onwards) is
free and accessible without authentication." "Real-time data requires" a
paid subscription ([docs][of1-docs]). The home page lists a free Community
tier and a Sponsor tier at "€9.90 / month", which adds live data during
sessions ([home page][of1-home]). The four probes above were answered
without credentials on 2026-12-11.

**Rate limits and response size.** Free: "Up to 3 requests per second and
30 requests per minute". Sponsor: twice that ([home page][of1-home]). The
probe responses carried no rate-limit headers. One request returned a full
race session for one driver: 5.7 MB of car data in 2.6 s, and 4.4 MB of
location. No page limit or truncation was seen.

**Units of `x`, `y`, `z`.** OpenF1 does not state them. At Yas Marina the
2026 race spans about 8,000 units across and 17,000 units top to bottom.
Read as tenths of a metre, FastF1's unit for the same stream, that is 0.8 km
by 1.7 km, a plausible size for the circuit. It is an inference, not a
statement from OpenF1.

**Where its data comes from.** The home page says data is "aggregated from
public sources" ([home page][of1-home]). The source is more precise. The
historical ingestor's `BASE_URL` is `https://livetiming.formula1.com/static`,
and every request sends `Authorization: Bearer` with `F1_TOKEN`
([`historical/main.py`][of1-hist-main]). The commit that added it, "Fix
historical data downloads" (2026-10-29), tells operators to "Set `F1_TOKEN`
to an F1TV subscription token" ([commit `f30eb5c`][of1-f30eb5c]). So OpenF1
is a cache of Formula 1 live timing, fetched with an F1 TV account.

**Licence and terms.** The repository's `LICENSE` is Creative Commons
Attribution-NonCommercial-ShareAlike 4.0 ([`LICENSE`][of1-license]), and the
home page footer says "Licensed under CC BY-NC-SA 4.0". The same page says
OpenF1 is for "educational purposes, personal learning projects, research,
and non-commercial fan engagement", that other uses should "contact us to
discuss appropriate licensing", and, in the FAQ, that credits are not
required. It "does not claim ownership of Formula 1 data, trademarks, or
broadcasts" ([home page][of1-home]). The docs say it "is an unofficial
project and is not associated in any way with the Formula 1 companies"
([docs][of1-docs]). The footer of the home page adds that it "is not
associated, affiliated, endorsed, or sponsored by Formula One World
Championship Limited, Formula One Management, Formula One Licensing B.V., or
any of their subsidiaries" ([home page][of1-home]). So there is no
agreement with Formula 1, by OpenF1's own statement. No separate terms page
exists: `/terms`, `/terms-of-use`, `/legal` and `/tos` all return `404`.

The licence label and the FAQ disagree on credits. More important, a CC
licence covers only what the licensor owns. OpenF1 says it does not own the
data, so its licence cannot clear a public site of Formula 1's terms.

### FastF1

**What it provides.** FastF1 reads the same two live timing streams:
`CarData.z` for telemetry channels and `Position.z` for coordinates
([`_api.py`][ff1-api-src]). Its docstrings say the car data stream has "a
sample rate of (usually) 240ms" and the position stream "(usually) 220ms".
Its telemetry has `Speed`, `RPM`, `nGear`, `Throttle`, `Brake` (a boolean),
`DRS`, and `X`, `Y`, `Z` in tenths of a metre, plus `Status` (on or off
track). It merges the two streams and interpolates, and its own reference
warns that interpolation "is detrimental for overall accuracy"
([telemetry reference][ff1-telemetry]). Telemetry is "available from 2018
onwards" ([data reference][ff1-dataref]).

**Authentication.** FastF1 3.9 (released 2026-10-24) added sign-in with "an
F1TV Access account (or higher plan)", "after Formula 1 added a requirement
for authentication to their data APIs in October 2026" ([v3.9
changelog][ff1-cl39]). `research/tyre-degradation.md` found on 2026-12-09
that `livetiming.formula1.com` returns `401` without credentials, that
tokens last about four days, and that unattended use needs the account's
email and password as environment variables. A request for
`/static/2024/Index.json` without credentials returned `401` again on
2026-12-11.

**Rate limits and licence.** FastF1's code is MIT; its rate limits (one
request per 0.25 s, an error above 500 an hour) and cache are described in
`research/tyre-degradation.md`. The data carries Formula 1's terms, below.

### Comparison

| | OpenF1 | FastF1 |
| --- | --- | --- |
| Telemetry from | 2023 | 2018 |
| Underlying data | Formula 1 live timing, `CarData.z` | Formula 1 live timing, `CarData.z` and `Position.z` |
| Sampling | about 3.7 Hz (3.77 measured) | about 4.2 Hz car data, 4.5 Hz position; resampled and interpolated |
| Our credentials needed | No, for historical data | Yes, F1 TV Access or higher |
| Rate limit | 30 a minute free | its own: 500 an hour |
| Licence label | CC BY-NC-SA 4.0 on the service | MIT on the code only |
| Owns the data | No, by its own statement | No |

The difference is who holds the F1 TV account. With OpenF1 it is OpenF1;
with FastF1 it is us.

### Formula 1's terms

Formula 1's legal notices list "live timing data, historical race data"
among material protected by "copyrights, database rights, trademarks". The
material is "for your personal, non-commercial use only", and users agree
not to "distribute copy extract or commercially exploit" it, nor to
"reproduce, distribute, perform, display, modify, adapt, translate, prepare
derivative works from" it ([legal notices][f1-legal], read again on
2026-12-11). The F1 TV terms
forbid data mining, redistribution and sharing access codes, as quoted in
`research/tyre-degradation.md` ([F1 TV terms][f1tv-terms]).

The public site is non-commercial but public. A speed trace drawn from
telemetry is close to a copy of the data. A table of per-lap features or a
classifier's accuracy is further from it. Where the line falls is a legal
question this study cannot settle; it is listed under
[Not verified](#not-verified).

The same clause names "historical race data", which is also what Jolpica
serves and the site already shows. So Formula 1's terms alone do not
separate this idea from the current site. What separates it: telemetry is
a raw sensor feed rather than published results, it reaches OpenF1 only
through an F1 TV subscription token, and ADR-002 makes Jolpica the only
source.

## ADR-002: the conflict

ADR-002 defers OpenF1 "as an optional future live-data source" and says "A
future live-data feature will require a new ADR and separate cost/security
review". Its amendment of 2026-12-09 says "Jolpica remains the only source
of Formula 1 data", rejects mixing sources because of the site's licence and
because "one database would hold two identifier schemes for the same
drivers and constructors", and says "If the project moves, it moves as a
whole, in a new ADR that supersedes this one".

Telemetry is not in the ADR's list of data types, but the amendment speaks
of "Formula 1 data", as `research/tyre-degradation.md` already argued for
laps. OpenF1 fails both reasons the amendment gives. It keys drivers by car
number and has its own session and meeting keys. Its data carries Formula
1's terms next to Jolpica's CC BY-NC-SA 4.0. Unlike F1DB, OpenF1 cannot
replace Jolpica as a whole: it starts in 2023.

The precise conflict: **the issue adds Formula 1 live timing, through
OpenF1 or FastF1, as a second source of Formula 1 data. The amendment
rejects that, and moving "as a whole" is not possible with a source that
starts in 2023.** Doing it needs a new ADR that changes the "only source"
rule itself.

## Method

**Features per lap.** From `car_data` and `location`, after placing each
sample at a distance along the lap (FastF1 integrates speed over time for
this; its reference warns that "Integration error will stack up when used
for long slices of data", [telemetry reference][ff1-telemetry]):

- per corner: the distance where `brake` turns on, minimum speed, the
  distance where throttle returns to 100%, and gear at minimum speed;
- per lap: share of samples at full throttle, share braking, share
  coasting (no throttle, no brake), top speed, mean RPM, number of gear
  changes;
- from `laps`: sector times and the three speed traps.

A circuit has fewer than 20 corners, so this is a few dozen numbers a lap.
At about 20 m between samples, braking points and throttle points are
coarse. Features must be computed per circuit; a corner at Monza and one at
Monaco are not comparable.

**Classifier.** Any standard tabular classifier would do, for example a
random forest. With 20 drivers, a random guess is right 5% of the time. The
split matters more than the model. Laps of the same driver in the same
session are close to identical, so a random split of laps would test on
near-copies of training laps. The test laps should come from races the
model has not seen. This is common practice for grouped data, not a rule
from a source cited here.

**Published work.**

- **Road cars.** Enev and colleagues recorded the CAN bus of one 2009 sedan
  driven by 15 people. They "differentiate our 15 drivers with 100%
  accuracy" with all sensors, and reach "very high identification using
  only a single sensor (e.g., the brake pedal)" ([Enev et al.
  2016][enev2016]). Those signals are sampled far faster than 3.7 Hz and
  include pedal position, not on or off. The drivers also shared one car,
  which removes the confound that dominates Formula 1.
- **Formula 1.** Taylor and Secco cluster 2023 drivers from FastF1 data.
  Their features are season-level: relative lap time, consistency, tyre
  degradation slope, overtaking efficiency and differences to the teammate
  by sector. A random forest predicts the driver with 78.3% accuracy under
  5-fold cross-validation. The repository record says car performance still
  dominates raw lap-time metrics ([Taylor and Secco 2026][taylor2026]). The
  record says the study is mainly unsupervised clustering of 2023 telemetry
  and lap times read with FastF1, and that small per-season samples limit
  it. The full text is "Restricted to Repository staff only until 30 June
  2027", so the method was read from the record only.
- **Sim racing.** TRACK profiles drivers in a racing game from telemetry.
  It reports that "when the car changes, only speed and consistency carry
  over", and that repeatability "could not be shown" for braking or
  strategy measures ([Çangırılı and Kurt 2026][track2026]). This is a game, not
  Formula 1, but it is the same confound: braking style does not survive a
  change of car.
- No peer-reviewed work identifying a Formula 1 driver from one lap of
  telemetry was found.

**What "style" means.** A classifier's most important features answer "what
separates these 20 laps". In Formula 1 the largest answer is the car: power
unit, gear ratios, downforce level and DRS change top speed, RPM, gear use
and corner speeds by team. A model can reach high accuracy by naming the
team and then guessing between two teammates. Its feature ranking would
then describe cars, not drivers. Style is what is left once the car is held
fixed.

**Teammates as control.** Fit one classifier per team: two drivers, same
car, same session. A random guess is right 50% of the time. If accuracy is
close to 50%, the 20-driver model was identifying cars. If it is well above,
the features that separate teammates are the closest thing to a driver's
style this data can show. Even then, teammates can run different setups or
parts on the same weekend.

**Other confounds.**

- **Fuel.** A car is slower early in a race; braking points and corner
  speeds shift as fuel burns (see the fuel model in
  `research/tyre-degradation.md`).
- **Tyres.** Compound and tyre age change grip. OpenF1 has a `stints`
  endpoint; these laps would have to be matched to stints.
- **Traffic and dirty air.** A car behind another brakes earlier and
  carries less speed; DRS adds top speed only when within range.
- **Track and weather.** Track evolution, wind and rain change every lap.
- **Session type.** Qualifying laps are the cleanest (low fuel, new tyres,
  free air) but there are few per driver. Race laps are many but noisy.
- **Lap selection.** In-laps, out-laps, safety car and yellow flag laps must
  be removed, as in the tyre study.
- **Regulation changes.** Since 2026, DRS is gone. Cars use moveable front
  and rear wings in a Straight Mode at set points, open to every driver,
  and an Overtake Mode that gives extra electrical energy within a second
  of the car ahead ([FIA][fia-2026]). OpenF1's `drs` is empty for 2026 and
  no channel shows the wing mode or Overtake Mode. A model trained on 2023
  to 2025 would not carry over to 2026.

## Storage, pipeline and cost

**Measured.** One lap of one driver: 366 car data rows and 374 location
rows, 108 KB of JSON. One full race session of one driver (2026 Abu Dhabi,
car 12): 33,424 car data rows and 34,277 location rows, 10.1 MB of JSON.
Loaded into PostgreSQL 16 with `smallint` and `int` columns and one index
per table, it takes 6.4 MB (4.3 MB of tables, 2.1 MB of indexes), and a
`pg_dump -Fc` of it is 0.54 MB. The historical data dump of ADR-010
(Release `data-2026-12-09`, 1950 to 2026) is 0.34 MB.

**Derived per race and season**, by multiplying the measured race of one
driver:

| Scope | Rows | JSON | PostgreSQL | Dump |
| --- | --- | --- | --- | --- |
| One race, one driver | 67,701 (measured) | 10.1 MB (measured) | 6.4 MB (measured) | 0.54 MB (measured) |
| One race, 22 drivers | about 1.5 million | about 220 MB | about 140 MB | about 12 MB |
| One season, races only (24) | about 36 million | about 5.3 GB | about 3.4 GB | about 285 MB |

Practice and qualifying sessions would add more; they were not measured.
Today the whole dump is 0.34 MB. One race of telemetry would make it about
35 times larger, a season of races about 850 times, and each publication
restores it.

**Requests.** One OpenF1 request can cover one driver over one session.
This was measured: one request returned a full race of one driver. A race
is then about 44 requests (22 drivers, car data and location), under two
minutes at 30 a minute. A season of race sessions is about 1,100 requests,
about 40 minutes. OpenF1's limits are not ADR-006's: ADR-006 is about
Jolpica, so a second source would need its own pacing rules.

**What to store, if anything.**

1. **Raw telemetry in PostgreSQL.** Gigabytes a season, a much larger
   historical data dump, and the plainest case of storing and
   redistributing Formula 1 data. Not justified for a page.
2. **Per-lap features only.** A few dozen numbers per lap, about 1,100 laps
   a race: tens of thousands of numbers a race, small. Still derived from
   Formula 1 data.
3. **Precomputed results only.** One small file per race (teammate
   comparison, classifier accuracy) computed offline and rendered as a
   static page. Smallest; the terms question remains.
4. **Nothing.** A private notebook outside the platform.

**Publications.** ADR-011 runs the publication four times a day
(`17 1,7,13,19 * * *`), about a minute each, on the S3 and CloudFront
public site. Telemetry changes once per session. Fetching it in every
publication would add an external host to every run and repeat the same
downloads four times a day. Any version that reaches the site should
compute once per race weekend and store the result, not refetch.

## Presentation

What a page could show:

- **Speed trace overlay** of two teammates' fastest laps, with distance on
  the x axis and braking zones shaded, like FastF1's gallery example. This
  shows the data almost raw, so it carries the most risk under Formula 1's
  terms.
- **Teammate table per corner:** braking point, minimum speed and throttle
  point, with the difference in metres and km/h. Each value must carry the
  sampling error (about 20 m at speed).
- **Classifier results:** accuracy for 20 drivers next to accuracy per
  teammate pair, with the random-guess rate (5% and 50%) on the same chart.
  Showing only the 20-driver accuracy would mislead portfolio visitors.
- **Feature ranking** only from the teammate models, labelled as "what
  separated these two drivers in this car", not as a fixed trait.

**Risk of showing model output as fact.** "Driver X brakes 15 m later" from
3.7 Hz on-or-off brake data, on a lap with unknown fuel and traffic, is an
estimate with an error near its own size. The page should say how laps were
chosen, give ranges, and avoid single-word labels such as "aggressive".

## Options for triage

1. **Close (recommended).** The idea needs Formula 1 live timing data, which
   conflicts with the ADR-002 amendment and with Formula 1's terms, and
   Jolpica has no telemetry to fall back on. Record the facts above in the
   issue.
2. **Keep for later (the close alternative).** Same facts, issue stays
   open, reopened on a trigger below. Pro: nothing is lost if Formula 1 or
   OpenF1 changes terms. Con: an open issue that no work in this project can
   unblock.
3. **Private notebook, outside the platform.** Use OpenF1 without
   credentials for personal, non-commercial study, as both OpenF1 and
   Formula 1's notices allow, and publish nothing on the site. Pro: keeps
   the learning, no ADR, no account. Con: nothing for portfolio visitors;
   the code could live in a personal repository, but the data and results
   should not be committed there either. This can go with 1 or 2.
4. **Ready issue with OpenF1 on the public site.** Needs a new ADR that
   changes the "only source" rule, a car-number to `driverId` mapping, new
   pacing rules, and acceptance of Formula 1's terms risk. Not recommended.
5. **Ready issue with FastF1.** Everything in 4, plus an F1 TV account
   stored as a CI secret, against the F1 TV terms. Not recommended.

There is no industry standard for this choice that a primary source states.
For the method, testing on unseen races and comparing teammates are
ordinary practice for grouped data, not a published norm.

## When this would be wrong

- **Formula 1 grants permission, or publishes timing data under an open
  licence.** Then the terms obstacle goes, and only ADR-002 remains.
- **OpenF1 obtains a licence from Formula 1** that covers redistribution of
  derived data, and says so in its terms.
- **The project writes a new ADR** that allows a second source for data
  Jolpica does not have, with a stated identifier mapping.
- **The maintainer reads the terms differently**, for example that a
  classifier's accuracy is not the data, and accepts that risk. That is a
  legal judgement, not a technical one.
- **The goal is the method, not the page.** Then option 3 gives the
  learning without touching the platform.

## Not verified

The follow-up checks of 2026-12-11 closed most points first listed here.
Still open:

- Whether a public, non-commercial page showing numbers derived from
  Formula 1 live timing breaches Formula 1's terms or database rights. This
  needs legal advice, which was not taken. The terms' text is quoted in
  [Formula 1's terms](#formula-1s-terms).
- The units of OpenF1's `x`, `y`, `z`, which OpenF1 does not state. The
  measured ranges fit tenths of a metre.
- Which OpenF1 topics are missing after the `403` change of 2026-11-27,
  other than the car data, location, laps and sessions found present.
- The meaning of `brake` value `104`, which the docs do not list.
- The size of practice and qualifying sessions. Only race sessions were
  measured.
- Taylor and Secco's full method, data and controls. The text is
  restricted until 30 June 2027.

## Sources

- This project: the issue formula-insights-api#80, ADR-002 and its
  amendment, ADR-006, ADR-007, ADR-010, ADR-011, `GLOSSARY.md`,
  `research/tyre-degradation.md`, `research/race-prediction.md`; in
  formula-insights-api `app/models.py`, `.github/workflows/publication.yml`
- OpenF1
  - Site: [home page][of1-home], [docs][of1-docs]
  - Repository: [README][of1-repo], [`LICENSE`][of1-license],
    [`historical/main.py`][of1-hist-main], [`car_data.py`][of1-cardata],
    [commits of `historical/main.py`][of1-commits],
    [commit `f30eb5c`][of1-f30eb5c]
  - API requests sent on 2026-12-11: [session][of1-p-session],
    [lap][of1-p-lap], [car data][of1-p-car], [location][of1-p-loc];
    follow-up: [2025 races][of1-p-s2025], [2026 races][of1-p-s2026],
    [full race car data][of1-p-full], [full race location][of1-p-fullloc]
- FastF1: [`_api.py`][ff1-api-src], [telemetry reference][ff1-telemetry],
  [data reference][ff1-dataref], [v3.9 changelog][ff1-cl39]
- Formula 1: [legal notices][f1-legal], [F1 TV subscription terms][f1tv-terms]
- FIA: [2026 regulations][fia-2026]
- Papers: [Enev et al. 2016][enev2016], [Taylor and Secco 2026][taylor2026],
  [Çangırılı and Kurt 2026][track2026]

[of1-home]: https://openf1.org/
[of1-docs]: https://openf1.org/docs/
[of1-repo]: https://github.com/br-g/openf1
[of1-license]: https://github.com/br-g/openf1/blob/main/LICENSE
[of1-hist-main]: https://github.com/br-g/openf1/blob/main/src/openf1/services/ingestor_livetiming/historical/main.py
[of1-cardata]: https://github.com/br-g/openf1/blob/main/src/openf1/services/ingestor_livetiming/core/processing/collections/car_data.py
[of1-commits]: https://github.com/br-g/openf1/commits/main/src/openf1/services/ingestor_livetiming/historical/main.py
[of1-f30eb5c]: https://github.com/br-g/openf1/commit/f30eb5c
[of1-p-session]: https://api.openf1.org/v1/sessions?year=2024&country_name=Bahrain&session_name=Race
[of1-p-lap]: https://api.openf1.org/v1/laps?session_key=9472&driver_number=1&lap_number=10
[of1-p-car]: https://api.openf1.org/v1/car_data?session_key=9472&driver_number=1&date>=2024-03-02T15:18:15.404&date<2024-03-02T15:19:52.364
[of1-p-loc]: https://api.openf1.org/v1/location?session_key=9472&driver_number=1&date>=2024-03-02T15:18:15.404&date<2024-03-02T15:19:52.364
[ff1-api-src]: https://github.com/theOehrly/Fast-F1/blob/main/fastf1/_api.py
[ff1-telemetry]: https://docs.fastf1.dev/api_reference/telemetry.html
[ff1-dataref]: https://docs.fastf1.dev/data_reference/index.html
[ff1-cl39]: https://github.com/theOehrly/Fast-F1/blob/main/docs/changelog/v3.9.x.rst
[f1-legal]: https://formula1.com/en/information/legal-notices.7egvZU48hzrypubGBNcQKt
[f1tv-terms]: https://www.formula1.com/en/information/f1-tv-subscription-terms.384sQqjslhQ2Rhm1LdKgfD
[enev2016]: https://doi.org/10.1515/popets-2015-0029
[taylor2026]: https://hira.hope.ac.uk/id/eprint/4949/
[of1-p-s2025]: https://api.openf1.org/v1/sessions?year=2025&session_name=Race
[of1-p-s2026]: https://api.openf1.org/v1/sessions?year=2026&session_name=Race
[of1-p-full]: https://api.openf1.org/v1/car_data?session_key=11436&driver_number=12
[of1-p-fullloc]: https://api.openf1.org/v1/location?session_key=11436&driver_number=12
[fia-2026]: https://www.fia.com/news/f1s-new-era-everything-you-need-know-about-how-fia-making-formula-1-more-competitive-more
[track2026]: https://arxiv.org/abs/2610.10061
