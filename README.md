# Shared GitHub Workflows

Reusable workflows and composite actions for my repositories.

Pin each reference to the commit SHA of a release tag, with the tag in a comment. The repositories that use these workflows require SHA pins, and Dependabot reads the comment to send update PRs.

## Reusable Workflows

### release-please.yml

Runs [release-please](https://github.com/googleapis/release-please) to create release PRs based on conventional commits.

```yaml
jobs:
  release-please:
    uses: georgeguimaraes/workflows/.github/workflows/release-please.yml@9a8f2cbe9c1e3b8872dbbafc1e2e5d2fc3b25c7a # v2.0.2
```

Expects `release-please-config.json` and `.release-please-manifest.json` in your repo.

### on-release-published.yml

Checks out a release tag and publishes the package to Hex.pm.

```yaml
jobs:
  hex-publish:
    uses: georgeguimaraes/workflows/.github/workflows/on-release-published.yml@9a8f2cbe9c1e3b8872dbbafc1e2e5d2fc3b25c7a # v2.0.2
    with:
      tag: v1.2.3            # required
      elixir-version: "1.18" # optional, default: 1.18
      otp-version: "27"      # optional, default: 27
      build-env: |           # optional, one KEY=VALUE per line
        CC=clang
        CXX=clang++
```

`mix hex.publish` builds the docs, so it compiles the package and its dependencies. `build-env` sets environment variables for that build, for example a compiler for a dependency with a NIF.

The job runs in the `hex` GitHub environment and gets an OIDC token. Hex exchanges this token for a short-lived publish token. Before the first release with this workflow, do these steps:

1. Open the package on hex.pm and go to Settings, Workload identities.
2. Add the repository, the calling workflow file (for example `release-please.yml`) and the environment `hex`.
3. Give the calling job the `id-token: write` permission.
4. Remove the `HEX_API_KEY` secret. A set key takes precedence over the workload identity.

A workload identity cannot publish the first release of a new package. Publish that release from your machine.

## Composite Actions

### elixir-setup

Sets up Elixir/OTP, restores dependency cache, and runs `mix deps.get`.

```yaml
- uses: georgeguimaraes/workflows/actions/elixir-setup@9a8f2cbe9c1e3b8872dbbafc1e2e5d2fc3b25c7a # v2.0.2
  with:
    otp-version: "27"      # optional, default: 27
    elixir-version: "1.18" # optional, default: 1.18
```

### hex-publish

Publishes an Elixir package to Hex.pm with a Hex workload identity. The job needs the `id-token: write` permission and an environment that the workload identity names.

```yaml
- uses: georgeguimaraes/workflows/actions/hex-publish@9a8f2cbe9c1e3b8872dbbafc1e2e5d2fc3b25c7a # v2.0.2
```

## Example: Elixir Release Workflow

release-please opens a release PR. When you merge it, release-please creates the release, and the next job publishes it to Hex.pm.

```yaml
name: Release Please

on:
  push:
    branches:
      - main

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    runs-on: ubuntu-latest
    outputs:
      release_created: ${{ steps.release.outputs.release_created }}
      tag_name: ${{ steps.release.outputs.tag_name }}
    steps:
      - uses: googleapis/release-please-action@45996ed1f6d02564a971a2fa1b5860e934307cf7 # v5.0.0
        id: release

  hex-publish:
    needs: release-please
    if: ${{ needs.release-please.outputs.release_created == 'true' }}
    uses: georgeguimaraes/workflows/.github/workflows/on-release-published.yml@9a8f2cbe9c1e3b8872dbbafc1e2e5d2fc3b25c7a # v2.0.2
    permissions:
      contents: read
      id-token: write
    with:
      tag: ${{ needs.release-please.outputs.tag_name }}
```
