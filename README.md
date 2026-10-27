# InDieTasten/.github

Shared GitHub Actions of InDieTasten's self-hosted projects, so every repository builds, previews and deploys the same
way. Public on purpose: public and private repositories both call it. No secrets in here.

| | |
|---|---|
| [`image.yml`](.github/workflows/image.yml) | reusable: build on PRs (the check); on the default branch push `ghcr.io/indietasten/<image>:sha-<short>` + `:edge` and redeploy the lab stack, result in the run and the `production` deployment |
| [`preview.yml`](.github/workflows/preview.yml) | reusable: PR preview at `https://<name>-pr-<N>.dev.indietasten.net`, removed when the PR closes |
| [`deploy`](deploy/action.yml) | composite action behind `image.yml`'s deploy job: the lab's deploy endpoint, fails unless the new digest runs healthy |

A merge to the default branch is a deploy: there are no release PRs, version bumps or tag-bump PRs in the lab. PRs
merge themselves once their required checks pass (`gh pr merge --auto --squash`).

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
  pull_request:
permissions: { contents: read, packages: write, id-token: write }
jobs:
  image:
    uses: InDieTasten/.github/.github/workflows/image.yml@main
    with:
      image: <image>          # ghcr.io/indietasten/<image>
      stack: <lab stack>      # omit for images nothing deploys directly
      url: https://<app>.indietasten.net
```

```yaml
# .github/workflows/pr-preview.yaml
name: PR preview
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
permissions: { contents: read, packages: write, id-token: write, pull-requests: write, deployments: write }
jobs:
  preview:
    uses: InDieTasten/.github/.github/workflows/preview.yml@main
    with:
      image: <image>
```

The lab side (stack on `:edge` with `auto_update`, the repository's line in `DEPLOY_STACKS`, branch ruleset with
required checks) is described in InDieTasten/lab `stacks/README.md` and `hosts/github-rulesets.sh`.
