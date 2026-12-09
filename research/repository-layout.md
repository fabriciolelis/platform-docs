# One repository or several

- Issue: none yet (question from the maintainer, 2026-12-09)
- Decision: not decided.
- Date checked: 2026-12-09
- Read-only checks on GitHub for this study: repository settings, branch
  protection, milestones, releases, issue and pull request counts, the
  Pages environment and the OIDC subject setting of the four repositories.
  Nothing was changed.

## Summary

*Note (2026-12-09):* after this study the maintainer described the second
application: a machine-learning app built from the ideas in
formula-insights-api#78 to #81 that also follows a race as it happens, and
that does not run all the time but is started on demand to show the product.
That makes it a second workload with its own services, so option (a) below
applies to it. Where its live data would come from is a separate study, not
done yet.

Recommendation: **keep the four repositories through Sprint 8, and decide
where the second application goes only when its nature is known.** If it is
a deployable part of Formula Insights (for example a prediction step in the
publication, reading the same dump), put it in `formula-insights-api`
(option b). If it is a second workload with its own image, data and deploy,
give it its own repository (option a). Do not fold `platform-gitops` into a
monorepo in any case (it would undo ADR-003). Merging apps, docs and
infrastructure into one repository with GitOps kept apart (option d) is a
defensible later choice, but it is a migration with its own ADR, best done
between sprints, not during Sprint 8.

