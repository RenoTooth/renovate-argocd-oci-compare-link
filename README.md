# Wrong compare link for host-qualified package names

Minimal reproduction for Renovate: the "Compare Source" link ignores chart-prefixed tags when the package name includes a registry host.

## Setup

[`application.yaml`](application.yaml) is an Argo CD `Application` that uses an OCI Helm chart.
The `argocd` manager names this dependency by its full registry path: `ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set`.

The source repository, [`actions/actions-runner-controller`](https://github.com/actions/actions-runner-controller), has two sets of tags with the same version numbers:

- `gha-runner-scale-set-0.9.x` for this chart
- `v0.9.x` for an older, unrelated release line

## Current behavior

In the update PR from `0.9.1` to `0.9.3`, the release notes come from the correct `gha-runner-scale-set-0.9.x` releases, but the "Compare Source" links use the unrelated tags:

- <https://github.com/actions/actions-runner-controller/compare/v0.9.1...v0.9.2>
- <https://github.com/actions/actions-runner-controller/compare/v0.9.2...v0.9.3>

## Expected behavior

The "Compare Source" links use the chart's own tags, like the release notes do:

- <https://github.com/actions/actions-runner-controller/compare/gha-runner-scale-set-0.9.1...gha-runner-scale-set-0.9.2>
- <https://github.com/actions/actions-runner-controller/compare/gha-runner-scale-set-0.9.2...gha-runner-scale-set-0.9.3>

## Cause

[renovatebot/renovate#45176](https://github.com/renovatebot/renovate/pull/45176) made release notes matching strip the registry host from the package name.
The tag lookup for compare links (`findTagOfRelease`) still matches the full name only.
