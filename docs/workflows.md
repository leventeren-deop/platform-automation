# Workflows reference

Input reference for each reusable workflow. Application repos normally call the
`wcs-*` wrappers; the generic cores are used directly only when you need to
deviate from WCS conventions.

---

## wcs-java-ci.yml

WCS-opinionated Ant/Java wrapper. Calls the `reusable-ant.yml` core.

**Pinned WCS defaults:** ubuntu-latest · JDK 8 (temurin) · target `war` ·
`-Dpropertyfile=docker.properties` · artifact `drop` from `deploys/`.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `ant-target` | | `war` | Ant target to build the project. |
| `ant-test-target` | | `''` | Ant test target. Empty = tests skipped. |
| `build-file` | | `build.xml` | Ant build file. |
| `property-file` | | `docker.properties` | `-Dpropertyfile` value. Empty = none. |
| `java-version` | | `8` | JDK major version. |
| `runs-on` | | `ubuntu-latest` | Runner. |
| `artifact-path` | | `deploys` | Path uploaded as the artifact. |
| `artifact-name` | | `drop` | Name of the uploaded artifact. |

---

## wcs-container-ci.yml

WCS-opinionated container wrapper. Calls the `reusable-docker.yml` core. Pushes
to GHCR using the built-in `GITHUB_TOKEN` (needs `packages: write`, already set).

**Pinned WCS defaults:** ghcr.io · `.infra/docker/runtime.dockerfile` ·
tags = branch/tag slug + `sha-<short>` + `latest` (default branch).

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `image-name` | ✔ | — | Image name without tag (e.g. `ghcr.io/worldwidechainstores/csnx`). |
| `tags` | | `''` | Explicit tag list (newline/comma). Empty = auto. |
| `dockerfile` | | `.infra/docker/runtime.dockerfile` | Dockerfile path. |
| `context` | | `.` | Build context. |
| `build-args` | | `''` | Newline-separated `KEY=value` build args. |
| `artifact-name` | | `''` | CI artifact to download into the context first (e.g. `drop`). |
| `artifact-path` | | `deploys` | Where (relative to context) the artifact lands. |
| `artifact-run-id` | | `''` | Run id that produced the artifact. Empty = current run. |
| `registry` | | `ghcr.io` | Registry host. |
| `push` | | `true` | Push the built image. |
| `runs-on` | | `ubuntu-latest` | Runner. |

Secrets are wired automatically by the wrapper (`registry-username` = actor,
`registry-password` = `GITHUB_TOKEN`); call with `secrets: inherit`.

---

## wcs-package-ci.yml

WCS-opinionated publish-as-is wrapper. Calls the `reusable-package.yml` core.
For apps that are **not** compiled in CI (static content or prebuilt binaries).

**Pinned WCS defaults:** ubuntu-latest · artifact `drop`.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `source-path` | | `'.'` | Path to publish. Defaults to the repo root. |
| `runs-on` | | `ubuntu-latest` | Runner. |
| `artifact-name` | | `drop` | Name of the uploaded artifact. |

---

## wcs-helm-deploy.yml

WCS-opinionated Helm/Kubernetes CD wrapper. Runs `helm upgrade --install`,
setting the image tag on a chart. Mirrors the csnx deploy model.

**Pinned WCS defaults:** chart `.infra/k8s/csnx` · values
`.infra/k8s/csnx/values.yaml` · `--set image.tag=<image-tag>` · `--wait`.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `release-name` | ✔ | — | Helm release name. |
| `chart-path` | | `.infra/k8s/csnx` | Path to the Helm chart. |
| `values-file` | | `.infra/k8s/csnx/values.yaml` | Values file (`-f`). Empty = chart defaults. |
| `namespace` | | `default` | Target namespace. |
| `create-namespace` | | `true` | Pass `--create-namespace`. |
| `image-tag` | | `${{ github.sha }}` | Value for `--set <image-tag-key>`. |
| `image-tag-key` | | `image.tag` | Chart value key holding the image tag. |
| `set-values` | | `''` | Extra `--set` overrides, comma-separated. |
| `wait` | | `true` | Pass `--wait`. |
| `timeout` | | `10m` | Helm `--timeout`. |
| `helm-version` | | `v3.16.2` | Helm version to install. |
| `environment` | | `''` | GitHub Environment (approval/secret scope). |
| `runs-on` | | `ubuntu-latest` | Runner (self-hosted for private clusters). |

