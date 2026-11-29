# KW-CI

Shared GitHub Actions workflows. One engine here, a small caller in each repo — so adding a repo to
CI is a caller file and no new logic, and the build steps cannot drift between repos the way a dozen
copy-pasted workflows would.

## Why this repo is public, and what that means for its contents

A private repository on a free plan cannot be called by `workflow_call` from another repository, so
this one is public while everything it builds stays private.

**Nothing identifying goes in this repo.** No customer or site names, no device inventories, no
pricing, no credentials, no repository names — only generic build steps. Anything specific to a
repo belongs in that repo's own caller file, which is private. Treat an edit here as publishing.

## Using it

Add `.github/workflows/build.yml` to the repo:

```yaml
name: Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    uses: Csmiley21475msncom/KW-CI/.github/workflows/dotnet.yml@main
    with:
      runs-on: windows-latest
      dotnet-version: '8.0.x'
      run-tests: true
```

## Inputs

| Input | Default | Notes |
|---|---|---|
| `runs-on` | `windows-latest` | **Required for any `-windows` TFM**, which is most of the estate. Use `ubuntu-latest` only where every project is plain `net8.0` — it is cheaper and faster. |
| `dotnet-version` | `8.0.x` | The estate spans 8, 9 and 10. Multi-line for several SDKs. |
| `configuration` | `Release` | Build what would ship, not Debug. |
| `projects` | *(all)* | Glob. Empty discovers every `.csproj`. No KW repo has a `.sln`. |
| `run-tests` | `true` | Harmless when a repo has none — the step says so and exits 0. |
| `warnaserror` | `false` | Off by default so onboarding a repo does not red it on day one. Turn on per repo once that repo builds clean. |
| `stage-templates` | `false` | Copies `*.cs.template` to `*.cs` before building, for projects whose real file is gitignored. The staged file is the committed placeholder — never a real secret, and enough only to prove the project compiles. |

## Notes

- **No artifact upload.** The account's artifact storage quota is shared and currently full, and a
  storage problem should never red a build. Test output goes to the console log instead.
- **Required status checks are not available** on private repos on this plan, so a red build
  reports but does not block the merge button. Moving a repo into an organisation on a paid plan is
  what would change that.
