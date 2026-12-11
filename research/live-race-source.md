# A live data source for race tracking

- Issue: none (question from the maintainer, 2026-12-09)
- Decision: option 1, OpenF1 replay only (maintainer, 2026-12-11); live data
  is not adopted. To be recorded in the second app's ADR.
- Date checked: 2026-12-11
- OpenF1 API requests sent for this study: 2, without credentials, for the
  2026 Abu Dhabi race (session `11436`): all `intervals` and all
  `race_control` rows (listed in [Sources](#sources)). Other requests: 3
  pages of openf1.org, 21 read-only calls to GitHub's API (OpenF1's and
  FastF1's source, Jolpica's docs, issues and discussions), 8 documentation,
  terms and news pages (FastF1, Sportradar, Formula 1, MDN), 1 AWS price list
  file and 3 web searches. No request was sent to `livetiming.formula1.com`,
  to OpenF1's token endpoint, MQTT or WebSocket, or to Sportradar's API. No
  account was created. Facts on OpenF1's history, limits, ingestion and
  licence, on FastF1 3.9 and on Formula 1's legal notices are taken from
  `research/driver-from-telemetry.md` (checked the same day) and
  `research/tyre-degradation.md` (2026-12-09), not probed again.
- Review checks on 2026-12-11: the OpenF1 home page, docs and auth guide
  and Sportradar's terms were read again to check the quotes, and the EC2
  and VPC price lists for `eu-north-1` were read for the cost table.

## Summary

Recommendation: **build the app replay-first, from OpenF1's free historical
data, and add live data later through OpenF1's paid tier, only for the months
with a planned live demo, and only after OpenF1 confirms in writing that a
demo shown to other people fits its "Personal use" label.** Do not use
Formula 1 live timing with our own F1 TV account, and do not buy a commercial
feed.

- **Most demos will be replays anyway.** A race lasts about two hours, and a
  season has 24 or 25 of them (25 race sessions in 2026 in OpenF1, per
  `research/driver-from-telemetry.md`). Someone looking at a portfolio will
  almost always do it outside a race. So the replay is the product; live is
  an extra.
- **OpenF1 is the only source that is live, cheap and does not need our own
  Formula 1 account.** Live data needs the Sponsor tier, EUR 9.90 a month.
  It is delivered by REST, MQTT or WebSocket, "typically" about 3 seconds
  after the event ([home page][of1-home]), with a token that "MUST" be
  exchanged in a backend ([auth guide][of1-auth]). Historical data from 2023
  is free and needs no account.
- **The terms are the weak point of every source.** OpenF1's Sponsor tier is
  labelled "Historical + Live data | Personal use" ([home page][of1-home]).
  OpenF1 reads Formula 1 live timing with an F1 TV token, and Formula 1's
  notices allow "personal, non-commercial use only"
  (`research/driver-from-telemetry.md`). Using our own F1 TV account
  directly runs against the F1 TV terms' ban on "text or data mining"
  (`research/tyre-degradation.md`). Sportradar's free trial forbids "any use
  involving publication or display of the Data" ([Sportradar
  terms][sr-terms]), and its production prices are not public.
- **Jolpica is not live.** Its maintainers "aim to have the data for a round
  weekend by the following Monday" ([discussion #163][j-d163]). A
  Jolpica-only replay can show the order and gaps at the end of each lap and
  the pit stops, but no tyres, no flags or safety car, no weather and no
  track map. It supports one of the three ML ideas (win probability), not the
  other two.
