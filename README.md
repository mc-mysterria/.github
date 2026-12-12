# mc-mysterria/.github

Shared GitHub Actions workflows for Mysterria plugin repositories.

`plugin-release.yml` builds a plugin (Gradle or Maven), publishes the jar as a GitHub
release tagged `build-<n>` on every push to the default branch, keeps the newest 15
build releases, and notifies `mysterria-jars`, which installs new builds on the
servers configured for it. A plugin repo uses it with:

```yaml
name: Release
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: write
jobs:
  release:
    uses: mc-mysterria/.github/.github/workflows/plugin-release.yml@main
    secrets: inherit
```
