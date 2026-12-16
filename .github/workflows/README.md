# 🔁 Reusable Workflows

> Reusable GitHub Workflows for cross-repository CI/CD automation.

## Table of Contents

- [Docker Build](#-docker-build)
- [Reusable Metrics](#-reusable-metrics)
- [Upstream Fork Sync](#-upstream-fork-sync)
- [zizmor](#-zizmor)

---

## 🐳 Docker Build

**File:** [`docker-build.yml`](docker-build.yml)

Multi-platform Docker image builds using native runners (AMD64 + ARM64 in parallel) with manifest merging. Includes SBOM generation and provenance attestations.

### Usage

```yaml
jobs:
  docker:
    uses: fulviofreitas/workflow-arsenal/.github/workflows/docker-build.yml@master
    with:
      image-name: ghcr.io/myorg/myimage
      push: true
    secrets:
      registry-password: ${{ secrets.GITHUB_TOKEN }}
```

### Inputs

| Input | Required | Default | Description |
|:------|:---------|:--------|:------------|
| `image-name` | **Yes** | — | Docker image name (e.g., `ghcr.io/org/repo`) |
| `context` | No | `.` | Docker build context |
| `dockerfile` | No | `Dockerfile` | Path to Dockerfile |
| `push` | No | `false` | Push image to registry |
| `registry` | No | `ghcr.io` | Container registry |
| `registry-username` | No | `""` | Registry username |
| `build-args` | No | `""` | Build arguments |
| `annotations` | No | `""` | Image annotations |
| `generate-sbom` | No | `true` | Generate SBOM |
| `generate-provenance` | No | `true` | Generate provenance attestation |

### Secrets

| Secret | Required | Description |
|:-------|:---------|:------------|
| `registry-password` | No | Registry password/token |

### Outputs

| Output | Description |
|:-------|:------------|
| `digest` | Image digest |
| `tags` | Image tags |

### How It Works

1. **Build** — AMD64 and ARM64 images built in parallel on native runners
2. **Merge** — Manifest list created combining both architectures, under a per-commit staging tag (`build-<sha>`) only
3. **Sign** — the manifest-list digest is signed with Cosign (keyless OIDC)
4. **Promote** — only after signing are the published tags (`latest`, semver, short-sha) pointed at the signed digest (`crane tag`, digest-verified). Tag watchers such as argocd-image-updater therefore never see an unsigned digest; if signing fails, no published tag moves
5. **Attest** — SBOM and provenance attestations generated and attached

---

## 📊 Reusable Metrics

**File:** [`reusable-metrics.yml`](reusable-metrics.yml)

Generate repository metrics SVGs using [lowlighter/metrics](https://github.com/lowlighter/metrics) and commit them to the repository for README display.

### Usage

```yaml
jobs:
  metrics:
    permissions:
      contents: read
    uses: fulviofreitas/workflow-arsenal/.github/workflows/reusable-metrics.yml@<sha> # vX.Y.Z
    with:
      repo: my-repo-name
      branch: metrics   # recommended; omit to keep committing to master
    secrets:
      RENOVATE_APP_ID: ${{ secrets.RENOVATE_APP_ID }}
      RENOVATE_APP_PRIVATE_KEY: ${{ secrets.RENOVATE_APP_PRIVATE_KEY }}
```

### Inputs

| Input | Required | Default | Description |
|:------|:---------|:--------|:------------|
| `repo` | **Yes** | — | Repository name (e.g., `eero-api`) |
| `branch` | No | `master` | Branch to commit metrics to. Created from the default branch if it does not exist (see below) |
| `filename` | No | `metrics.repository.svg` | Output filename |
| `template` | No | `repository` | Metrics template to use |
| `languages_limit` | No | `8` | Number of languages to show |
| `include_stargazers` | No | `true` | Include the total stargazers chart (full history since the repo was created). Set `false` for repos with no stars |
| `include_followup` | No | `true` | Include follow-up issues/PRs section |
| `include_contributors` | No | `true` | Include contributors section. Bots (`ff-renovate[bot]`, `dependabot[bot]`, `github-actions[bot]`, `semantic-release-bot`) are excluded |

### Committing to a dedicated `metrics` branch

The card is regenerated daily. Committed to the default branch, those commits
fill its history, and the card counts them in its own activity squares. Pass
`branch: metrics` to commit the card to a separate branch instead:

- If the branch does not exist, the workflow creates it from the head of the
  default branch, with the App token. An existing branch is never reset,
  overwritten or force-pushed; each run adds one commit on top of it.
- The README on the default branch can no longer use a relative link, because
  the file is not on that branch. Link the raw file on the `metrics` branch:

  ```markdown
  ![Repository Metrics](https://raw.githubusercontent.com/<owner>/<repo>/metrics/metrics.repository.svg)
  ```

  The URL serves the SVG as `image/svg+xml` and is cached for up to five
  minutes, so a new card can take that long to appear.

The default stays `master`, so callers that do not set `branch` (or set it to
their default branch) keep committing where they do today.

### Secrets

Requires `RENOVATE_APP_ID` and `RENOVATE_APP_PRIVATE_KEY`. The App needs
`Contents: read and write` (commit the card, create the branch) and read
access to issues and pull requests.

### Generated Metrics

- Header: creation date, deployments, disk usage, environments, and one
  activity square per day for commits on the default branch (last 14 days)
- Issues and pull requests status (open, closed, merged, drafts)
- Most used languages
- Total stargazers over time, since the repo was created
- Contributors of the default branch, without bots

Repository traffic is not shown: the `traffic` plugin needs the App to have
`Administration: read`, so it is not enabled.

---

## 🔁 Upstream Fork Sync

**File:** [`upstream-fork-sync.yml`](upstream-fork-sync.yml)

For repositories that are forks: detects when the upstream branch has
advanced past the merge-base and opens a PR with a `--no-ff` merge commit
so the diff is reviewable. Re-runs update the same PR.

### Usage

```yaml
on:
  schedule:
    - cron: "37 6 * * *"
  workflow_dispatch:

jobs:
  sync:
    uses: fulviofreitas/workflow-arsenal/.github/workflows/upstream-fork-sync.yml@master
    with:
      upstream-repo: CoderLuii/HolyClaude
      upstream-branch: master
      fork-base-branch: master
      pr-labels: "upstream-sync,automated"
      pr-assignees: fulviofreitas
    secrets: inherit
```

### Inputs

| Input | Required | Default | Description |
|:------|:---------|:--------|:------------|
| `upstream-repo` | **Yes** | — | `owner/repo` of upstream |
| `upstream-branch` | No | `master` | Branch on upstream |
| `fork-base-branch` | No | `master` | Branch to PR into |
| `pr-labels` | No | `upstream-sync,automated` | Labels |
| `pr-assignees` | No | `""` | Assignees |

---

## 🌈 zizmor

**File:** [`zizmor.yml`](zizmor.yml)

Static security audit of the calling repo's own workflows and composite actions with [zizmor](https://docs.zizmor.sh): template/script injection, dangerous triggers (`pull_request_target`, `workflow_run`), credential persistence, unpinned actions, over-broad permissions and GitHub App tokens.

### Usage — public repo (findings to the Security tab)

```yaml
jobs:
  zizmor:
    permissions:
      contents: read
      security-events: write
      actions: read
    uses: fulviofreitas/workflow-arsenal/.github/workflows/zizmor.yml@master
    with:
      advanced-security: true
```

### Usage — private repo without GHAS (findings in the log)

```yaml
jobs:
  zizmor:
    permissions:
      contents: read
    uses: fulviofreitas/workflow-arsenal/.github/workflows/zizmor.yml@master
    with:
      fail-on-findings: false   # report-only until the backlog is clean, then drop this line
```

### Inputs

| Input | Required | Default | Description |
|:------|:---------|:--------|:------------|
| `advanced-security` | No | `false` | Upload SARIF to code scanning. Free on public repos; private repos need GHAS. Never fails the job. |
| `fail-on-findings` | No | `true` | Fail on findings at/above the thresholds. Ignored when `advanced-security` is `true`. |
| `min-severity` | No | `medium` | `unknown`, `informational`, `low`, `medium`, `high` |
| `min-confidence` | No | `medium` | `unknown`, `low`, `medium`, `high` |
| `persona` | No | `regular` | `regular`, `pedantic`, `auditor` |
| `config` | No | `""` | Path to a `zizmor.yml` (rule ignores, pinning policy). Empty uses zizmor's own discovery. |

### Notes

- The caller job must grant the permissions shown — a called workflow can never exceed its caller's token. `security-events: write` and `actions: read` are only used with `advanced-security: true`.
- Suppress a reviewed false positive inline with `# zizmor: ignore[<audit>]` on the flagged line, with a short justification.
