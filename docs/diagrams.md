# Diagrams

Back to the [README](../README.md).

## Init steps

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

## Module and workflow dependencies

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
