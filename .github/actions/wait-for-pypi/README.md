# ⏳ Wait for PyPI

Wait for a package version to become available on PyPI. Useful after publishing when downstream workflows need the package to be indexed.

## Usage

```yaml
- uses: fulviofreitas/workflow-arsenal/.github/actions/wait-for-pypi@master
  with:
    package: "my-package"
    version: "1.2.3"
```

## Inputs

| Input | Required | Default | Description |
|:------|:---------|:--------|:------------|
| `package` | **Yes** | — | Package name on PyPI |
| `version` | **Yes** | — | Version to wait for |
| `max-attempts` | No | `20` | Maximum polling attempts |
| `wait-seconds` | No | `15` | Seconds between attempts |
| `fail-on-timeout` | No | `false` | Fail if timeout is reached |

## Outputs

| Output | Description |
|:-------|:------------|
| `available` | Whether the package version is available on PyPI |

## Behavior

- Polls the PyPI JSON API (`https://pypi.org/pypi/<package>/json`) every `wait-seconds`
- Default timeout: 20 attempts x 15s = 5 minutes
- When `fail-on-timeout` is `false`, the step succeeds even on timeout (useful for Renovate triggers)

## Input validation

`package` and `version` are often taken from a `repository_dispatch` payload, so every input is
passed to the script through `env:` and validated before use. The step fails with an `::error::`
annotation (without echoing the rejected value) when an input does not match:

| Input | Accepted pattern |
|:------|:-----------------|
| `package` | PyPI project name: `^[A-Za-z0-9]([A-Za-z0-9._-]*[A-Za-z0-9])?$` |
| `version` | PEP 440 public version: `^[0-9]+(\.[0-9]+)*((a\|b\|rc)[0-9]+)?(\.post[0-9]+)?(\.dev[0-9]+)?$` (e.g. `1.2.3`, `2.0.0rc1`, `1.2.3.post1`) |
| `max-attempts`, `wait-seconds` | Positive integer |
| `fail-on-timeout` | `true` or `false` |

Pass the version without a `v` prefix, as it appears on PyPI. Epochs (`1!2.0`) and local
versions (`+local`) are not accepted; PyPI does not serve local versions.
