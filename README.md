# sequeless-template

This repo is a GitHub template repository. Each new Sequeless repo starts as a copy of it. The copy gets a Maven build, CI and release workflows, and agent docs.

## Use it

Sequeless maintainers use this repo to start a new Sequeless repo. A new repo gets these parts:

- A Maven wrapper, a Makefile and a devcontainer with a JDK.
- Makefile targets: `make verify`, `make test`, `make fmt` and `make new-adr`.
- A parent POM from `sequeless-build`.
- Workflows for CI, CodeQL, release and the PR title check.
- A template smoke test. The init script deletes it from new repos.
- release-please in manifest mode, with per-module versions.
- A [BoundaryRulesTest](template-core/src/test/java/org/sequeless/template/BoundaryRulesTest.java) that checks the api, spi and internal layers and the dependencies of the module.
- Agent docs in `docs/agents/`.

To start a new repo:

1. Choose **Use this template** on GitHub. Create the new repo from it.
2. Clone the new repo. Go to its root folder.
3. Run the init script once from the repo root:

```bash
make init name=<repo-name>            # or: scripts/init-repo.sh <repo-name> [--github]
```

The init script renames the template placeholders to the new repo name: `template-core`, `org.sequeless.template`, `org/sequeless/template` and `sequeless-template`. It also moves the module and package directories, resets `PROVENANCE.md`, deletes the smoke test workflow and removes the `init` target. Then it deletes itself.

To apply the `--github` settings, run the script directly. The settings are squash-only merges, deleted merged branches, and a squash commit title and message taken from the PR. The `make init` target does not send this flag.

4. Commit the result. Complete `PROVENANCE.md` when you add code from another repo.
5. Replace this README with a README for the new repo. The init script keeps this file.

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
  Init->>Init: remove the init target from the Makefile
  opt --github flag, direct script run only
    Init->>GH: squash-only merges, delete merged branches, squash commit from PR
  end
  Init->>Init: delete the init script
```

## Direction

The issue and PR numbers below belong to this repo.

- Issue #1 reported a Renovate preset error. It closed on 2026-11-01.
- Issue #6, the Dependency Dashboard, lists two Renovate updates that await their schedule: a Node major version and a setup-node digest update.
- Merged Renovate PRs: #7 and #8 pin dependency and action versions. #10 and #12 update Maven. #11 updates Node. #13 to #15 update three actions.
- Released build pins: #2 pins released build workflows and parent versions. #4 moves to the released parent and workflows. #5 records the pins.
- Init path checks: #3 fails the smoke test on placeholder workflow refs. #9 allows sentence-case commit subjects.
- Issue #6 is the only open issue. No feature issues are open.

## Status

This repo is pre-1.0 and publishes nothing. The release job skips it, and both POMs skip deployment.

Versions:

- Repo version: `0.1.0-SNAPSHOT` in the root POM and in `template-core`.
- Parent POM `sequeless-build-parent`: 0.1.3.
- Reusable workflows in `sequeless-build`: `workflows-v0.1.2`, pinned by commit SHA in the CI, CodeQL and release workflows.
- JDK: 25, in the devcontainer and the smoke test.
- Pending Renovate update: Node 26, listed in issue #6.
- Release versions come from `.release-please-manifest.json`. The manifest is empty. `release-please-config.json` sets 0.1.0 as the first version of `template-core`.

## Build and test

Prerequisites:

- A JDK at the version in Status. The Maven wrapper (`./mvnw`) downloads Maven, so no local Maven install is needed.
- A GitHub token with the `read:packages` scope. Maven reads the parent POM from GitHub Packages.

Export the token as `PACKAGES_READ_TOKEN` before any Maven run. Add this server entry to `~/.m2/settings.xml`:

```xml
<server>
  <id>github</id>
  <username>YOUR_GITHUB_LOGIN</username>
  <password>${env.PACKAGES_READ_TOKEN}</password>
</server>
```

Then run:

```bash
make verify    # full build, tests and quality gates
make test      # fast unit tests only
make fmt       # apply Spotless formatting
```

If the Spotless check fails in `make verify`, run `make fmt`, then run `make verify` again. The parent rejects a POM that is valid XML but has a layout the formatter does not accept.

## Documentation

- [docs/agents/readme-standard.md](docs/agents/readme-standard.md): the layout and rules for Sequeless READMEs.
- [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md): where issues live.
- [docs/agents/domain.md](docs/agents/domain.md): where the glossary and the ADRs live.
- [docs/agents/design-preferences.md](docs/agents/design-preferences.md): design priorities and the hexagonal pattern.
- [GLOSSARY.md](GLOSSARY.md): domain terms. The template ships it empty.
- [docs/adr/0000-record-architecture-decisions.md](docs/adr/0000-record-architecture-decisions.md): the decision record practice. Run `make new-adr title="Some decision"` to add a record.
- [CONTRIBUTING.md](CONTRIBUTING.md): setup, workflow, commit rules and quality gates for contributors.

## Related repositories

- `sequeless-build`: supplies the parent POM, the reusable CI, CodeQL and release workflows, and the Renovate preset.
- `sequeless-kernel`: created from this template.
- `sequeless-expression`: created from this template.
- `sequeless-query`: created from this template.
- `sequeless-automation`: created from this template.
- `sequeless-knowledge`: created from this template.
- `sequeless-store`: created from this template.

The diagram shows the module, parent and workflow dependencies.

```mermaid
flowchart TD
  Root["Root POM"] -->|aggregates| Core["Core module"]
  Core -->|inherits| Parent["Parent POM sequeless-build-parent"]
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

## License

This repo is licensed under the [Apache License](LICENSE).
