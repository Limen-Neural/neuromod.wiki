# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

## GitHub Actions

| Workflow | Role |
|----------|------|
| `ci.yml` | Core gate: **Linux / macOS / Windows** matrix for build, clippy, tests; Linux-only fmt, cargo-hack feature powerset, WASM entropy feature check, domain-agnostic docs check, dependency audit, examples smoke, benchmarks compile, package dry run, crates.io standalone demo |
| `coverage.yml` | Codecov via `cargo-llvm-cov` + Test Analytics (JUnit / nextest); uses repo `CODECOV_TOKEN` (tokenless fails HTTP 400); `fail_ci_if_error: false` so upload is non-blocking |
| `audit.yml` | `rustsec/audit-check` + Trivy |
| `codeql.yml` | CodeQL |
| `docker.yml` | Dual-push example runtime image to **Docker Hub** and **GHCR** on `main`; PR job verifies example binaries in the image; publish requires full `X.Y.Z` crate version for tags |
| `reviewdog.yml` | Inline PR comments (clippy / rustfmt) |

There is **no** `sentry-release.yml` (removed with the optional library Sentry feature).

Dependabot covers Cargo, Actions, and Docker (`.github/dependabot.yml`).

## DeepSource

`.deepsource.toml` enables the **Rust** and **secrets** analyzers.

## MSRV lockstep

`ci.yml` verifies that `Cargo.toml` `rust-version`, `rust-toolchain.toml` `channel`, and the workflow's own `toolchain:` pin stay identical — **1.98.1** everywhere. A bump of only one pin cannot pass.

## Doctests gate release candidates

`cargo test --locked --all-features` runs unit tests **and doctests** unconditionally — workflow, toolchain, and docs-only changes are all release inputs, so every release candidate is doctest-validated.

## Local quality

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo hack check --feature-powerset --exclude-no-default-features --keep-going
cargo bench --no-run

# Coverage (matches CI)
cargo install cargo-llvm-cov
cargo llvm-cov --all-features --lcov --output-path lcov.info
```

See also `REVIEW.md` and `CLAUDE.md` in the package for agent / PR gates (including Criterion `harness = false` regression guard and MSRV pin-drift checks).

## Docker

Local build:

```bash
docker build -t neuromod:runtime .
docker run --rm neuromod:runtime ls /usr/local/bin
docker build --target builder -t neuromod:builder .
```

Published images (on `main` / dual-push):

```bash
# Docker Hub
docker pull pelon23/neuromod:0.6.0

# GitHub Container Registry
docker pull ghcr.io/limen-neural/neuromod:0.6.0
```

Tags typically include full SHA, crate version `X.Y.Z`, and `latest`. Package visibility on GHCR may need org settings for public pulls.

## Codecov

Dashboard: https://codecov.io/gh/Limen-Neural/neuromod

## Related

- [Sentry](Sentry) — app-owned observability (not a library feature)
- [Benchmarks](Benchmarks)
- [Release Notes](Release-Notes)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
