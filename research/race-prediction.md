# Predicting race results from pre-race data

- Issue: formula-insights-api#78
- Decision: kept for later (maintainer, 2026-12-09); formula-insights-api#78 stays open.
- Date checked: 2026-12-09
- Jolpica requests sent for this study: 8, each with `limit=1`, to read
  totals (listed in [Sources](#sources)). No backfill, no historical data
  dump, no dataset download.

## Summary

Recommendation: **keep the issue for later, and if it is picked up, narrow it
to a ready issue for an offline backtest against the grid baseline**, with no
change to the public site. Train only on our own Jolpica data, not on the
Kaggle dataset. If a model is ever shown to visitors, compute it in the
publication as a batch, and store each prediction before the race starts,
outside the publication's ephemeral database.

- The grid baseline is strong. Over the whole history in Jolpica, the driver
  starting from grid position 1 won 512 of the 1,175 winning result rows, about
  44% ([totals](#baselines-and-expected-accuracy)). In 2024, 20 of 24 winners
  started in the top three, and the top three on the grid took 48 of the 72
  podium places. Published work rarely reports a margin over this baseline;
  the peer-reviewed work that does probabilistic forecasting compares with
  bookmakers' odds instead.
- The database cannot train any model today. It stores no grid position, no
  qualifying, no sprint results, and only the final standings of each season.
  The grid is already in every results response the importer reads, so storing
  it costs no extra request, but it needs a migration, a backfill of every
  season and a new historical data dump.
- In Jolpica's documented endpoints, `grid` comes only with the race
  results, so it is not available before the start. The only documented
  pre-race order is qualifying, which is missing before 1994, patchy
  until 2002, and ignores grid penalties. A model trained on `grid` but fed
  qualifying order at prediction time would be judged on data it never sees.
- The Kaggle dataset is a copy of Ergast data up to 2024. It was last updated
  on 2025-01-29, so 2025 and 2026 would still come from Jolpica. That is the
  mix of sources the ADR-002 amendment rejects. Kaggle labels it CC0, a label
  that its own stated source does not support.
- An honest track record needs a prediction frozen before each race. The
  publication rebuilds its database from the dump on every run, so today any
  "prediction" for a past race would be recomputed after the fact.

This is a close call between "keep for later" and "ready issue for the
backtest only". It turns on what the maintainer wants from the work. As a
feature for visitors, the expected gain over the grid is small and uncertain.
As a portfolio piece on leakage-safe evaluation, the backtest has value even
if the model only ties with the grid.

## The question

The issue proposes a model that predicts each driver's finishing position, or
podium yes or no, from data known before the race: grid position, qualifying
time, championship standings, the team's recent form and the circuit. It
proposes a Random Forest, then XGBoost, a split of training and test data by
season, and the baseline "the pole sitter wins". It asks three questions for
triage: which data to train on, where predictions live, and how to show
accuracy to visitors. No code changes come from this study.

## What the database stores today

Read from `app/models.py`, `app/importer.py` and `app/jolpica.py` in
formula-insights-api.

| Feature in the issue | Stored today | What it would take |
| --- | --- | --- |
| Grid position | No. `RaceResult` has position, position text, points and status, no grid. | The `grid` field is in every row of the results response the importer already reads (for example `"grid": "1"` in `tests/fixtures/jolpica/2024/results`). Storing it costs no extra request. It needs a migration (ADR-007), a backfill of 1950 to today (about an hour under the ADR-006 amendment) and a renewed historical data dump (ADR-010). |
| Qualifying position and time | No. The client reads only races, results and the two standings tables. | A new import from the [qualifying endpoint][j-doc-qualifying]: one paginated season request per 100 rows. A season of 24 races and 20 drivers has 480 rows, so about 5 requests a season. From 1994 to 2026 that is about 150 requests, under ten minutes at 18 a minute. In the daily import and in each of the four publications a day, about 5 more requests each. |
| Championship standings before the race | No. `DriverStanding` and `ConstructorStanding` are unique per season and driver or constructor, so only the latest round is kept. | Either compute them from stored race results, which costs no request but misses sprint points, or read the standings after every round from the [standings endpoint][j-doc-standings] (`/{season}/{round}/driverstandings/`). That is one request per round and per table, about 2,350 requests for 1,172 races. At 450 an hour, more than five hours. |
| Sprint results | No. Race points are Grand Prix points only. | The [sprint endpoint][j-doc-sprint], from 2021, one or two requests a season. Needed for correct standings before a race from 2021 on. |
| Team recent form | Derivable from stored results and constructor of each result. | No request. Must use only races before the one predicted. |
| Circuit | Yes: `circuit_id` on `Race`. | No request. |
| Finishing status | Yes, as published. | Jolpica changed its status values from 2025: every retirement and accident is "Retired" ([Ergast differences][j-doc-diff]). A feature built on the reason for a retirement would change meaning in 2025. |

The grid is complete enough for training: 267 of the 26,379 result rows in
Jolpica have grid 0 (a pit-lane start or no known grid), about 1%
([grid 0][j-grid0], [all results][j-results-all]).

Qualifying is not. Measured on 2026-12-09:

| Season | Qualifying rows in Jolpica |
| --- | --- |
| 1993 | 0 ([1993][j-q1993]) |
| 1994 | 392, with Q1 times only ([1994][j-q1994]) |
| 2002 | 42, from a few races only ([2002][j-q2002]) |
| 2003 | 320 ([2003][j-q2003]) |

So qualifying times exist from 1994, with gaps at least in 2002. Seasons
between 1995 and 2001 were not checked one by one. Qualifying also does not
match the grid: the [qualifying documentation][j-doc-qualifying] gives the
case of Gasly, 13th in qualifying in Azerbaijan 2024, who started 18th after a
disqualification.

## Data source: our database or the Kaggle dataset

**Where the Kaggle dataset comes from.** The dataset "Formula 1 World
Championship (1950 - 2024)" by user rohanrao says in its description: "The
data is compiled from `http://ergast.com/mrd/`" ([Kaggle metadata][kaggle-meta]).
It has 24 versions and was last updated on 2025-01-29. It covers 1950 to 2024
and includes qualifying, lap times and pit stops. The address it credits now
serves unrelated content, a betting site, not Ergast ([ergast.com/mrd][ergast]).
Jolpica describes itself as the replacement for "the soon to be deprecated
Ergast API" ([Jolpica README][j-readme]).

**Freshness.** Nothing after 2024. Training on Kaggle would still need 2025
and 2026 from Jolpica, and every prediction of a current race needs Jolpica's
data for the season.

**Licence.** Kaggle lists the dataset as "CC0: Public Domain"
([Kaggle metadata][kaggle-meta]). The data came from Ergast, and Jolpica, which
holds the same history, licenses it under CC BY-NC-SA 4.0 and forbids
reselling it ([Jolpica `TERMS.md`][j-terms]). A person who copies data cannot
place it in the public domain on behalf of its source. Ergast's own terms
page no longer exists, so its exact licence could not be read at the source
(see [Not verified](#not-verified)). The safe reading is that the CC0 label
does not lift the source's terms.

**Fit with ADR-002.** The ADR-002 amendment of 2026-12-09 keeps Jolpica as
the only source and rejects mixing sources: "If the project moves, it moves
as a whole". Kaggle for 1950 to 2024 plus Jolpica for 2025 on is the mix it
rejects. It also brings no licence gain, because the current season would
still be CC BY-NC-SA. Training a model offline on Kaggle, while never storing
Kaggle data in the database or the site, would avoid the rule in letter. But
the model would then learn from one source and predict from another.

**Coverage by era.** Kaggle is compiled from Ergast, so its qualifying gaps
are expected to match Jolpica's. This was not checked file by file, because
it needs a download. Kaggle has no data that Jolpica lacks for the issue's
features. F1DB, studied in `research/f1db.md`, has qualifying and grids from
its own sources under CC BY 4.0 ([F1DB README][f1db-readme]). It is the
alternative source ADR-002 already names, to be adopted as a whole if ever.

## Baselines and expected accuracy

**Computed for this study.**

- **Pole sitter wins, all history.** Jolpica lists 1,175 result rows with
  position 1 ([winners][j-winners]) and 512 of them with grid 1
  ([winners from grid 1][j-pole-winners]): 43.6%. There are more winning rows
  than races (1,172) because shared drives in the 1950s list two winners.
  Grid 1 in Jolpica is the starting position after penalties, not the fastest
  qualifier.
- **2024, from the recorded fixture** (`tests/fixtures/jolpica/2024/results`,
  24 races, 479 rows, no request):
  - grid 1 won 11 of 24 races (46%);
  - the winner started in the top three in 20 of 24 races (83%), and from
    17th once;
  - the grid's top three took 48 of the 72 podium places (67%);
  - the mean rank correlation (Spearman) between grid and finishing order,
    over all starters in each race, was 0.73.

**How to compute the same from our database**, once `grid` is stored: per
race, compare the result with `position = 1` to the row with `grid = 1`, and
the set of `position <= 3` with the three lowest non-zero grids. Group by
season to see how the baseline moves by era. It is a SQL query, no library.

**Published work.**

- Wesselbaum and Owen used every race from 1950 to 2013. After controlling
  for driver, constructor and track, pole position is worth "about a 10
  percentage point higher probability of winning the race", or two positions,
  and the effect "varies over seasons" ([Wesselbaum and Owen 2021][wo2021]).
  This is an effect size, not a forecast accuracy.
- Henderson and Kirrane forecast the 2010 to 2013 seasons with
  Plackett-Luce ranking models. They found that down-weighting past results
  helps, and that some models "are competitive with the forecasts implied by
  bookmakers odds" ([Henderson and Kirrane 2018][hk2018]). Bookmakers' odds
  are a stronger baseline than the grid, but they are not open data.
- van Kesteren and Bergkamp, on 2014 to 2021, attribute "approximately 88 %
  of the variance in race results" to the constructor
  ([van Kesteren and Bergkamp 2023][vkb2023]). Bell and colleagues, on 1950
  to 2014, also find team effects larger than driver effects, and growing
  ([Bell et al. 2016][bell2016]). Team form is therefore the feature most
  likely to add to the grid.
- Krzysztoń and Smołka report 82.25% accuracy on four classes (winner, podium,
  points, no points) with an ensemble of SVM, Random Forest and gradient
  boosting, on OpenF1 data for 2023 and 2024 ([Krzysztoń and Smołka
  2026][ks2026]). They split the data 70/30 and by 5-fold cross-validation,
  not by season. One feature is "wins before", and no grid baseline is
  reported. The figure cannot be compared with the grid, and the split is the
  one the issue warns against.

No peer-reviewed paper found reports a season-split model against the
"pole sitter wins" or "finish in grid order" baselines. Many hobby
repositories claim small margins over the grid, but they are not primary
sources and are not cited here. The expected gain is unknown until our own
backtest measures it.

## Method

**Random Forest and gradient boosting.** Both are in the official
documentation as tree ensembles that handle missing values natively, which
matters here because qualifying times are missing in early seasons.

- scikit-learn's `RandomForestClassifier` "has native support for missing
  values (NaNs)", and its probabilities are the mean over trees
  ([RandomForestClassifier][skl-rf]). Random forests have "difficulty making
  predictions near 0 and 1", so their probabilities need checking with a
  calibration curve before they are shown as percentages
  ([calibration][skl-calibration]).
- XGBoost "supports missing values by default" ([XGBoost FAQ][xgb-faq]). It
  also has ranking objectives (`rank:ndcg`, `rank:pairwise`) that learn a
  finishing order within a group, here a race ([learning to rank][xgb-ltr]).
  That fits "finishing position" better than a classifier per driver.
- scikit-learn's own `HistGradientBoostingClassifier` has missing-value and
  categorical support built in, and is "inspired by LightGBM"
  ([ensembles][skl-ensemble]). It gives a boosting model without adding the
  `xgboost` dependency.

**Split by season.** scikit-learn warns that shuffling time-ordered data
leads "to a model that is overfit and an inflated validation score"
([cross-validation, note on shuffling][skl-cv-shuffle]).

- `TimeSeriesSplit` trains on earlier rows and tests on later ones, with
  successive training sets as supersets ([TimeSeriesSplit][skl-cv-tss]). It
  splits by row index, so rows must be sorted by date. A split can fall
  inside one race unless the folds are aligned to seasons.
- `GroupKFold` and `LeaveOneGroupOut` keep a group, here a season, out of
  training ([grouped data][skl-cv-group]). They also train on seasons after
  the one tested, which uses the future.
- What the issue means is a walk-forward loop by season: for each season S,
  train on every season before S and test on S. It is a few lines around the
  model and matches how the model would be used.

**Leakage risks specific to this data.**

- **Standings after the race.** Our standings tables hold the latest round of
  each season, and a standings row after round N includes round N's points
  and wins. Any standings feature must be the table after round N-1.
- **Grid versus qualifying.** `grid` is final after penalties and arrives
  with the race results, so at prediction time only qualifying is available.
  Train on what is available before the start (qualifying position, with
  penalties known at the time where Jolpica has them), or accept and measure
  the skew.
- **DNFs and status.** Status and laps are outcomes. A reliability feature is
  fine only as a rate over earlier races. The status vocabulary changes in
  2025 ([Ergast differences][j-doc-diff]).
- **Team form.** Rolling windows must stop before the race, and the
  constructor is the one entered for this race, not the season's last.
- **Era changes.** The pole effect varies over seasons ([Wesselbaum and Owen
  2021][wo2021]), and constructors explain most of the variance
  ([van Kesteren and Bergkamp 2023][vkb2023]). A model trained on all of
  history may be worse than one trained on recent seasons. The backtest
  should compare both.

## Where predictions live

The public site is static. No visitor reaches an API or a database (ADR-010),
and ADR-011 keeps that on S3 and CloudFront. Each publication restores the
historical data dump into an ephemeral PostgreSQL, imports the current season,
starts the API and renders pages. It runs four times a day, at
`17 1,7,13,19 * * *` (ADR-011).

- **On request by the API: ruled out for visitors.** There is no public API.
  An endpoint would only serve the `local` environment.
- **Batch at publication time: fits.** After the import, a step predicts the
  next race from the data in the ephemeral database and renders the
  prediction. The page shows when the prediction was made. A run after
  qualifying and before the start (for most races, the 19:17 UTC run on
  Saturday or the 07:17 UTC run on Sunday) would include qualifying, if
  Jolpica has published it. How soon Jolpica publishes qualifying was not
  checked.
- **The track record needs storage the platform lacks.** Every publication
  starts from the dump, so a prediction made on Saturday is gone on Monday.
  Re-running the model on Monday for last Sunday's race is a backtest. With
  hindsight in the data, it is not a track record. Predictions must be saved
  when made, before the start, somewhere that survives the run: a file in the
  S3 bucket of ADR-011, or a release asset like the dump. That is a new piece
  of state, and it needs its own decision.
- **Where the code runs.** The renderer already runs on the GitHub runner
  with its own extra (`uv run --frozen --extra web`, in
  `scripts/publish-site.sh`), outside the API image. A `predict` extra could
  run there too. The API image and its Trivy scan would not change, and
  training could run in the same step.

**Dependency cost.** Wheel sizes on PyPI for Python 3.12 on Linux x86_64,
compressed: scikit-learn 1.10.0 is 9.6 MB, and it requires scipy (35.3 MB),
numpy (15.7 MB), joblib and threadpoolctl ([scikit-learn][pypi-skl],
[scipy][pypi-scipy], [numpy][pypi-numpy]). `xgboost` 3.4.1 is 57.6 MB and on
Linux also requires `nvidia-nccl-cu13`, a 207 MB wheel ([xgboost][pypi-xgb],
[nvidia-nccl-cu13][pypi-nccl]). `xgboost-cpu` is 5.8 MB, with "a drastically
smaller disk footprint" and no GPU support ([XGBoost install][xgb-install],
[xgboost-cpu][pypi-xgbcpu]). Installed sizes are larger and were not
measured. For comparison, the current API image is about 74 MB compressed
(`docker images`, local).

**Security surface.** The CI's Trivy scan fails on HIGH or CRITICAL findings
(`api-checks.yml`). The GitHub Advisory Database lists past high or critical
advisories for scikit-learn, numpy, scipy and joblib, all from 2014 to 2022
and fixed in old versions, and none for xgboost ([advisories][gh-adv]). The
larger risk is model files. scikit-learn's persistence guide says pickle
"should only be used if the artifact ... is coming from a trusted and
verified source". It also says no method supports loading a model trained
with another scikit-learn version ([model persistence][skl-persist]).
Training in the same step that predicts avoids storing a model file at all.
At this data size (about 26,000 rows) training is short, but that was not
measured.

## Showing accuracy to visitors

- **A track record per race**, kept from the first published prediction on:
  for each race, the predicted winner and podium, the grid's winner and
  podium, and the result. Each prediction shows when it was made. Past rows
  are never recomputed.
- **The baseline next to the model**, on the same races: winner hit rate,
  and podium places hit out of three, for both. If the model does not beat
  the grid, the page says so.
- **Probabilities, if shown, scored as probabilities.** The Brier score is
  "the squared error in case of classification with one-hot encoded targets"
  ([model evaluation][skl-eval-brier]), and lower is better. Log loss is the
  other common choice ([log loss][skl-eval-logloss]). The grid gives a
  probability baseline too: the historical win rate of each grid slot. Top-k
  hit rate is "a generalization of accuracy_score"
  ([top-k accuracy][skl-eval-topk]), here the share of races where the winner
  was in the model's top three.
- **Calibration**: a reliability plot of predicted against observed win
  rates ([calibration][skl-calibration]) is the honest test of whether "40%"
  means 40%. With about 24 races a season it needs several seasons to say
  much. The page should state how many races the figures rest on.
- **Backtest figures labelled as backtest**: walk-forward results on past
  seasons can be shown as "how this model would have done", separate from
  the live track record.

## Options for triage

1. **Close.** Nothing changes. The grid baseline already explains much of a
   race, and the site has no state to keep a track record.
2. **Keep for later (recommended for now).** Record the facts above in the
   issue. Reopen when one of the triggers below happens.
3. **Turn into a ready issue, narrowed (the close alternative).** Store
   `grid` from the results the importer already reads, plus a backfill and a
   new dump. Then run an offline walk-forward backtest by season, outside the
   API image, comparing the grid baseline, a Random Forest and
   `HistGradientBoostingClassifier`, with the metrics above. The criterion is
   to report the margin over the grid, whatever it is. Nothing on the public
   site. A second issue, only if the margin is worth it, would cover
   qualifying, frozen predictions and the track-record page, and would need a
   decision on where predictions are stored.
4. **Turn into a ready issue as written.** Not recommended. It bundles new
   imports, a new kind of state, a model and a page, before knowing whether
   the model beats the grid.

## When this would be wrong

- **The goal is the method, not the prediction.** If the maintainer wants a
  portfolio piece on leakage-safe evaluation, option 3 is worth doing now,
  even if the model only ties with the grid.
- **A backtest shows a clear margin**, for example several points of
  winner or podium hit rate over the grid across recent seasons. Then
  showing predictions to visitors is worth the new state.
- **Jolpica publishes qualifying, or a starting grid, soon after the
  session.** That makes Saturday-night predictions reliable. If it only
  appears after the race, a pre-race prediction can use only standings and
  form. Its margin over a grid that the visitor can already see would then
  be hard to show.
- **The project moves to F1DB (ADR-002 triggers).** F1DB has grids and
  qualifying for its whole history under CC BY 4.0, which changes the data
  cost of the issue.
- **A persistent place for small state is added anyway**, for example for
  another feature on S3. Then frozen predictions cost little.

## Not verified

- Ergast's own data licence: its terms page at ergast.com no longer exists,
  and the domain serves unrelated content. Web archives could not be read
  from this environment.
- Kaggle's files, including qualifying coverage by era: not downloaded.
- Qualifying coverage for 1995 to 2001: only 1993, 1994, 2002 and 2003 were
  checked.
- How soon after a session Jolpica publishes qualifying, and whether it ever
  publishes a starting grid before the race.
- Installed sizes of scikit-learn and xgboost, and training time on our data.
- Any peer-reviewed comparison of a season-split model with the grid
  baseline: none was found.

## Sources

- This project: ADR-002 and its amendment, ADR-005, ADR-006 and its
  amendments, ADR-007, ADR-010, ADR-011, `GLOSSARY.md`,
  `research/f1db.md`; in formula-insights-api `app/models.py`,
  `app/importer.py`, `app/jolpica.py`, `scripts/publish-site.sh`,
  `.github/workflows/api-checks.yml`, `tests/fixtures/jolpica/2024/results`
- Jolpica
  - [`TERMS.md`][j-terms], [README][j-readme],
    [Ergast differences][j-doc-diff]
  - Endpoint docs: [qualifying][j-doc-qualifying],
    [driver standings][j-doc-standings], [sprint][j-doc-sprint],
    [results][j-doc-results]
  - API requests sent on 2026-12-09: [winners][j-winners],
    [winners from grid 1][j-pole-winners], [all results][j-results-all],
    [grid 0][j-grid0], qualifying [1993][j-q1993], [1994][j-q1994],
    [2002][j-q2002], [2003][j-q2003]
- Kaggle: [dataset page][kaggle], [dataset metadata][kaggle-meta]
- Ergast: [ergast.com/mrd][ergast] (no longer Ergast)
- F1DB: [README][f1db-readme]
- Papers: [Wesselbaum and Owen 2021][wo2021],
  [Henderson and Kirrane 2018][hk2018],
  [van Kesteren and Bergkamp 2023][vkb2023], [Bell et al. 2016][bell2016],
  [Krzysztoń and Smołka 2026][ks2026]
- scikit-learn: [cross-validation][skl-cv-tss], [ensembles][skl-ensemble],
  [RandomForestClassifier][skl-rf], [calibration][skl-calibration],
  [model evaluation][skl-eval-brier], [model persistence][skl-persist]
- XGBoost: [installation][xgb-install], [FAQ][xgb-faq],
  [learning to rank][xgb-ltr]
- PyPI: [scikit-learn][pypi-skl], [scipy][pypi-scipy], [numpy][pypi-numpy],
  [xgboost][pypi-xgb], [xgboost-cpu][pypi-xgbcpu],
  [nvidia-nccl-cu13][pypi-nccl]
- GitHub Advisory Database: [pip advisories][gh-adv]

[j-terms]: https://github.com/jolpica/jolpica-f1/blob/main/TERMS.md
[j-readme]: https://github.com/jolpica/jolpica-f1/blob/main/README.md
[j-doc-diff]: https://github.com/jolpica/jolpica-f1/blob/main/docs/ergast_differences.md
[j-doc-qualifying]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/qualifying.md
[j-doc-standings]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/driverStandings.md
[j-doc-sprint]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/sprint.md
[j-doc-results]: https://github.com/jolpica/jolpica-f1/blob/main/docs/endpoints/results.md
[j-winners]: https://api.jolpi.ca/ergast/f1/results/1.json?limit=1
[j-pole-winners]: https://api.jolpi.ca/ergast/f1/grid/1/results/1.json?limit=1
[j-results-all]: https://api.jolpi.ca/ergast/f1/results.json?limit=1
[j-grid0]: https://api.jolpi.ca/ergast/f1/grid/0/results.json?limit=1
[j-q1993]: https://api.jolpi.ca/ergast/f1/1993/qualifying.json?limit=1
[j-q1994]: https://api.jolpi.ca/ergast/f1/1994/qualifying.json?limit=1
[j-q2002]: https://api.jolpi.ca/ergast/f1/2002/qualifying.json?limit=1
[j-q2003]: https://api.jolpi.ca/ergast/f1/2003/qualifying.json?limit=1
[kaggle]: https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020
[kaggle-meta]: https://www.kaggle.com/api/v1/datasets/view/rohanrao/formula-1-world-championship-1950-2020
[ergast]: https://ergast.com/mrd/
[f1db-readme]: https://github.com/f1db/f1db/blob/main/README.md
[wo2021]: https://doi.org/10.1111/1467-8462.12401
[hk2018]: https://doi.org/10.1214/17-BA1048
[vkb2023]: https://doi.org/10.1515/jqas-2022-0021
[bell2016]: https://doi.org/10.1515/jqas-2015-0050
[ks2026]: https://ph.pollub.pl/index.php/jcsi/article/download/8462/5371/41814
[skl-cv-tss]: https://scikit-learn.org/stable/modules/cross_validation.html#time-series-split
[skl-cv-group]: https://scikit-learn.org/stable/modules/cross_validation.html#cross-validation-iterators-for-grouped-data
[skl-cv-shuffle]: https://scikit-learn.org/stable/modules/cross_validation.html#a-note-on-shuffling
[skl-ensemble]: https://scikit-learn.org/stable/modules/ensemble.html#histogram-based-gradient-boosting
[skl-rf]: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html
[skl-calibration]: https://scikit-learn.org/stable/modules/calibration.html
[skl-eval-brier]: https://scikit-learn.org/stable/modules/model_evaluation.html#brier-score-loss
[skl-eval-logloss]: https://scikit-learn.org/stable/modules/model_evaluation.html#log-loss
[skl-eval-topk]: https://scikit-learn.org/stable/modules/model_evaluation.html#top-k-accuracy-score
[skl-persist]: https://scikit-learn.org/stable/model_persistence.html
[xgb-install]: https://xgboost.readthedocs.io/en/stable/install.html
[xgb-faq]: https://xgboost.readthedocs.io/en/stable/faq.html
[xgb-ltr]: https://xgboost.readthedocs.io/en/stable/tutorials/learning_to_rank.html
[pypi-skl]: https://pypi.org/project/scikit-learn/1.10.0/
[pypi-scipy]: https://pypi.org/project/scipy/1.18.1/
[pypi-numpy]: https://pypi.org/project/numpy/2.5.5/
[pypi-xgb]: https://pypi.org/project/xgboost/3.4.1/
[pypi-xgbcpu]: https://pypi.org/project/xgboost-cpu/3.4.1/
[pypi-nccl]: https://pypi.org/project/nvidia-nccl-cu13/2.32.7/
[gh-adv]: https://github.com/advisories?query=ecosystem%3Apip