**Secret:** `kubeconfig` (required) — kubeconfig file contents for the target
cluster.

---

## reusable-ant.yml

Generic Ant (Java) core (org-agnostic). Steps: checkout → setup-java →
Ivy cache → ant build → ant test → upload artifact.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `ant-target` | | `war` | Ant build target. |
| `ant-test-target` | | `''` | Ant test target; skipped if empty. |
| `build-file` | | `build.xml` | Ant build file. |
| `property-file` | | `''` | `-Dpropertyfile` value. Empty = none. |
| `ant-args` | | `''` | Extra args appended to every `ant` call. |
| `java-version` | | `8` | JDK major version. |
| `java-distribution` | | `temurin` | JDK distribution. |
| `runs-on` | | `ubuntu-latest` | Runner. |
| `artifact-path` | | `deploys` | Path uploaded as the artifact. |
| `artifact-name` | | `drop` | Artifact name. |
| `test-results-path` | | `''` | JUnit XML path to upload. Empty = none. |
| `test-results-artifact-name` | | `test-results` | Test-results artifact name. |
| `artifact-if-no-files-found` | | `error` | `warn` \| `error` \| `ignore`. |

---

## reusable-docker.yml

Generic container build & push core (org-agnostic). Steps: checkout →
(optional) download artifact → buildx → login → compute tags → build & push.
Uses GitHub Actions layer cache (`type=gha`).

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `image-name` | ✔ | — | Image name without tag. |
| `tags` | | `''` | Explicit tag list. Empty = auto (slug + `sha-<short>` + `latest`). |
| `dockerfile` | | `Dockerfile` | Dockerfile path. |
| `context` | | `.` | Build context. |
| `build-args` | | `''` | Newline-separated build args. |
| `target` | | `''` | Target build stage. |
| `artifact-name` | | `''` | CI artifact to download into the context. Empty = none. |
| `artifact-path` | | `.` | Where (relative to context) the artifact lands. |
| `artifact-run-id` | | `''` | Run id that produced the artifact. Empty = current run. |
| `registry` | | `ghcr.io` | Registry host. |
| `push` | | `true` | Push the image. |
| `runs-on` | | `ubuntu-latest` | Runner. |

**Secrets:** `registry-username`, `registry-password` (omit when `push: false`).

---

## reusable-package.yml

Generic publish-as-is core (org-agnostic). Steps: checkout → upload artifact.
Publishes a path's contents as an artifact without building. The `.git` and
`.github` directories are always excluded.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `source-path` | | `'.'` | Path whose contents are uploaded. Defaults to the repo root. |
| `runs-on` | | `ubuntu-latest` | Runner. |
| `artifact-name` | | `drop` | Artifact name. |
| `artifact-if-no-files-found` | | `error` | `warn` \| `error` \| `ignore`. |

---

## deploy.yml

Model-agnostic CD. Optionally downloads an artifact and runs the
consumer-provided deploy command. It does not prescribe the deploy target or
mechanism. For Helm/Kubernetes, prefer `wcs-helm-deploy.yml`.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `deploy-command` | ✔ | — | The deploy command to run. Artifact (if any) is at `$ARTIFACT_PATH`. |
| `artifact-name` | | `''` | Artifact to download first. Empty = none. |
| `environment` | | `''` | GitHub Environment (approval/secret scope). |
| `runs-on` | | `ubuntu-latest` | Runner. |
| `artifact-path` | | `artifact` | Directory the artifact is downloaded into. |
| `artifact-run-id` | | `''` | Run id that produced the artifact. Empty = current run. |
| `checkout` | | `true` | Whether to check out the repo. |

### Example cd.yml (Helm)

```yaml
name: CD
on:
  workflow_run:
    workflows: [CI]
    types: [completed]
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, review]

jobs:
  deploy:
    if: ${{ github.event.workflow_run.conclusion == 'success' || github.event_name == 'workflow_dispatch' }}
    uses: leventeren-deop/platform-automation/.github/workflows/wcs-helm-deploy.yml@v1
    with:
      release-name: ${{ inputs.environment || 'staging' }}
      namespace: ${{ inputs.environment || 'staging' }}
      environment: ${{ inputs.environment || 'staging' }}
      image-tag: ${{ github.ref_name }}
    secrets:
      kubeconfig: ${{ secrets.KUBECONFIG }}
```
