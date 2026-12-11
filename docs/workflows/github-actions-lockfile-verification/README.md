# GitHub Actions Lockfile Verification

> [!WARNING]
> This workflow is experimental and only works with public repositories
>
> See [private and internal actions](https://github.com/github/gh-actions-lock/blob/main/verify/README.md#private-and-internal-actions).

Runs [github/gh-actions-lock@verify](https://github.com/github/gh-actions-lock/tree/main/verify)

## Usage

```yaml
---
name: GitHub Actions Lockfile Verification

on:
  pull_request:
    branches:
      - main

permissions: {}

jobs:
  github-actions-lockfile-verification:
    name: GitHub Actions Lockfile Verification
    permissions:
      contents: read
    uses: ministryofjustice/actions/.github/workflows/github-actions-lockfile-verification.yml@<commit SHA> # <version>
```
