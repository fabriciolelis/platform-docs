# Formula Insights architecture

This diagram shows the platform as it runs today: the local k3d environment
reconciled by Argo CD, the delivery path that feeds it, and the
publication of the public site. It is drawn from the source of
`formula-insights-api` at commit `d37c22d`, `platform-gitops` at commit
`de1469c` and `platform-infrastructure` at commit `c23d073`.

![Formula Insights architecture: CI publishes an immutable image to GHCR, a reviewed pull request in platform-gitops promotes it, Argo CD runs the migration hook and syncs the API and the daily importer in the k3d cluster, and four times a day a publication workflow renders the public site, assumes an AWS role through OIDC, uploads the site to a private S3 bucket and invalidates CloudFront, which serves it to portfolio visitors; GitHub Pages holds only a page that links to the site](formula-insights-architecture.svg)

Two scheduled paths use the same image:

- **Local environment.** The API checks workflow publishes an image tagged
  with its commit SHA only after tests and scans pass. A reviewed pull request
  in `platform-gitops` pins that SHA in the local overlay. Argo CD applies the
  migration Job as a PreSync hook, then syncs the API and the importer CronJob,
  which imports the current season from Jolpica at 06:00 UTC
  ([ADR-006](../adr/ADR-006.md), [ADR-007](../adr/ADR-007.md),
  [ADR-008](../adr/ADR-008.md)).
- **Public site.** Four times a day the publication workflow takes the image
  the local overlay pins, restores the historical data dump into a throwaway
  PostgreSQL, imports the current season, and renders the site. A job that
  assumes an AWS role through OIDC uploads it to an S3 bucket behind
  CloudFront. A failure stops before deployment, so the previous site stays
  online ([ADR-010](../adr/ADR-010.md), [ADR-011](../adr/ADR-011.md)). The
  old GitHub Pages address shows only a link to the site.

Prometheus scrapes the API's `/metrics`, probes `/ready` through the blackbox
exporter, and reads the import Jobs' state from kube-state-metrics
([ADR-009](../adr/ADR-009.md)).

`platform-infrastructure` holds the Terraform for the state backend, the
budget and the public site's bucket, distribution and publication role.

## Editing the diagram

The image is generated with [Archify](https://archify.si)
([source](https://github.com/tt-a1i/archify), v3.5.0) from
[`formula-insights-architecture.archify.json`](formula-insights-architecture.archify.json).
Edit the JSON, then render and export it again; every source reference in
the JSON is checked against the pinned `formula-insights-api` commit. Archify
checks one repository per diagram, so check what the JSON says about
`platform-gitops` and `platform-infrastructure` by hand. The export needs
Chrome or Chromium and does not overwrite a file, so remove the old SVG first:

```sh
node <archify>/bin/archify.mjs finalize architecture \
  formula-insights-architecture.archify.json formula-insights-architecture.html \
  --repo-root <path-to>/formula-insights-api --quality showcase
rm formula-insights-architecture.svg
node <archify>/bin/export-svg.mjs \
  formula-insights-architecture.html formula-insights-architecture.svg auto
```

Commit the JSON and the SVG; the HTML and receipts are build output.

## Repository ownership

| Area | Repository |
| --- | --- |
| API, importer, database model, image build, site publication | `formula-insights-api` |
| Kubernetes desired state and approved image versions | `platform-gitops` |
| Terraform-managed foundations | `platform-infrastructure` |
| Decisions, SLOs, diagrams, runbooks, reviews | `platform-docs` |
