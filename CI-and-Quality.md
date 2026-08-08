# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


## GitHub Actions

| Workflow | Role |
|----------|------|
| `ci.yml` | Core gate: fmt, clippy, build, tests (`cargo-nextest`), feature matrix (`cargo-hack`), domain-agnostic docs check; rust-cache + paths-filter |
| `coverage.yml` | Codecov via `cargo-llvm-cov` + Test Analytics (JUnit / nextest) |
| `audit.yml` | `rustsec/audit-check` + Trivy |
| `codeql.yml` | CodeQL |
| `docker.yml` | Container image |
| `qodana_code_quality.yml` | JetBrains Qodana (PR/push to `main`, `releases/*`) |
| `reviewdog.yml` | Inline PR comments (clippy / rustfmt) |
| `sentry-release.yml` | Sentry release on `v*` tags + `workflow_dispatch` (`neuromod@{version}`) |

Dependabot covers Cargo, Actions, and Docker (`.github/dependabot.yml`).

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

See also `REVIEW.md` and `CLAUDE.md` in the package for agent / PR gates (including Criterion `harness = false` regression guard).

## Docker

```bash
docker build -t neuromod:runtime .
docker run --rm neuromod:runtime ls /usr/local/bin
docker build --target builder -t neuromod:builder .
```

## Related

- [Sentry](Sentry)
- [Benchmarks](Benchmarks)
- [Release Notes](Release-Notes)


---

*Last updated: August 8, 2026*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `e59faf1` (main @ 0.5.1 + #91; tag v0.5.1 = `37b0625`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `e59faf1`*
