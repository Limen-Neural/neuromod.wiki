<!-- Wiki Keeper refresh: code main @ 1aaf21b (0.7.0). Prior DeepWiki mirror was f0c09427 / 2026-09-19. -->

# CI/CD and Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.devcontainer/Dockerfile](.devcontainer/Dockerfile)
- [.devin/blueprint.yaml](.devin/blueprint.yaml)
- [.github/workflows/ci.yml](.github/workflows/ci.yml)
- [AGENTS.md](AGENTS.md)

</details>



This section provides a high-level overview of the automation, containerization, and quality assurance infrastructure for the `neuromod` crate. The project employs a "shift-left" security and quality strategy, utilizing pinned GitHub Actions, an optional VS Code `.devcontainer/`, and extensive linting to ensure the reliability of biologically grounded neural primitives.

### Automation Strategy Overview

The infrastructure is designed around three primary pillars:
1.  **Rigorous Validation**: Every PR is subjected to a cross-platform matrix and feature-powerset checks to ensure compatibility across the Rust ecosystem.
2.  **Observability Split**: Test coverage and auditing are decoupled from the main CI path to ensure that infrastructure flakiness in third-party reporting tools does not block development.
3.  **Immutable Supply Chain**: All third-party GitHub Actions are pinned to immutable commit SHAs to prevent supply-chain attacks, following the Aikido security policy [AGENTS.md:65]().

### Infrastructure to Code Mapping

The following diagram bridges the high-level automation concepts to the specific workflow files and tools used in the repository.

**Automation Mapping Diagram**
```mermaid
graph TD
    subgraph "GitHub Actions Workflows"
        CI[".github/workflows/ci.yml"]
        COV[".github/workflows/coverage.yml"]
        AUDIT[".github/workflows/audit.yml"]
        CODEQL[".github/workflows/codeql.yml"]
        PUB[".github/workflows/publish.yml"]
        LIN[".github/workflows/linear-release.yml"]
        RD[".github/workflows/reviewdog.yml"]
    end

    subgraph "Code Entities & Tools"
        MSRV_CHECK["MSRV Sync Check"]
        CARGO_FMT["cargo fmt"]
        CARGO_CLIPPY["cargo clippy -D warnings"]
        CARGO_HACK["cargo-hack (feature-powerset)"]
        WASM_ENTROPY["WASM Entropy Verification"]
        DOC_GREP["Doc Grep Guard"]
        CARGO_LLVM_COV["cargo-llvm-cov"]
        CARGO_NEXTEST["cargo-nextest"]
        RUSTSEC["rustsec"]
        TRIVY["Trivy SARIF"]
        CODEQL_ANALYSIS["CodeQL Analysis"]
    end

    CI --> MSRV_CHECK
    CI --> CARGO_FMT
    CI --> CARGO_CLIPPY
    CI --> CARGO_HACK
    CI --> WASM_ENTROPY
    CI --> DOC_GREP
    COV --> CARGO_LLVM_COV
    COV --> CARGO_NEXTEST
    AUDIT --> RUSTSEC
    AUDIT --> TRIVY
    CODEQL --> CODEQL_ANALYSIS
```
**Sources:** [.github/workflows/ci.yml:11-175](), [.github/workflows/coverage.yml:1-77](), [.github/workflows/audit.yml:1-49](), [.github/workflows/codeql.yml:1-36]().

---

### CI Pipeline and Code Quality
The primary CI pipeline, defined in `.github/workflows/ci.yml`, ensures that the codebase remains stable across `ubuntu-latest`, `macos-latest`, and `windows-latest` runners [.github/workflows/ci.yml:18](). A critical component of this pipeline is the **MSRV (Minimum Supported Rust Version) Sync Check**, which enforces that `Cargo.toml`, `rust-toolchain.toml`, and the CI YAML all agree on version `1.99.0` [.github/workflows/ci.yml:31-59]().

Key quality gates include:
*   **Feature Powerset**: `cargo-hack` verifies that the crate compiles with every possible combination of optional features using `--feature-powerset` [.github/workflows/ci.yml:99-104]().
*   **WASM Entropy Verification**: Checks that the `wasm-js` feature correctly enables the `getrandom` crate's `wasm_js` feature and that it's not enabled otherwise [.github/workflows/ci.yml:105-130]().
*   **Domain-Agnostic Guard**: A specialized `grep` check on generated documentation ensures that research-specific or non-neutral terminology (e.g., "spikenaut", "crypto") does not leak into the core library [.github/workflows/ci.yml:132-141]().
*   **Example and Benchmark Smoke Runs**: Verifies that all example programs and benchmarks compile and run successfully in both debug and release modes [.github/workflows/ci.yml:149-171]().

