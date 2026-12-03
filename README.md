# sequeless-template

## What it is

This repo is a GitHub template repository. Each new Sequeless repo starts as a copy of it.

The template gives a new repo these parts:

- A Maven wrapper, a Makefile and a devcontainer with JDK 25.
- Makefile targets: `make verify`, `make fmt` and `make new-adr`.
- A parent POM from `sequeless-build`.
- Workflows for CI, CodeQL, release and the PR title check.
- A template smoke test. The init script deletes it from new repos.
- release-please in manifest mode, with per-module versions.
- A `BoundaryRulesTest` that checks the module layers: api, spi and internal.
- Agent docs in `docs/agents/`.

## Who uses it

Six repos list this template as their source: sequeless-kernel, sequeless-expression, sequeless-query, sequeless-automation, sequeless-knowledge and sequeless-store.

## Status

The POMs use version `0.1.0-SNAPSHOT`. This repo publishes nothing. The release job skips this repo, and both POMs skip deployment.

The release-please manifest is empty. The release-please config sets 0.1.0 as the first version.

## How it fits the org

`sequeless-build` supplies the parent POM and the reusable CI, CodeQL and release workflows. Renovate uses the shared preset from `sequeless-build`.

The parent POM, `sequeless-build-parent`, is version 0.1.3. The workflows pin `workflows-v0.1.2`.

The diagram shows the module, parent and workflow dependencies.

```mermaid
flowchart TD
  Root["Root POM"] -->|aggregates| Core["Core module"]
  Core -->|inherits| Parent["Parent POM sequeless-build-parent 0.1.3"]
  Core -->|JDK and itself only| Jdk["JDK"]
  Core -.->|must not use| Spring["Spring"]
  Rules["BoundaryRulesTest"] -->|checks| Layers
  subgraph Layers["Module layers"]
    Api["api"]
    Spi["spi"]
    Internal["internal"]
  end
  Api -.->|must not depend on| Internal
  Spi -.->|must not depend on| Internal
  Ci["CI workflow"] -->|calls| Build["Reusable workflows in sequeless-build"]
  CodeQL["CodeQL workflow"] -->|calls| Build
  Release["Release workflow"] -->|calls| Build
  Renovate["Renovate config"] -->|extends| Preset["Shared preset in sequeless-build"]
```

## Use the template

1. Choose **Use this template** on GitHub. Create the new repo from it.
2. Clone the new repo. Go to its root folder.
3. Run the init script once from the repo root:

```bash
make init name=<repo-name>            # or: scripts/init-repo.sh <repo-name> [--github]
```

To set the GitHub merge settings, run `scripts/init-repo.sh <repo-name> --github`. The `make init` target does not send this flag.

The init script renames these placeholders to match the new repo name: `template-core`, `org.sequeless.template`, `org/sequeless/template` and `sequeless-template`. It also resets PROVENANCE.md and deletes itself.

4. Commit the result. Complete `PROVENANCE.md` when you add code from another repo.

The diagram shows the init steps in order.

```mermaid
sequenceDiagram
  actor User
  participant Make as Makefile
  participant Init as Init script
  participant GH as GitHub
  User->>Make: make init name=repo-name
  Make->>Init: run with the repo name
  Init->>Init: check the repo name
  Init->>Init: rename placeholders in tracked files
  Init->>Init: move module and package directories
  Init->>Init: reset PROVENANCE.md
  Init->>Init: delete the smoke test workflow
  Init->>Make: remove the init target
  opt --github flag, direct script run only
    Init->>GH: allow squash merges and delete merged branches
  end
  Init->>Init: delete the init script
```

## Local setup

Maven downloads the parent POM from GitHub Packages. Create a token with the `read:packages` scope. Export it as `PACKAGES_READ_TOKEN` before any `mvn` run.

Add this server entry to `~/.m2/settings.xml`:

```xml
<server>
  <id>github</id>
  <username>YOUR_GITHUB_LOGIN</username>
  <password>${env.PACKAGES_READ_TOKEN}</password>
</server>
```

If the Spotless check fails in `make verify`, run `make fmt`, then run `make verify` again. The parent rejects a POM that is valid XML but has a layout the formatter does not accept.

## Direction

- Renovate runs from the shared preset in `sequeless-build`. Issue #1 reports a Renovate preset error. Its closing date is 2026-11-01.
- Open issue #6, the Dependency Dashboard, lists Node 26 and a setup-node digest update. Renovate opens both PRs on its schedule.
- Merged Renovate PRs: #7 and #8 pin dependency and action versions. #10 and #12 update Maven. #11 updates Node. #13 to #15 update three actions.
- Released build pins: #2 replaces the placeholder references with released versions. #4 moves to parent 0.1.3 and `workflows-v0.1.2`. #5 records the pins.
- Init path checks: #3 fails the smoke test on placeholder workflow refs. #9 allows sentence-case commit subjects.
- Issue #6 is the only open issue. No feature issues are open.
