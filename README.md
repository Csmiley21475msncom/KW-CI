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
| `stage-templates` | `false` | Copies `*.cs.template` to `*.cs` before building, for projects whose real file is gitignored. The staged file is the committed placeholder — never a real secret, and enough only to prove the project compiles. **Cannot be combined with `publish`.** |
| `publish` | `false` | On a **tag** push, publish and attach the binaries to a GitHub Release. Ordinary pushes still only build and test. |
| `publish-projects` | *(none)* | Glob of the project(s) to publish. **Required** when `publish` is true — deliberately not defaulted, so a tag cannot silently ship the wrong executable. |
| `publish-runs-on` | *(same as `runs-on`)* | Runner for the publish job. Set to `windows-latest` when a repo builds happily on Linux but the thing you ship is a Windows `.exe` — the apphost is produced for the runner's OS, so publishing on Linux yields no `.exe` at all. |
| `publish-runtime` | *(runner default)* | RID to publish for, e.g. `win-x64`. Set here rather than in the csproj so build and test stay runtime-agnostic and keep running on the cheap Linux runner. |
| `publish-self-contained` | `false` | Ship the .NET runtime inside the output, so the target machine needs nothing installed. Requires `publish-runtime`. Costs roughly 70–90 MB. |

## Publishing

The point is that what ships came from a clean checkout and a known SDK, not from whatever was on
a developer machine. Tag the commit and the Release appears:

```yaml
on:
  push:
    branches: [main]
    tags: ['v*']          # tags trigger the publish job
  pull_request:
    branches: [main]

permissions:
  contents: write         # required for the Release; the caller must grant it

jobs:
  build:
    uses: Csmiley21475msncom/KW-CI/.github/workflows/dotnet.yml@main
    with:
      runs-on: windows-latest
      dotnet-version: '8.0.x'
      publish: true
      publish-projects: 'MyApp.csproj'
```

**Releases, not artifacts** — a self-contained single-file exe is around 90 MB, and the Actions
artifact quota is shared across every repo. A Release asset is permanent, versioned, and outside
that quota. Each published project is zipped, because a single-file build still leaves loose
runtime files beside the exe.

### The publish interlock

**A repo using `stage-templates` cannot publish.** The job fails with an explanation rather than
producing a binary. Those projects only compile because a placeholder secret was staged in place of
a gitignored real one, so the executable would carry a fake value while looking identical to a real
build — licences minted against it would not validate, and a forged one might. Builds that embed a
real secret are a deliberate act on a machine that holds it, never a CI by-product.

## Notes

- **No artifact upload.** The account's artifact storage quota is shared and currently full, and a
  storage problem should never red a build. Test output goes to the console log instead.
- **Required status checks are not available** on private repos on this plan, so a red build
  reports but does not block the merge button. Moving a repo into an organisation on a paid plan is
  what would change that.
