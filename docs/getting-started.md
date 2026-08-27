# Getting started

This guide explains how to connect a Worldwidechainstores (WCS) application
repository to the central CI/CD pipeline.

## 1. Identify the application type

| Type | Signs | Wrapper to use |
| --- | --- | --- |
| Java (Ant) | `build.xml` / `ivy.xml`, built with `ant` | `wcs-java-ci.yml` |
| Container image | A `Dockerfile` / `.infra/docker/*.dockerfile` | `wcs-container-ci.yml` |
| Ship-as-is | Static content / prebuilt binaries (no build) | `wcs-package-ci.yml` |

Most WCS Java apps (like `csnx`) use **both** `wcs-java-ci.yml` (build the WAR)
and `wcs-container-ci.yml` (bake the WAR into a runtime image).

## 2. Add the CI file

Copy the appropriate starter file under `examples/` to your repo's
`.github/workflows/ci.yml` path.

### Java + container (csnx pattern)

```yaml
name: CI
on:
  push:
    branches: [all_dev]
  pull_request:
    branches: [all_dev]
  workflow_dispatch:

jobs:
  build:
    uses: leventeren-deop/platform-automation/.github/workflows/wcs-java-ci.yml@v1
  image:
    needs: build
    uses: leventeren-deop/platform-automation/.github/workflows/wcs-container-ci.yml@v1
    with:
      image-name: ghcr.io/worldwidechainstores/csnx
      artifact-name: drop
    secrets: inherit
```

- `wcs-java-ci.yml` runs `ant -Dpropertyfile=docker.properties war` (JDK 8) and
  uploads the `deploys/` output as the `drop` artifact.
- `wcs-container-ci.yml` downloads `drop` into `deploys/`, builds
  `.infra/docker/runtime.dockerfile`, and pushes to GHCR.

## 3. Adapt to your repo

- Change `image-name` to your app's image path under `ghcr.io/worldwidechainstores/`.
- If your Ant target or property file differs, pass `ant-target` /
  `property-file` to `wcs-java-ci.yml`.
- To run tests, set `ant-test-target` (e.g. `runAllTests`).
- Adjust the `on.push` / `on.pull_request` branch lists to match your repo's flow
  (csnx's default branch is `all_dev`).

## 4. Add deploy (CD) — optional

To deploy after CI succeeds, create `.github/workflows/cd.yml` and call
`wcs-helm-deploy.yml`. See [examples/csnx-repo-cd.yml](../examples/csnx-repo-cd.yml)
and [workflows.md](workflows.md#wcs-helm-deployyml).

You will need, in the app repo:

1. A **GitHub Environment** per target (e.g. `staging`) with required reviewers.
2. A **`KUBECONFIG` secret** scoped to that Environment, authenticating to the
   target cluster/namespace.

## 5. Verify

- Open a PR or trigger via `workflow_dispatch`.
- In the Actions tab, confirm the `build` job passes and uploads `drop`, then the
  `image` job pushes to GHCR (see the repo's Packages tab).

## FAQ

**Can I change the JDK version?** Yes, pass `java-version` to `wcs-java-ci.yml` —
but the WCS default is `8` (csnx's build image is JDK 8); check with the platform
team before deviating.

**Where do images go?** `ghcr.io/worldwidechainstores/<app>`. The default
`GITHUB_TOKEN` (with `packages: write`) authenticates the push — no extra secret
needed.

**My cluster is private.** Set `runs-on` on `wcs-helm-deploy.yml` to a
self-hosted runner label with cluster access.
