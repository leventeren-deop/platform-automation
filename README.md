# platform-automation

Centralized, reusable GitHub Actions workflows — the CI/CD backbone for
Worldwidechainstores (WCS) application repositories. Instead of each app repo
copying and maintaining its own pipeline, they all call this single source of
truth.

## Architecture — two-tier reusable pattern

```
reusable-ant.yml / reusable-docker.yml / reusable-package.yml   ← Generic core (org-agnostic)
        ↑ called by
wcs-java-ci.yml / wcs-container-ci.yml / wcs-package-ci.yml      ← WCS-opinionated wrapper
        ↑ called by
app-repo/.github/workflows/ci.yml                               ← ~20 lines: image name / paths only
```

- **Generic core** — contains no WCS-specific defaults; runs the
  build/test/publish/containerize steps. Any other team or org can use it
  directly.
- **WCS wrapper** — pins WCS conventions (runner, JDK, Ant target, registry,
  chart) in one place. When a convention changes, only this file is updated;
  every app repo inherits the change automatically on its next run.
- **Application repo** — supplies only its own image name / project paths.

## Why this exists

The flagship consumer, [`csnx`](https://github.com/Worldwidechainstores/csnx),
is a Java (GWT) application built with **Apache Ant + Ivy**, containerized with
**Docker** (`.infra/docker/*.dockerfile`) and deployed with **Helm** to
Kubernetes (`.infra/k8s/csnx`). It is migrating off GitLab CI. These workflows
reproduce that build → containerize → deploy flow on GitHub Actions.

## Workflows

| File | Role | Runner |
| --- | --- | --- |
| `reusable-ant.yml` | Generic core — Apache Ant (Java) build | configurable |
| `reusable-docker.yml` | Generic core — build & push a container image | configurable |
| `reusable-package.yml` | Generic core — publish files as-is (no build) | configurable |
| `wcs-java-ci.yml` | WCS wrapper — Ant/Java build | ubuntu-latest |
| `wcs-container-ci.yml` | WCS wrapper — build & push image to GHCR | ubuntu-latest |
| `wcs-package-ci.yml` | WCS wrapper — publish as-is | ubuntu-latest |
| `deploy.yml` | Model-agnostic CD — download artifact + run deploy command | configurable |
| `wcs-helm-deploy.yml` | WCS wrapper — `helm upgrade --install` to Kubernetes | configurable |

## Quick start

Copy the matching caller file under `examples/` into your app repo. It is a thin
*caller*: its only job is to `uses:` (call) the central WCS wrappers — you do not
copy the reusable cores or wrappers themselves, you reference them.

- csnx (Java + container) → [examples/csnx-repo-ci.yml](examples/csnx-repo-ci.yml)
- csnx deploy (Helm) → [examples/csnx-repo-cd.yml](examples/csnx-repo-cd.yml)
- Generic Java/Ant → [examples/java-ant-repo.yml](examples/java-ant-repo.yml)

Detailed steps: [docs/getting-started.md](docs/getting-started.md).
Full input reference: [docs/workflows.md](docs/workflows.md).

## Security

- Third-party actions are **pinned to a commit SHA** with a version comment.
  Dependabot ([.github/dependabot.yml](.github/dependabot.yml)) bumps them weekly
  (patch/minor only; majors are reviewed manually).
- Path and free-form inputs are passed to shell steps via environment variables,
  never interpolated directly into `run:` scripts, to close the script-injection
  surface. `*-args` / `set-values` inputs are a trust boundary — only pass
  trusted values.
- Cluster credentials are supplied as a `kubeconfig` **secret** and scoped to a
  GitHub Environment for approval gates.

## Versioning

Application repos pin the stable `@v1` tag:

```yaml
uses: leventeren-deop/platform-automation/.github/workflows/wcs-java-ci.yml@v1
```

- `@v1` — stable, backward-compatible. Application repos use this.
- `@main` — for platform-automation development only.
- Backward-incompatible changes are released as `@v2`.

To cut `@v1`, tag this repo and move the `v1` tag forward on each compatible
release:

```bash
git tag -fa v1 -m "platform-automation v1" && git push -f origin v1
```
