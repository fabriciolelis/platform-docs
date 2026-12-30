# Sprint close runbook

## Purpose

Closes a sprint the way Sprints 5 to 7 were closed: the merged work reaches the
`local` environment, the historical data dump and the public site are renewed
with it, and the review records the evidence. Run it after every scope item of
the sprint is merged.

Two steps start long or public runs and wait for the maintainer's go-ahead:
the data dump (step 3) and the publication (step 5). Ask before starting
either, and say what will run and for how long.

| Step | What | Go-ahead | Time |
| --- | --- | --- | --- |
| 1 | Start the local cluster | No | A few minutes |
| 2 | Promote the image | Merging the pull request is the maintainer's | Minutes |
| 3 | Renew the historical data dump | **Yes** | Minutes (incremental) or about 3 h 15 min (full) |
| 4 | Compare the row counts with the previous dump | No | A few minutes |
| 5 | Run the publication | **Yes** | About a minute |
| 6 | Check the public site | No | Minutes |
| 7 | Write the review | Merging it is the maintainer's | An hour or so |
| 8 | Close the spec, the review issue and the milestones; stop the cluster | No | Minutes |

## 1. Start the local cluster

The cluster is stopped between sprints with its data kept:

```bash
k3d cluster start formula-insights-local
kubectl -n argocd get applications
```

Wait until every Application is `Synced` and `Healthy`. If the cluster was
deleted, create it again as `platform-gitops/README.md` describes. That README
tears the cluster down with `k3d cluster delete`, because its data is
disposable; between sprints it is only stopped (step 8), so the next close
starts faster.

## 2. Promote the image

Promote the image of the last commit on `formula-insights-api` `main` whose
checks passed, as `platform-gitops/README.md` ("Promote a new image")
describes: one pull request that changes `newTag` in
`applications/formula-insights/overlays/local/kustomization.yaml` to the full
commit SHA, with the output of the `gh attestation verify ... | jq -er`
command in its body. The body refers to the sprint's issues and the review
issue.

`scripts/promote.sh` in `platform-gitops` opens that pull request. Pass the
sprint's issues and the review issue with `--refs`:

```bash
scripts/promote.sh --refs "Refs fabriciolelis/formula-insights-api#<issue>, fabriciolelis/platform-docs#<review issue>."
```

After the merge, check that:

- Argo CD ran the migration Job and it succeeded; note how long it took;
- every Application is `Synced` and `Healthy`; note the platform-gitops commit.

Note for the review: the pull request, the image's short SHA, its digest, the
signing workflow and ref, and the image checks run of that commit with its
Trivy result (no HIGH or CRITICAL outside `.trivyignore`). The Trivy findings
are in the "Summarize image scan" step of the **API checks** workflow run for
that commit.

## 3. Renew the historical data dump

**Ask first**, and say which kind of dump will run and for how long:

| Kind | What it imports | Time |
| --- | --- | --- |
| Incremental (default) | Restores the latest `data-*` Release and imports from that Release's last season to the current one | A few minutes; the import takes about 75 seconds per completed season |
| Full (`full` input) | Every season from 1950, into an empty database | About 3 h 15 min, because the importer keeps under Jolpica's limit of 500 requests an hour |

Choose a **full** dump when one of these is true; an incremental dump never
touches the older seasons, so it would miss the change:

- **The importer changed what it stores since the last Release.** The Release
  notes name the image that made the dump. From a checkout of
  `formula-insights-api`, read what changed between that image and the one
  promoted in step 2:

  ```bash
  git log --oneline <release image SHA>..<promoted image SHA> -- app/importer.py app/jolpica.py app/models.py migrations
  ```

  When the migrations changed the schema, an incremental dump stops with an
  error that asks for a full one. Any other change is for you to judge.
- **The last full dump is more than three months old.** Jolpica also corrects
  old seasons. The title of each Release states its kind; those without one,
  up to `data-2026-12-19`, are full. This prints the last full dump:

  ```bash
  gh release list -R fabriciolelis/formula-insights-api --limit 100 --json tagName,name,publishedAt \
    --jq '[.[] | select((.tagName | startswith("data-")) and (.name | endswith("(incremental)") | not))] | max_by(.publishedAt) | "\(.tagName) \(.publishedAt)"'
  ```

If the close runs both kinds to compare them, run the **incremental one
first**: it starts from the latest Release, so after the full dump it would
start from that one and the comparison would prove nothing.

A background wait in an agent session ends after two hours. For a full dump,
note the expected end time and ask the maintainer to say when it is past.

Run the **Historical data dump** workflow on `formula-insights-api`, on `main`
and without a season range (a range is a test and creates no Release). It reads
the image from the `local` overlay on platform-gitops `main`, so it runs only
after step 2 is merged.