- **A replay from OpenF1 is about 56 requests and under two minutes** at the
  free limit of 30 a minute, about 225 MB of JSON with the car data and
  location of every driver, or about 12 requests and a few MB without them
  (see [Replay](#replay)).
- **A static site cannot push live data.** The app needs a small backend
  that holds the OpenF1 token and pushes updates to browsers. One small EC2
  instance for a three-hour demo costs about USD 0.07, so the AWS cost is
  small if it stays on demand. Left on all month, it would be about 81% of
  ADR-004's USD 20 ceiling.
- **It needs its own ADR.** ADR-002 says "A future live-data feature will
  require a new ADR and separate cost/security review", and its amendment
  makes Jolpica the only source of Formula 1 data. The new app's ADR has to
  say whether that rule covers a second workload.

This is a close call between OpenF1 replay (option 1 or 2 below) and a
Jolpica-only replay (option 3). OpenF1 gives the screens and two of the three
ML ideas; Jolpica keeps one source, one licence and no new terms question.
It turns on how much weight the maintainer gives to tyres, flags and the
track map against a second source.

## The question

The maintainer plans a second application, separate from the current
platform. It follows a Formula 1 race "like SofaScore for F1": live order,
gaps, pit stops, tyres, flags and safety car, weather and a track map. It
adds live ML: win probability per lap, the pit window and undercut threat
from tyre degradation, and the effect of weather. It is a portfolio piece.
The maintainer starts its services on demand to show it, not all the time,
which fits ADR-004's time-boxed AWS lab. A demo outside a race weekend would
replay a past race. It would likely live in a fifth repository with its own
ADR (`research/repository-layout.md`, option a).

The question: which data source, live and for replay, and under which terms,
cost and architecture constraints. No design and no code come from this
study.

## What the platform has today

- **Data.** Formula Insights imports races, results and standings from
  Jolpica (ADR-002). It stores no laps, pit stops, stints, track status or
  weather (`research/tyre-degradation.md`,
  `research/driver-from-telemetry.md`). Drivers are keyed by Jolpica's
  `driverId`; every live source keys them by car number.
- **Public site.** Static HTML rendered from the API in GitHub Actions and
  hosted on S3 and CloudFront, four publications a day (ADR-010, ADR-011).
  Visitors never reach a cluster, an API or a database, and the site has no
  JavaScript (ADR-010). Data is up to about six hours old.
- **AWS.** Cost ceiling USD 20 a month (ADR-004). The `dev` lab is
  time-boxed: "Every session is destroyed the same day" (ADR-010, quoting
  the lab design). The public site's resources are the only always-on
  exception (`architecture/aws-time-boxed-validation-environment.md`).
- **Ideas already studied.** Race prediction (#78), tyre degradation (#79)
  and driver from telemetry (#80) were all kept for later or not decided.
  #79 and #80 found that compounds, tyre age and telemetry exist only in
  Formula 1 live timing, through FastF1 or OpenF1.

Nothing in the platform today can serve live data. Everything below is new.

## Sources

### OpenF1

**How live data is delivered.** Three ways, all with the same token
([auth guide][of1-auth]):

- REST at `https://api.openf1.org/v1/...`, with the token as a `Bearer`
  header. The client polls.
- MQTT at `mqtt.openf1.org`, port `8883` (TLS).
- WebSocket at `wss://mqtt.openf1.org:8084/mqtt`.

MQTT and WebSocket topics match the REST paths (`v1/laps`, `v1/location`),
and push data "as soon as it's available". Both use "the OAuth2 access token
as the password".

**Authentication.** A `POST` of the OpenF1 username and password to
`https://api.openf1.org/token` returns a token. "Tokens expire after 1 hour."
The guide says: "Never embed your direct username and password into
client-side applications", and the token exchange "MUST be implemented in
your backend application code" ([auth guide][of1-auth]). So a browser cannot
talk to OpenF1 live on its own.

**Latency.** "Real-time data typically updates about 3 seconds after live
events, faster than most TV broadcasts." Data "is considered live from 30
minutes before a session starts until 30 minutes after it ends" ([home
page][of1-home]). Per endpoint, the docs give: car data and location at
about 3.7 Hz; `intervals` "Available during races only, with updates
approximately every 4 seconds"; weather "updated every minute"; and pit
`stop_duration` may be missing during live sessions ([docs][of1-docs]).

**Tiers and limits** ([home page][of1-home]):

| Tier | Price | Data | Limits |
| --- | --- | --- | --- |
| Community, "Historical data \| Personal use" | free | all 18 endpoints, sessions since 2023, no authentication | 3 requests a second, 30 a minute |
| Sponsor, "Historical + Live data \| Personal use" | EUR 9.90 a month | adds "Live data during sessions with REST, MQTT, and WebSocket" | 6 a second, 60 a minute, "up to 10 concurrent MQTT/WebSocket connections" |

**Endpoints.** The docs list 18 ([docs][of1-docs]). Those that matter for
race tracking:

| Screen or model | Endpoint |
| --- | --- |
| Live order | `position` |
| Gaps | `intervals` (`gap_to_leader`, `interval`) |
| Lap times, sectors, speed traps | `laps` |
| Pit stops | `pit` |
| Tyres (compound, age) | `stints` |
| Flags, safety car, penalties | `race_control` |
| Weather | `weather` |
| Track map | `location` (x, y, z) |
| Telemetry | `car_data` |
| Context | `sessions`, `meetings`, `drivers`, `starting_grid`, `session_result`, `overtakes`, drivers' and teams' championship (both "beta") |
| Radio | `team_radio`: "Coverage has decreased significantly starting in 2026, with most events providing no radio data at all" |

**Probes.** Two requests for the 2026 Abu Dhabi race, each for the whole
session in one response:

| Request | Rows | Bytes (JSON) | Time | Notes |
| --- | --- | --- | --- | --- |
| [`intervals`][of1-p-int] | 26,151 | 3,711,353 | 1.4 s | 22 drivers, 12:07 to 14:32 UTC; on average one row every 7.3 s per driver; 3,020 gaps are text such as `+1 LAP` |
| [`race_control`][of1-p-rc] | 163 | 43,369 | 0.1 s | 78 flags (46 blue), 4 safety car messages (two virtual safety car periods, laps 2 and 38), session start at 13:03 and finish at 14:31 |

So one request per endpoint per session is enough for these two. The gap
field mixes numbers and text, which a model must handle.

**Where the data comes from.** OpenF1's ingestor reads Formula 1 live timing.
Its historical ingestor sends an F1 TV subscription token since commit
`f30eb5c` (2026-10-29) (`research/driver-from-telemetry.md`). Its real-time
ingestor records the live stream with "a modified version of the FastF1 live
timing module" ([`recording.py`][of1-rec]). Its README says: "To also ingest
live telemetry, provide an F1TV subscription token", and "tokens typically
expire after 4 days" ([real-time README][of1-rt-readme]). That suggests the
live stream without a token still carries the timing topics but not
telemetry. This was not tested.

**Coverage and 2026.** Data from 2023; 24 race sessions in 2025 and 25 in
2026, the last on 2026-12-06 (`research/driver-from-telemetry.md`). 2026 cars
have no DRS: they use active aerodynamics and an Overtake Mode, and `drs` is
empty in 2026 OpenF1 data (same study). No channel shows the wing mode or
Overtake Mode.

### Formula 1 live timing directly

**How it works.** FastF1's live client connects to
`wss://livetiming.formula1.com/signalrcore` with SignalR Core and subscribes
to 20 topics, among them `TimingData`, `TimingAppData`, `RaceControlMessages`,
`TrackStatus`, `WeatherData`, `Position.z`, `CarData.z` and `LapCount`
([`client.py`][ff1-client]). It signs in with an F1 TV account token. A
`no_auth` option "may only work for some sessions or may only return empty or
partial data" ([`client.py`][ff1-client]). The client saves raw messages to
a file. Its docs say "It is not possible to do real-time processing of the
data" with it, and the connection "seems to get disconnected after 2 hours of
recording" ([FastF1 live timing docs][ff1-live]). A live app would need its
own parser for the stream; OpenF1 is that parser, as a service.

**Authentication.** Since October 2026, Formula 1 requires authentication.
FastF1 3.9 signs in with "an F1TV Access account (or higher plan)", and
tokens "usually expire after four days" ([v3.9 changelog][ff1-cl39]). A
request without credentials to `livetiming.formula1.com` returned `401` on
2026-12-09 and 2026-12-11 (`research/tyre-degradation.md`,
`research/driver-from-telemetry.md`). An unattended backend would need the
account's email and password as secrets, renewed every four days.

**Terms.** The F1 TV subscription terms allow only "personal,
non-commercial purposes", forbid "any text or data mining or web scraping in
relation to the Site or the Service" (9.2(k)), forbid copying, storing or
distributing it (9.2(c)), and require subscribers to "never share passwords
or other access codes" (9.2(b)); clause 9.2(f) limits use of the "timing
data, commentary feed or other application programming interface (API)"
(quoted in `research/tyre-degradation.md`, [F1 TV terms][f1tv-terms]). A
backend that reads the timing feed with our account and shows it to others
reads as outside these terms. The price of F1 TV Access was not checked.

### Jolpica

**Not live.** Jolpica is an Ergast-compatible API of results, updated after
the event. Its maintainer wrote in 2024: "we are aiming to do a single update
per race weekend on the Monday after the event", and "Ideally we'd like to
update the data a few hours after each session, but no promises" ([discussion
#95][j-d95]). In March 2025: "We aim to have the data for a round weekend by
the following Monday. Hopefully sooner than this." ([discussion
#163][j-d163]). A 2025 bug report shows round 2 results available on the
Sunday evening of the race ([issue #179][j-i179]). The Sprint 3 plan records
"Sunday results are on Jolpica by Monday morning"
(`sprints/sprint-3-plan.md`). The Abu Dhabi 2026 laps were there three days
after the race (`research/tyre-degradation.md`). Nobody has measured the
delay for laps and pit stops in particular.

**What it has.** Laps by driver and lap from 1996 (`position`, `time`), pit
stops from 2011 (`lap`, `stop`, `time`, duration), results, grid and status
(`research/tyre-degradation.md`, [laps][j-doc-laps], [pit
stops][j-doc-pitstops]). No compound, tyre age, track status, race control,
weather or position on track.

**Terms.** CC BY-NC-SA 4.0; since 2026-12-05 it also forbids reselling the
data or charging for access to it without a commercial licence (ADR-002
amendment). The project already complies.

### Licensed commercial feeds

**Sportradar Formula 1 API (v2).** A REST API that clients poll. For a live
race: "Poll that session's Stage Summary at the live TTL", about one second
while running. Data "advances once a lap is completed": "Expect a new lap of
data roughly once per lap, not many times per second". Live fields include
`position`, `gap_to_leader`, `interval_to_position_ahead`, a driver status
such as "Pit stop", and "the control states (Safety car, Yellow flag, Red
flag)". The guide does not mention tyres, and does not show weather as live
([live races guide][sr-live]). The two gap fields were added to the Stage
Summary for practice, qualifying, sprint and race ([changelog][sr-cl]).

- **Trial:** "Trials last 30 days", "1,000 requests (quota) per rolling 30
  days", "1 QPS" ([account guide][sr-account]). A live race polled once a
  second would use the whole quota in about 17 minutes.
- **Trial terms:** "for internal testing and evaluation purposes only" (1.14);
  the customer may not use the products "in connection with any commercial
  use" nor in "any use involving publication or display of the Data or
  Content in any form or media" (3.1). Terms last updated November 13, 2026
  ([terms][sr-terms]). A demo shown to others is a display.
- **Production:** "production is reserved for Sportradar customers"; trial
  extensions go through sales ([account guide][sr-account]). No price is
  published on the pages read.
- Sportradar also sells a separate live data product with "a gRPC event
  stream" for F1 ([Sportradar live data][sr-grpc]); seen only in a search
  result, the page was not read.
- Whether Sportradar's F1 data is licensed from Formula 1 was not found.

**Formula 1 itself.** No public data licence or developer programme was
found. Formula 1 named ALT Sports Data "Official Betting Data Supplier" in
February 2025, for "the wagering industry" ([Formula 1 news][f1-alt]); the
article does not mention timing feeds for apps. F1 TV Access is the only
offer found that gives a person live timing, under the terms above.

### Comparison

| | OpenF1 Sponsor (live) | OpenF1 free (replay) | F1 live timing, our F1 TV account | Jolpica | Sportradar |
| --- | --- | --- | --- | --- | --- |
| Live? | Yes | No | Yes | No | Yes, production only |
| Delay | "about 3 seconds" | after the session | stream, not measured | "by the following Monday", often sooner | once per lap |
| Cost | EUR 9.90 a month | free | F1 TV Access (price not checked) | free | trial free; production not published |
| Auth we hold | none yet (needs Sponsor) | none needed | none (needs F1 TV) | none needed | none (trial needs sign-up) |
| Terms for showing to others | "Personal use" tier; "non-commercial fan engagement" | same, CC BY-NC-SA label | F1 TV: no data mining, personal use | CC BY-NC-SA 4.0, no resale | trial: no publication or display |
| Tyres, flags, weather, map | yes | yes | yes | no | flags yes; tyres no; weather not live |
| Coverage | 2023 on | 2023 on | 2018 on (FastF1) | 1950 on; laps 1996, pit stops 2011 | not checked |
| 2026 data | yes, no DRS channel, little radio | same | yes | yes | not checked |

## Replay

A replay plays a past race back at real speed (or faster) as if it were
live. The backend loads the race once, then sends each row at its timestamp.

**From OpenF1 (free, no account).** One request per endpoint per session for
most endpoints. Measured: `intervals` and `race_control` in one request each
(above), and `car_data` or `location` for one driver in one request
(`research/driver-from-telemetry.md`). Counts for one race:

| Data | Requests | Size | Basis |
| --- | --- | --- | --- |
| `car_data` and `location`, 22 drivers | 44 | about 220 MB JSON | measured for one driver, multiplied (sibling study) |
| `intervals` | 1 | 3.7 MB | measured |
| `race_control` | 1 | 43 KB | measured |
| `sessions`, `drivers`, `laps`, `position`, `pit`, `stints`, `weather`, `starting_grid`, `session_result`, `overtakes` | 10 | not measured; `laps` about 1,100 rows | assumed one request each |
| Total | about 56 | about 225 MB | |

At the free limit of 30 a minute, 56 requests take just under two minutes.
Without `car_data` (telemetry is not needed for a SofaScore-like view) the
count drops to about 34. Without `location` too, there is no track map, and
the count is about 12, in well under a minute. These are estimates for
everything except the measured rows.

**From Jolpica only.** About 12 requests for laps (pages of 100, about 1,100
rows), 1 for pit stops and 1 for results: about 14 requests a race
(`research/tyre-degradation.md`), well under ADR-006's 450 an hour. Possible
screens:

- order at the end of each lap, and changes of position;
- gap to the leader and to the car ahead at the line, from cumulative lap
  times (derived, once per lap);
- lap time chart and pit stops (lap and duration), stints between stops;
- final result, with status (retired, lapped).

Not possible: anything inside a lap, track map, tyres, flags and safety car
(only guessed from slow laps), weather, race control messages. For the ML
ideas: win probability per lap is possible (position and gap per lap), as
`research/race-prediction.md` frames it from grid and history. The undercut
and pit window model needs compound and tyre age, which Jolpica does not have
(`research/tyre-degradation.md`). The weather effect needs weather.

**Where the replay data lives.** Keeping race files in a public repository,
or in a container image, would redistribute the data. Fetching the race when
the demo starts, into memory or a throwaway volume, avoids that and takes
under two minutes. This is the same reason `research/tyre-degradation.md`
rejected committing FastF1's cache.

## Terms

The data is Formula 1's in every case but Sportradar's, whose origin was not
found.

- **Formula 1's legal notices** list "live timing data, historical race
  data" as protected by "database rights" and allow "personal,
  non-commercial use only" (`research/driver-from-telemetry.md`, [legal
  notices][f1-legal]). The same clause covers the Jolpica results the public
  site shows today, so it does not separate the sources by itself.
- **OpenF1** says it is "not associated, affiliated, endorsed, or sponsored"
  by Formula 1, aggregates "public sources", is "not intended to replace
  official Formula 1 data feeds, broadcast systems, or licensed commercial
  products", and is for "educational purposes, personal learning projects,
  research, and non-commercial fan engagement"; other uses should "contact
  us to discuss appropriate licensing". Both tiers say "Personal use". No
  terms page exists ([home page][of1-home],
  `research/driver-from-telemetry.md`).
- **A portfolio demo.** It is non-commercial. It is shown to other people,
  for example in an interview or at a temporary address. Whether that is
  "personal use" is not stated anywhere. Showing a replay on a screen share
  is closer to personal use than a public address left open. Asking OpenF1
  is cheap and gives a written answer.
- **F1 TV and Sportradar trial** both forbid what the app would do (data
  mining; publication or display), as quoted above.

None of this is legal advice; it is listed under [Not
verified](#not-verified).

## ADRs affected

- **ADR-002.** "OpenF1 is deferred as an optional future live-data source",
  and "A future live-data feature will require a new ADR and separate
  cost/security review." The 2026-12-09 amendment says "Jolpica remains the
  only source of Formula 1 data" and rejects mixing sources because of the
  site's licence and because "one database would hold two identifier schemes
  for the same drivers and constructors". A separate app with its own data
  store avoids the second reason. The new ADR must say whether ADR-002
  governs only Formula Insights or the whole project. If the app ever joins
  its data to Formula Insights (for example to show a driver's career), it
  needs a car-number to `driverId` mapping per season.
- **ADR-004 and the lab design.** USD 20 ceiling; `dev` sessions destroyed
  the same day. An on-demand backend fits. An always-on one is a new
  always-on resource, which needs "a new cost estimate" first
  (`architecture/aws-time-boxed-validation-environment.md`).
- **ADR-006.** Pacing rules are for Jolpica. OpenF1 has its own limits (30 a
  minute free, 60 Sponsor) and would need its own pacing rule.
- **ADR-010 and ADR-011.** The public site stays static and is not affected.
  If it links to the app, the link is dead whenever the app is off; the page
  should say so.
- **New ADR** in the fifth repository (`research/repository-layout.md`,
  option a): source, terms, cost and the security review ADR-002 asks for
  (where the OpenF1 password and token live).

## Architecture and cost

Constraints only, no design:

- **The public site cannot push.** It is static, rebuilt four times a day,
  with no JavaScript (ADR-010, ADR-011).
- **The browser cannot hold the OpenF1 token.** The token exchange "MUST" be
  in a backend ([auth guide][of1-auth]).
- **So a small backend** subscribes to OpenF1 (MQTT or WebSocket) or plays a
  replay, keeps the race state, runs the models, and pushes updates to
  browsers. Server-sent events let "a server to send new data to a web page
  at any time" ([MDN][mdn-sse]); WebSocket also works. Updates come every few
  seconds (OpenF1) or once per lap (Jolpica, Sportradar), so one small
  instance is enough for a handful of viewers. OpenF1 allows 10 concurrent
  MQTT or WebSocket connections on Sponsor; one backend uses one.
- **Timing.** A live demo must start at least 30 minutes before the session
  for OpenF1's live window ([home page][of1-home]). A race session in
  OpenF1 runs about 2.5 hours from the first interval row to the last
  (probe).

**Cost.** Prices for EU (Stockholm), `eu-north-1`, the region chosen for
Sprint 8. In US East (N. Virginia) `t4g.small` is USD 0.0168 an hour.

| Item | Price | One three-hour demo | Left on 730 h |
| --- | --- | --- | --- |
| EC2 `t4g.small` (2 vCPU, 2 GiB) | USD 0.0172 an hour ([EC2 price list][ec2-pl-eu]) | USD 0.05 | USD 12.56 |
| Public IPv4 address | USD 0.005 an hour ([VPC price list][vpc-pl]) | USD 0.015 | USD 3.65 |
| Total | | about USD 0.07 | about USD 16.21, 81% of USD 20 |
| OpenF1 Sponsor, months with a live demo | EUR 9.90 a month | | not an AWS cost; outside ADR-004 |

Storage, data transfer and a domain are left out; they are small for a demo
but not estimated. The same app could also run on the laptop or in the k3d
cluster for a screen share at no AWS cost.

## Options for the ADR

1. **OpenF1 replay only, no live.** Free, no account, all screens and all
   three ML ideas on past races since 2023. Pros: no subscription, no
   secret, nothing waits for a race weekend. Cons: never live; a second
   source of Formula 1 data; the "Personal use" question still applies to
   showing it.
2. **Option 1, plus live through OpenF1 Sponsor when a live demo is planned
   (recommended).** Same code path: the backend reads OpenF1 rows either from
   a replay or from MQTT. Pros: about 3 s delay, EUR 9.90 only in months
   with a live demo, no Formula 1 account of ours. Cons: an OpenF1 password
   to store as a secret; depends on a volunteer service that depends on an
   F1 TV token; the tier says "Personal use", so ask OpenF1 first.
3. **Jolpica-only replay (the close alternative).** Pros: one source, one
   licence, no new terms question, matches ADR-002 as it stands. Cons: not
   live; only order, gaps at the line and pit stops; no tyres, flags,
   weather or map; only one of the three ML ideas. Not much like SofaScore.
4. **Formula 1 live timing with our own F1 TV account.** Pros: the original
   source, no middleman. Cons: against the F1 TV terms on data mining; F1 TV
   credentials on a server, renewed every four days; our own SignalR parser.
   Not recommended.
5. **Sportradar (or another licensed feed).** Pros: the only option with
   display rights, if bought. Cons: the trial forbids display; production
   price not published and sold to customers; lap-level updates, no tyres
   in the live guide. Not recommended for a portfolio.

**Industry norm.** For commercial live-score apps, licensed feeds are the
norm: Sportradar's paid licence grants rights "for the sole purposes of
displaying Data and Content" ([terms][sr-terms]), and OpenF1 says it is not
meant to replace "licensed commercial products". No primary source found
states how strong that norm is. For non-commercial F1 projects, OpenF1 and
FastF1 are the common sources: Jolpica's README lists such projects, and
FastF1's docs list Armchair Strategist (`research/tyre-degradation.md`). That
is common practice, not a stated standard. The recommendation follows the
hobby norm, not the commercial one, because of cost and because the app is
not sold.

## When this would be wrong

- **OpenF1 says a demo shown to others is not personal use.** Then option 2
  is out, and option 1 is in doubt too; option 3 is left.
- **OpenF1 stops serving, loses its F1 TV access, or changes price.** It is
  a volunteer project fed by one token. Then only Jolpica (not live) or a
  paid feed remain.
- **Formula 1 opens a developer programme or a free licence** for timing
  data. Then that source wins.
- **The app becomes public and always on**, not a demo. Then cost (about 80%
  of the ceiling on EC2) and terms both change, and a licensed feed is the
  honest answer.
- **The maintainer values one source over the screens.** Then option 3.
- **Live delay matters more than measured.** OpenF1's 3 s is its own
  statement, not measured here.

## Not verified

- Whether a non-commercial demo shown to others fits OpenF1's "Personal use"
  label or Formula 1's terms. Needs OpenF1's answer and, for Formula 1, legal
  advice.
- OpenF1's live delay, MQTT topics in practice and token flow: no account,
  no live session today.
- Whether Formula 1's live stream still serves timing topics without a
  token. OpenF1's README suggests so for non-telemetry topics; FastF1 says
  it "may only return empty or partial data".
- Request counts and sizes for `laps`, `position`, `pit`, `stints`,
  `weather`, `starting_grid`, `session_result` and `overtakes`: assumed one
  request each.
- How soon Jolpica has laps and pit stops after a race; only "by the
  following Monday" is stated.
- Sportradar's prices, its coverage by season, whether its live feed has
  tyres or weather, and whether its F1 data is licensed from Formula 1.
- The price of F1 TV Access.
- Storage and data transfer costs of the backend.

## Sources

- This project: ADR-002 and its amendment, ADR-004, ADR-006, ADR-010,
  ADR-011, `GLOSSARY.md`,
  `architecture/aws-time-boxed-validation-environment.md`,
  `sprints/sprint-3-plan.md`, `research/driver-from-telemetry.md`,
  `research/tyre-degradation.md`, `research/race-prediction.md`,
  `research/repository-layout.md`, `research/site-hosting.md`; the README of
  formula-insights-api
- OpenF1
  - Site: [home page][of1-home], [docs][of1-docs], [auth guide][of1-auth]
  - Repository: [real-time README][of1-rt-readme],
    [`recording.py`][of1-rec]
  - API requests sent on 2026-12-11: [intervals][of1-p-int],
    [race control][of1-p-rc]
- FastF1: [`client.py`][ff1-client], [live timing docs][ff1-live],
  [v3.9 changelog][ff1-cl39]
- Jolpica: [laps][j-doc-laps], [pit stops][j-doc-pitstops], [discussion
  #95][j-d95], [discussion #163][j-d163], [issue #179][j-i179]
- Formula 1: [legal notices][f1-legal], [F1 TV subscription
  terms][f1tv-terms], [ALT Sports Data announcement][f1-alt]
- Sportradar: [live races guide][sr-live], [changelog][sr-cl], [account
  guide][sr-account], [terms][sr-terms], [live data for F1][sr-grpc]
- AWS: [EC2 price list][ec2-pl], [VPC price list][vpc-pl]
- MDN: [server-sent events][mdn-sse]

[of1-home]: https://openf1.org/
[of1-docs]: https://openf1.org/docs/
[of1-auth]: https://openf1.org/auth.html
[of1-rt-readme]: https://github.com/br-g/openf1/blob/main/src/openf1/services/ingestor_livetiming/real_time/README.md
[of1-rec]: https://github.com/br-g/openf1/blob/main/src/openf1/services/ingestor_livetiming/real_time/recording.py
[of1-p-int]: https://api.openf1.org/v1/intervals?session_key=11436
[of1-p-rc]: https://api.openf1.org/v1/race_control?session_key=11436
[ff1-client]: https://github.com/theOehrly/Fast-F1/blob/main/fastf1/livetiming/client.py
[ff1-live]: https://docs.fastf1.dev/livetiming.html
[ff1-cl39]: https://github.com/theOehrly/Fast-F1/blob/main/docs/changelog/v3.9.x.rst
[j-doc-laps]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/laps.md
[j-doc-pitstops]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/pitstops.md
[j-d95]: https://github.com/jolpica/jolpica-f1/discussions/95
[j-d163]: https://github.com/jolpica/jolpica-f1/discussions/163
[j-i179]: https://github.com/jolpica/jolpica-f1/issues/179
[f1-legal]: https://formula1.com/en/information/legal-notices.7egvZU48hzrypubGBNcQKt
[f1tv-terms]: https://www.formula1.com/en/information/f1-tv-subscription-terms.384sQqjslhQ2Rhm1LdKgfD
[f1-alt]: https://www.formula1.com/en/latest/article/formula-1-appoints-alt-sports-data-as-official-betting-data-supplier-to.3bmi21rSCWWSSTPkmq3Yij.html
[sr-live]: https://developer.sportradar.com/racing/docs/f1-ig-tracking-live-races
[sr-cl]: https://developer.sportradar.com/sportradar-updates/changelog/formula-1-api-live-race-data-points
[sr-account]: https://developer.sportradar.com/getting-started/docs/your-account
[sr-terms]: https://developer.sportradar.com/terms-and-conditions
[sr-grpc]: https://docs.sportradar.com/live-data/introduction/information-per-sport/f1
[ec2-pl]: https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/US%20East%20(N.%20Virginia)/Linux/index.json
[vpc-pl]: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/eu-north-1/index.csv
[mdn-sse]: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events
[ec2-pl-eu]: https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/EU%20(Stockholm)/Linux/index.json