For details, see [CI Pipeline and Code Quality](#8.1).

**Sources:** [.github/workflows/ci.yml:1-196](), [AGENTS.md:49-50]().

---

### Coverage, Security Auditing, and Dependencies
The project uses an "observability-split" design pattern. While the main CI validates the build, a separate `coverage.yml` workflow handles `cargo-llvm-cov` and `Codecov` uploads. This workflow is configured with `fail_ci_if_error: false` to ensure that intermittent API issues with coverage providers do not stall the development velocity. Security auditing is handled by dedicated workflows for `rustsec` and `Trivy`, along with GitHub's native CodeQL analysis.

Key mechanisms include:
*   **Code Coverage**: `cargo-llvm-cov` generates LCOV reports for the entire feature set, integrated with `cargo-nextest` for efficient test execution and Codecov for reporting.
*   **Dependency Auditing**: `audit.yml` uses `cargo audit` (powered by `rustsec`) to check for known vulnerabilities in dependencies and `Trivy` to scan for vulnerabilities in the generated SARIF format.
*   **Static Analysis**: `codeql.yml` performs deep static analysis using GitHub CodeQL to identify potential security vulnerabilities and bugs.
*   **Supply Chain Security**: Dependabot is configured to automatically update dependencies, and all third-party GitHub Actions are pinned to immutable commit SHAs to mitigate supply chain risks [AGENTS.md:65]().

For details, see [Coverage, Security Auditing, and Dependencies](#8.2).

**Sources:** [.github/workflows/coverage.yml:1-77](), [.github/workflows/audit.yml:1-49](), [.github/workflows/codeql.yml:1-36]().

---

### Dev Container and Agent Tooling
`neuromod` provides a standardized development environment through its `.devcontainer/` setup, ensuring consistency across developer machines. The `Dockerfile` within `.devcontainer/` specifies the base image (`rust:1.99.0-slim-bookworm`) and installs necessary components like `rustfmt`, `clippy`, and `llvm-tools-preview` [.devcontainer/Dockerfile:1-5](). This setup also creates a non-root `vscode` user and grants ownership of the Rust toolchain for secure and functional development [.devcontainer/Dockerfile:8-9]().

Beyond the dev container, the project includes agent-facing guides (`AGENTS.md`, `CLAUDE.md`, `REVIEW.md`, `.devin/blueprint.yaml`) that define contribution and review conventions. For instance, `AGENTS.md` outlines the project identity, overview, tools, repository map, toolchain, build/test commands, code style, testing notes, and PR conventions [AGENTS.md:1-95](). The `.devin/blueprint.yaml` file further automates the setup of common review/CI tools like `cargo-nextest`, `cargo-hack`, and `cargo-llvm-cov` for AI agents [.devin/blueprint.yaml:12-14]().

For details, see [Dev Container and Agent Tooling](#8.3).

**Sources:** [.devcontainer/Dockerfile:1-14](), [AGENTS.md:1-95](), [.devin/blueprint.yaml:1-35]().

---

### Deployment & Registry Mapping
The following diagram illustrates how the infrastructure interacts with external registries and package managers.

**Registry Interaction Diagram**
```mermaid
graph LR
    subgraph "Local Environment"
        DEV_CONTAINER[".devcontainer/"]
        RUST_TOOLCHAIN_TOML["rust-toolchain.toml"]
        AGENTS_MD["AGENTS.md"]
        BLUEPRINT_YAML[".devin/blueprint.yaml"]
    end

    subgraph "GitHub Infrastructure"
        GH_ACTIONS["GitHub Actions Workflows"]
        DEPENDABOT["Dependabot"]
        CODEQL_GH["GitHub CodeQL"]
    end

    subgraph "External Services"
        CRATES_IO["crates.io"]
        CODECOV_IO["Codecov.io"]
        DEEPSOURCE_IO["DeepSource.io"]
        CODACY_COM["Codacy.com"]
    end

    DEV_CONTAINER --> RUST_TOOLCHAIN_TOML
    DEV_CONTAINER --> AGENTS_MD
    DEV_CONTAINER --> BLUEPRINT_YAML

    GH_ACTIONS --> CRATES_IO
    GH_ACTIONS --> CODECOV_IO
    GH_ACTIONS --> DEEPSOURCE_IO
    GH_ACTIONS --> CODACY_COM
    DEPENDABOT --> GH_ACTIONS
    CODEQL_GH --> GH_ACTIONS
```
**Sources:** [.devcontainer/Dockerfile:1-14](), [AGENTS.md:1-95](), [.devin/blueprint.yaml:1-35](), [.github/workflows/ci.yml:1-196](), [.github/workflows/coverage.yml:1-77](), [.github/workflows/audit.yml:1-49](), [.github/workflows/codeql.yml:1-36]().


---

### Release and publishing
Tagged releases (`v*`) run trusted crates.io publishing (`.github/workflows/publish.yml`) after tag/commit verification scripts, and Linear issue sync (`.github/workflows/linear-release.yml`). Production container / Docker Hub / GHCR publishing was **removed** in 0.7.0; the library ships on crates.io only. See [8.4 Release and Publishing Automation](8.4-Release-and-Publishing-Automation).

CI also verifies Corinth parity fixture regeneration and the NIR Hugging Face interop smoke on Linux (see [7.4](7.4-Reference-Parity-and-Interop-Harnesses)).


### Child pages

- [8.1 CI Pipeline and Code Quality](8.1-CI-Pipeline-and-Code-Quality)
- [8.2 Coverage, Security Auditing, and Dependencies](8.2-Coverage-Security-Auditing-and-Dependencies)
- [8.3 Dev Container and Agent Tooling](8.3-Dev-Container-and-Agent-Tooling)
- [8.4 Release and Publishing Automation](8.4-Release-and-Publishing-Automation)