```bash
gh workflow run data-dump.yml -R fabriciolelis/formula-insights-api                # incremental
gh workflow run data-dump.yml -R fabriciolelis/formula-insights-api -f full=true   # full
gh run list -R fabriciolelis/formula-insights-api --workflow data-dump.yml --limit 1
```

Note for the review: the run ID, the kind of dump, the seasons it imported and
the image it used (in the job summary), how long it took and the Release it
created (`data-YYYY-MM-DD`, with `-2` for a second one on the same day).

## 4. Compare the row counts with the previous dump

Compare the new Release with the previous `data-*` Release, from a checkout of
`formula-insights-api` (it needs Docker), into two new directories (`gh release
download` refuses to overwrite a file):

```bash
gh release download data-<previous> -R fabriciolelis/formula-insights-api --pattern 'formula-insights-*.dump' --dir old
gh release download data-<new> -R fabriciolelis/formula-insights-api --pattern 'formula-insights-*.dump' --dir new
scripts/compare-dumps.sh old/*.dump new/*.dump data-<previous> data-<new>
```

If step 3 ran both kinds, compare the incremental Release with the full one in
the same way.

The script prints the review's row-count table. Every difference must be
explained by data Jolpica added since the previous dump, such as a race run in
between. Find which rows changed, for example the results per race of the
current season, and write it down. A difference that Jolpica does not explain
blocks the review: open an issue and stop here.

## 5. Run the publication

**Ask first:** it replaces the public site.

The scheduled publications start hours late or not at all, so the review
relies on one started by hand after the new dump exists:

```bash
gh workflow run publication.yml -R fabriciolelis/formula-insights-api
gh run list -R fabriciolelis/formula-insights-api --workflow publication.yml --limit 1
```

Check in the run's log that it restored the new Release and used the promoted
image. Note the run ID and the "Data as of" date it printed.

Also report the scheduled publications since the previous review: their
result, how late each started and which slots had no run. From a checkout of
`formula-insights-api`, with `--since` the time the previous review was merged
(or the time the current schedule was merged, if later) and `--until` now, both
in UTC:

```bash
gh run list -R fabriciolelis/formula-insights-api --workflow publication.yml --event schedule --limit 100 \
  --json databaseId,conclusion,createdAt \
  | scripts/schedule-report.py --since <YYYY-MM-DDTHH:MMZ> --until <YYYY-MM-DDTHH:MMZ>
```

The script prints a table of the runs and a summary line for the review.

Look into every failed run and write down why it failed.

## 6. Check the public site

Open <https://d3rccsqqedus2b.cloudfront.net/> and check:

- the footer shows the "Data as of" date of step 5;
- a page touched by the sprint shows the change, and a race added since the
  previous dump has its results (for example the race behind a difference in
  step 4).

## 7. Write the review

Write `reviews/sprint-N-review.md` in platform-docs in the format of
`reviews/sprint-8-review.md`. List the sprint's issues and pull requests in
every repository, those of the milestone and those merged in the period
without it (replace `Sprint N` and the start date):

```bash
for repo in formula-insights-api platform-docs platform-gitops platform-infrastructure; do
  echo "== $repo"
  gh issue list -R "fabriciolelis/$repo" --milestone "Sprint N" --state all --limit 100 \
    --json number,title,state --jq '.[] | "#\(.number) \(.state) \(.title)"'
  gh pr list -R "fabriciolelis/$repo" --state merged --search "merged:>=<YYYY-MM-DD>" --limit 100 \
    --json number,title,milestone --jq '.[] | "PR #\(.number) [\(.milestone.title // "-")] \(.title)"'
done
```

The review has:

- **Outcome:** what the sprint delivered, against its plan and spec.
- **Evidence reviewed:** one row per exit criterion of
  `sprints/sprint-N-plan.md`, with its evidence and result; then the table of
  promotion, data dump, image checks and publication runs from steps 2 to 5;
  then the row-count table of step 4 and the explanation of each difference.
- **Additional work**, **Corrections made**, **Carried over** (and what is no
  longer carried over) and **Lessons**.

Add the review to `reviews/README.md`. Its pull request says `Closes #<review
issue>`.

## 8. Close the spec, the review issue and the milestones; stop the cluster

After the review is merged:

1. Comment on the spec issue with what was delivered, the Release, the
   publication run and the review pull request, then close it.
2. Check that the review issue was closed by the review pull request, and that
   every issue of the milestone is closed or moved to the next sprint.
3. Close the sprint milestone in every repository that has it (replace
   `Sprint N`):

   ```bash
   for repo in formula-insights-api platform-docs platform-gitops platform-infrastructure; do
     number=$(gh api "repos/fabriciolelis/$repo/milestones" --jq '.[] | select(.title == "Sprint N") | .number')
     [ -n "$number" ] && gh api -X PATCH "repos/fabriciolelis/$repo/milestones/$number" -f state=closed
   done
   ```

4. Stop the local cluster, keeping its data:

   ```bash
   k3d cluster stop formula-insights-local
   ```
