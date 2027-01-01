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

See [pull request #1](https://github.com/RenoTooth/renovate-argocd-oci-compare-link/pull/1).

For a comparison of `main` and the fix with empty caches, see [RenoToothLab/renovate-argocd-oci-compare-link](https://github.com/RenoToothLab/renovate-argocd-oci-compare-link).

### Some links may look correct

On the hosted app, a run can show a mix of wrong and correct links.
Renovate caches each compare link for 55 minutes by source URL, `packageName` and version pair, without `depName`.
The likely cause of the mix is that another repository cached the link for the same chart with a short `depName`, for example through the `helmv3` manager.
With an empty cache, both links are wrong.

## Expected behavior

The "Compare Source" links use the chart's own tags, like the release notes do:

- <https://github.com/actions/actions-runner-controller/compare/gha-runner-scale-set-0.9.1...gha-runner-scale-set-0.9.2>
- <https://github.com/actions/actions-runner-controller/compare/gha-runner-scale-set-0.9.2...gha-runner-scale-set-0.9.3>

## Cause

[renovatebot/renovate#45176](https://github.com/renovatebot/renovate/pull/45176) made release notes matching strip the registry host from the package name.
The tag lookup for compare links (`findTagOfRelease`) still matches the full name only.