- **What the boundaries buy today is mostly the GitOps one.** Argo CD watches
  only `platform-gitops`, so a promotion is a separate, reviewable pull
  request with the attestation output pasted in (ADR-003: "Delivery requires
  an additional repository update, which is deliberate evidence of promotion
  control"). Argo CD's own best practices call a separate manifests
  repository "highly recommended". The other three boundaries buy less for a
  single maintainer: no separate access exists to protect, and the CI of each
  repository is already one workflow per concern.
- **Several mechanics are tied to repository names**, and a move would touch
  them: the OIDC trust of the Sprint 8 role (scoped to
  `formula-insights-api`), `gh attestation verify` in promotion pull
  requests, the raw URL to `platform-gitops` that the publication and the
  dump workflows read, the `data-*` releases, the GitHub Pages site (one per
  repository), the Sprint 8 milestone in four repositories, and 185
  cross-repository references such as `formula-insights-api#78` in 26
  documents here.
- **A monorepo on GitHub Free works, with known workarounds.** The main trap
  is documented: a workflow skipped by a path filter leaves its required
  checks "Pending" and blocks the merge. Jobs skipped by an `if` condition
  report success instead.
- **AI agents already work across repositories here.** Sessions start in the
  parent folder that holds the four clones, and `docs/agents/domain.md` tells
  agents to read `../platform-docs`. Claude Code loads a subdirectory's
  `CLAUDE.md` on demand, so a monorepo with one `CLAUDE.md` per component
  would also work; the gain is one pull request per change, not better
  instructions.
- **Industry standard:** keeping GitOps configuration in its own repository
  is Argo CD's documented recommendation, a moderately strong consensus
  (Flux documents keeping source and manifests together as common too). For
  everything else, monorepo versus several repositories has **no industry
  standard**: both are widespread and the choice is about tooling and team
  shape, not correctness.

This is a close call between "keep and add a repository" (a) and the hybrid
(d). It turns on how often a change needs pull requests in several
repositories, which this study did not measure, and on what the second
application is.

## The question

The maintainer is thinking of a new application next to Formula Insights,
which is why the feature ideas formula-insights-api#78 to #81 exist
(race prediction, tyre degradation, driver identification from telemetry,
weather against lap time). Its nature is not decided. This study treats it
as "a second workload with its own image, data and deploy", and notes where
the answer would change if it is instead a part of Formula Insights. The
question is whether the platform should stay in four repositories, get a
fifth, or move into one repository.

## What we have today

Read from the local clones and, read-only, from GitHub on 2026-12-09.

| Repository | Holds | Workflows | Required checks on `main` | Issues / PRs |
| --- | --- | --- | --- | --- |
| `formula-insights-api` | API, importer, site renderer (`web/`), migrations, Dockerfile | `api-checks.yml` (test, image build, Trivy, Semgrep, publish to GHCR with provenance and SBOM attestations), `publication.yml` (site to GitHub Pages), `data-dump.yml` (`data-*` releases) | Test and lint; Build and scan container image; Static analysis; GitGuardian Security Checks | 40 / 48 |
| `platform-gitops` | Kustomize bases and overlays, Argo CD Applications, SOPS secrets | `validate.yml` (kubeconform and rule tests) | Validate manifests; GitGuardian | 9 / 24 |
| `platform-docs` | ADRs, glossary, research, sprints, reviews, runbooks | `docs-checks.yml` (markdownlint, offline link check) | Markdown lint; Internal links; GitGuardian | 24 / 44 |
| `platform-infrastructure` | Terraform, empty until Sprint 8 | none yet (Sprint 8 item 4 adds one) | GitGuardian | 4 / 4 |

All four are public, created on 2026-08-23, use classic branch protection
with no required review and no path filters, and have an open `Sprint 8`
milestone (6, 2, 5 and 4 issues). Only `formula-insights-api` has GitHub
Pages, with a `github-pages` environment. It also has four `data-*`
releases. No repository has a `CODEOWNERS`, Dependabot or Renovate file.
`REPOSITORIES.md`, named by platform-docs#1 (still open), does not exist;
the boundaries are stated in each README and checked in the Sprint 0 review
("Application, GitOps, infrastructure, and documentation responsibilities
do not overlap").

Every agent file (`CLAUDE.md`, `docs/agents/*.md`) is per repository, and
`docs/agents/domain.md` says the system "is split across four repositories"
and that the domain docs are found as the sibling clone `../platform-docs`.

## What each boundary buys, and what a merge would break

| Mechanism | Today | In a monorepo of everything (c) | In the hybrid, GitOps apart (d) |
| --- | --- | --- | --- |
| Argo CD source | Every Application has `repoURL: …/platform-gitops.git` and a path under it. | `repoURL` changes; every commit, app commits included, invalidates Argo CD's manifest cache for all Applications in that repository unless each has `manifest-generate-paths`. | Unchanged. |
| Promotion as evidence (ADR-003) | A `newTag` pull request in `platform-gitops`, with `gh attestation verify` output. | Still possible as a pull request touching only `deploy/`, but it is no longer "an additional repository update"; ADR-003 needs rewording. | Unchanged. |
| OIDC trust for AWS (Sprint 8 item 5) | The role is to trust `formula-insights-api`. GitHub reports `use_immutable_subject: true` for it, so the subject starts with the owner and repository IDs. Any workflow of that repository on the trusted ref matches. | The repository part of the subject now matches every app, infra and docs workflow. Scoping to the publication needs the `environment` in the subject, or a custom subject with `job_workflow_ref` (which applies to reusable workflows). | Same as (c), for the merged repository. |
| Attestation verification | `gh attestation verify … --owner fabriciolelis` in the README and promotion PRs. `--repo` and `--signer-workflow` are optional. | Works for two images; to tell them apart, add `--signer-workflow` per image. Images keep their own names in GHCR. | Same as (c). |
| Data dump releases | `data-YYYY-MM-DD` releases, found by the `data-` prefix. | Releases and the "Latest" marker are shared with any other component's releases; the prefix filter already copes. Old releases stay in the old repository unless recreated. | Same as (c). |
| Public site | GitHub Pages of `formula-insights-api`; one Pages site per repository. Moves to S3 in Sprint 8 (ADR-011), leaving only a link page. | One Pages site for the whole repository; the old address would need to stay as a redirect page in the archived repository. | Same as (c). |
| Raw URL to the promoted tag | `publication.yml` and `data-dump.yml` read `raw.githubusercontent.com/…/platform-gitops/main/…`. | Becomes a path in the same checkout. | Unchanged. |
| Issues, milestones, links | Numbers per repository; `formula-insights-api#78` style links in 26 documents. | Issues can be transferred, keeping comments and assignees, and the old URL redirects. Numbers change; the text `repo#N` in Markdown does not update itself. Pull requests are not transferable. | Same as (c), for three repositories. |
| CI per concern | One workflow per repository, all required, no path filters. | Path filters or job conditions needed so a docs change does not build the image (see [Monorepo mechanics](#monorepo-mechanics-on-github-free)). | Same as (c), without the GitOps checks. |

What the boundaries do not buy here: Argo CD's "separation of access"
reason assumes developers who should not push to production; with one
maintainer and no required reviews, that reason is absent. Its "infinite
loop" reason applies only when CI pushes to the configuration repository,
which no workflow here does: promotions are made by hand (ADR-003).

## Argo CD's guidance on configuration and source

The [Argo CD best practices][argocd-bp] say that "Using a separate Git
repository to hold your Kubernetes manifests" is "highly recommended". Its
five reasons, in short:

1. a clean separation of code and config, so a manifest change such as
   replicas does not trigger a full CI build;
2. a cleaner audit log of configuration changes, without development noise;
3. an application built from several repositories but deployed as a unit;
4. separation of access between developers and those who push to
   production;
5. avoiding an infinite loop when CI pushes manifest changes to the same
   repository.

The page says nothing about monorepos of application code. Argo CD's
[high availability guide][argocd-ha] describes the monorepo cost on the Argo
CD side: it "uses the repository commit SHA as a cache key", and "A new
commit to the Git repository invalidates the cache for all applications
configured in the repository". The `manifest-generate-paths` annotation
limits that to listed paths.

Other primary sources are less strict. Flux's [repository structure
guide][flux-repo] says "It is common to use the same repository to store
both the application source code and its deployment manifests". The
[OpenGitOps principles][opengitops] (declarative, versioned and immutable,
pulled automatically, continuously reconciled) say nothing about how many
repositories.

**Compatibility with a monorepo of everything else:** yes. Argo CD's
guidance is about configuration versus source, not about how source is
split. A repository with the apps, docs and Terraform, plus `platform-gitops`
unchanged, follows it in full. Only option (c) goes against it.

## Options

| Option | What changes | Gains | Costs | Fits when |
| --- | --- | --- | --- | --- |
| (a) Keep four, add a fifth for the new app | A new repository with its own CI, image, attestations, agent files, milestone | Same pattern as today; clean OIDC and attestation scoping; the second workload consumes the platform from outside, which is the reuse test of ADR-001 | One more repository to set up (protection, CI, agent docs, labels); sharing code with the API needs a published package, a Git dependency or a copy; a change spanning both apps needs two PRs | The new app is a second workload with its own data and deploy |
| (b) New app inside `formula-insights-api` | A new package or `uv` extra, maybe a second image and workflow | One PR for a schema change and its consumer; shared code without packaging; already suggested for a prediction step in `research/race-prediction.md` | The repository name no longer describes the content; ADR-001's "second workload" would not be tested by it; CI needs conditions for two images | The new app is a deployable part of Formula Insights, reading its database or dump |
| (c) Full monorepo, GitOps included | Everything in one repository; Argo CD watches it | One clone, one PR for code, config and docs | Contradicts ADR-003 and the Argo CD recommendation; manifest cache churn; the promotion is no longer a separate repository update; largest migration | Rarely; not recommended here |
| (d) Hybrid: apps + docs + infra in one, GitOps apart | Three repositories merged, history kept; `platform-gitops` unchanged | One PR for code, docs and Terraform; one place for agent instructions; ADR-003 untouched | Migration of history, issues and links; OIDC scoping by environment; path conditions in CI; new ADR; old repositories archived | Cross-repository PRs prove frequent, and the second app is ready to be added at the same time |

## Monorepo mechanics on GitHub Free

**Path-filtered workflows.** `on.push.paths` and `on.pull_request.paths`
run a workflow only when matching files change ([workflow
syntax][gh-paths]). With branch filters as well, "the workflow will only run
when both filters are satisfied". Path filters are not evaluated for tag
pushes.

**Required checks with path filters.** GitHub's docs state the trap twice:
"If a workflow is skipped due to path filtering, branch filtering, or a
commit message, then checks associated with that workflow will remain in a
'Pending' state", and the pull request "will be blocked from merging"
([workflow syntax][gh-paths], [troubleshooting required checks][gh-req]).
The documented advice is to "Avoid requiring workflows that can be skipped".
The documented alternative is a job-level condition: "A job that is skipped
will report its status as 'Success'. It will not prevent a pull request from
merging, even if it is a required check" ([job conditions][gh-jobif]). In
practice that means one workflow without path filters, a first job that
detects changed paths, and component jobs with `if:` on its outputs, or one
always-running summary job that is the only required check. The
`api-checks.yml` "CI summary" job already runs with `if: always()`, but it
has `continue-on-error: true` and only reports, so it is not a gate today.

**CODEOWNERS.** Patterns can target directories, such as `/apps/` and
`/apps/github` with different owners ([about code owners][gh-codeowners]).
Code owners "must have write permissions". With one maintainer and no
required review, it adds nothing today.

**Branch protection and rulesets.** Classic branch protection is in use on
all four public repositories today and would carry over. GitHub's [rulesets
page][gh-rulesets] names Team and Enterprise plans; whether rulesets apply
to public repositories on Free was not confirmed (see [Not
verified](#not-verified)).

**Release tags per component.** Releases "are based on Git tags"
([about releases][gh-releases]), per repository, with assets under 2 GiB
each. A monorepo needs a tag prefix per component; the dumps already use
`data-`. `git filter-repo` can rename tags on import
(`--tag-rename '':'my-module-'` in its [README][filter-repo]).

**GitHub Pages.** "Maximum of one pages site per repository" ([about GitHub
Pages][gh-pages]). After ADR-011, the site is on S3, so this matters only
for the link page and for any second public site.

**Two images from one repository.** The attestation action takes a
`subject-name` per image and a `subject-digest` ([using artifact
attestations][gh-attest-howto]), so each image gets its own attestations.
Verification takes `--owner` or `--repo`, and `--signer-workflow` to
"Enforce that the workflow that signed the attestation matches the provided
value" ([`gh attestation verify`][gh-attest-cli]). With two images from one
repository, `--signer-workflow` is what ties an image to its workflow.

**OIDC subjects.** The default subject is per repository and ref, for
example `repo:octo-org/octo-repo:ref:refs/heads/demo-branch`, or
`repo:octo-org/octo-repo:environment:Production` for a job with an
environment ([OIDC reference][gh-oidc-ref]). Repositories created after
2026-07-15 use an immutable format with owner and repository IDs; the API
reports it is on for `formula-insights-api`. A subject can be customized
with `include_claim_keys`, for example `job_workflow_ref`, through the
[OIDC REST API][gh-oidc-api]. In a monorepo, the simplest way to keep the
AWS role limited to the publication is a dedicated environment in the
subject.

**Dependabot or Renovate.** Dependabot's `directories` key takes "a list of
multiple directories of manifests" with globs, and several blocks for one
ecosystem are allowed if their directories do not overlap ([Dependabot
options][gh-dependabot]). None is configured today in any repository.

**Trivy.** Unchanged in kind: one build-and-scan job per image, each with
its own `.trivyignore`.

**Two Python apps sharing code.** A `uv` workspace shares "a single
lockfile". It is not a fit when "members have conflicting requirements" or
need separate virtual environments; then "path dependencies are often
preferable" ([uv workspaces][uv-workspaces]). One `requires-python`
applies to the whole workspace. An ML app with scikit-learn or xgboost next
to the API means one lock with both dependency trees unless path
dependencies are used; the API image would still install only its own
extras, as it does today with `web`.

## Effect on AI coding agents

From the Claude Code [memory documentation][cc-memory]:

- "CLAUDE.md and CLAUDE.local.md files in the directory hierarchy above the
  working directory are loaded at launch. Files in subdirectories load on
  demand", once Claude reads, writes or edits a file in that subdirectory.
- With `--add-dir`, "CLAUDE.md files from these directories are not loaded"
  unless `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` is set.
- `AGENTS.md` is read when no `CLAUDE.md` is present at or above the working
  directory; `.claude/rules/` files can be scoped to paths; and
  `claudeMdExcludes` skips unwanted files in large monorepos.

Today the sessions run from the parent folder that holds the four clones.
That folder is not a repository and has no `CLAUDE.md`, so each repository's
`CLAUDE.md` loads only when the agent touches a file in it, much as a
subdirectory would in a monorepo. A monorepo would let a root `CLAUDE.md`
state the cross-cutting rules once and keep the per-component files that
exist now; the three identical "Agent skills" sections would collapse into
one.

The concrete difference is pull requests. A feature that changes the API,
its promotion and its docs is today three pull requests in three
repositories, merged in order, with links between them. Under (d) the code
and docs become one pull request; the promotion stays a second one by
design. Agents create and link those pull requests well with `gh`, so the
cost is mostly review and ordering, not tooling. The number of past
features that needed several repositories was not counted.

## Migration cost, if the layout changes

- **History.** `git filter-repo` "is now recommended by the git project"
  over `filter-branch`, and its README shows moving a repository into a
  subdirectory with `--to-subdirectory-filter` and prefixed tags
  ([filter-repo README][filter-repo]). Each repository is rewritten into
  its folder, then merged into the target with unrelated histories. The
  four repositories have 75, 72, 29 and 9 commits, so the rewrite is small.
  Commit SHAs change, so links to commits in reviews and ADRs keep pointing
  to the archived repositories.
- **Issues.** Transfers keep comments and assignees; labels and milestones
  are kept only "if they're present in the target repository", and
  milestones must match "by both name and due date"; "The original URL
  redirects to the new issue's URL" ([transferring an issue][gh-transfer]).
  Transfers work only between repositories of the same owner. Pull requests
  cannot be transferred (the page covers issues only), so the 120 pull
  requests stay in archived repositories.
- **References.** The 185 `repo#N` references in this repository are plain
  text and do not follow a transfer. They stay correct as historical links
  through the redirect if left alone; new references would use the new
  repository. ADR-003, ADR-010, ADR-011, the Sprint 8 plan,
  `docs/agents/domain.md` and the READMEs name repositories and would need
  a new ADR or amendments, not edits to accepted ADRs.
- **Settings to recreate.** Branch protection and required checks, the
  GitGuardian app, the Pages environment, labels, the immutable OIDC
  subject setting, GHCR package links, and the AWS role's trust (Sprint 8
  item 5, if already applied).
- **Timing.** Sprint 8 runs from 2026-12-10 to 2027-01-06, with milestones
  in four repositories, issues created on 2026-12-09, and an OIDC role
  scoped to `formula-insights-api` among its items. A move during it would
  change the subject of that role and the paths of open pull requests. The
  least disruptive moment is after the Sprint 8 review and before the
  Sprint 9 milestones are created, so that no open milestone has to be
  transferred. Adding a fifth repository (a) has no such timing constraint.

## When this would be wrong

- **Cross-repository changes turn out frequent.** If most features need
  pull requests in `formula-insights-api` and `platform-docs` together, (d)
  is worth its migration. Counting linked pull requests over Sprints 5 to 8
  would show it.
- **The second application shares a lot of code with the API** (models,
  importer, database access). Then (b), or (d) with a `uv` workspace, beats
  a separate repository, which would need a published package.
- **The second application is a part of Formula Insights**, such as a batch
  prediction run in the publication. Then it is not a second workload under
  the ADR-001 amendment, and (b) is the natural place.
- **A second person or team joins**, with different rights. Then the
  separation-of-access reason in Argo CD's guidance applies, and keeping
  `platform-gitops` and `platform-infrastructure` apart gains weight.
- **CI starts pushing to the configuration repository**, for example
  automatic promotions. Then the separate GitOps repository becomes
  necessary, not just recommended.
- **Portfolio framing.** If the maintainer wants the layout itself to show
  monorepo tooling, (d) is evidence in its own right; if the goal is to
  show the multi-repository GitOps pattern most Argo CD guides describe,
  the current layout is.

## Not verified

- Whether repository rulesets are available on public repositories of a
  personal account on GitHub Free; the rulesets page names only Team and
  Enterprise plans.
- Whether Dependabot accepts `uv` as a `package-ecosystem` value; only the
  first part of the options reference was read, and it mentions uv only in
  tables.
- The full text of Potvin and Levenberg 2016: the ACM pages refused
  automated reads, so only the abstract on Google Research was read. The
  paper's list of drawbacks (tooling, code health, codebase complexity)
  comes from secondary summaries and is not cited above.
- How many past features needed pull requests in more than one repository.
- Whether the OIDC subject would keep the immutable format, with the same
  setting, in a repository created by a merge; and the exact claims GitHub
  emits for a job in a `github-pages`-style environment with AWS.
- Whether a branch protection rule can be scoped to paths; the docs read do
  not say so, and no such option is in use here.

## Sources

- This project: ADR-001 and its amendment, ADR-003, ADR-008, ADR-010,
  ADR-011, `sprints/sprint-8-plan.md`, `reviews/sprint-0-review.md`,
  `research/race-prediction.md`, `docs/agents/domain.md`, the README and
  `CLAUDE.md` of each repository, every workflow in `.github/workflows/` of
  each repository, and the Argo CD Applications in `platform-gitops`
- GitHub API, read on 2026-12-09: repository settings, branch protection,
  milestones, releases, environments and OIDC subject of the four
  repositories
- Argo CD: [best practices][argocd-bp], [high availability][argocd-ha]
- Flux: [repository structure][flux-repo]
- OpenGitOps: [principles][opengitops]
- Google: [Potvin and Levenberg 2016, abstract][google-monorepo]
- GitHub Actions: [workflow syntax, paths][gh-paths],
  [job conditions][gh-jobif], [OIDC reference][gh-oidc-ref],
  [OIDC REST API][gh-oidc-api], [using artifact attestations][gh-attest-howto]
- GitHub: [troubleshooting required checks][gh-req],
  [about code owners][gh-codeowners], [about rulesets][gh-rulesets],
  [about releases][gh-releases], [about GitHub Pages][gh-pages],
  [transferring an issue][gh-transfer], [Dependabot options][gh-dependabot]
- GitHub CLI: [`gh attestation verify`][gh-attest-cli]
- git filter-repo: [README][filter-repo]
- uv: [workspaces][uv-workspaces]
- Claude Code: [memory and CLAUDE.md loading][cc-memory]

[argocd-bp]: https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/
[argocd-ha]: https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/
[flux-repo]: https://fluxcd.io/flux/guides/repository-structure/
[opengitops]: https://opengitops.dev/
[google-monorepo]: https://research.google/pubs/why-google-stores-billions-of-lines-of-code-in-a-single-repository/
[gh-paths]: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
[gh-jobif]: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-jobs-with-conditions
[gh-oidc-ref]: https://docs.github.com/en/actions/reference/security/oidc
[gh-oidc-api]: https://docs.github.com/en/rest/actions/oidc
[gh-attest-howto]: https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations
[gh-req]: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks
[gh-codeowners]: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners
[gh-rulesets]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
[gh-releases]: https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
[gh-pages]: https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages
[gh-transfer]: https://docs.github.com/en/issues/tracking-your-work-with-issues/administering-issues/transferring-an-issue-to-another-repository
[gh-dependabot]: https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference
[gh-attest-cli]: https://cli.github.com/manual/gh_attestation_verify
[filter-repo]: https://github.com/newren/git-filter-repo/blob/main/README.md
[uv-workspaces]: https://docs.astral.sh/uv/concepts/projects/workspaces/
[cc-memory]: https://code.claude.com/docs/en/memory
