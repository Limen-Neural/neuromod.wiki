# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


## GitHub Actions

| Workflow | Role |
|----------|------|
| `ci.yml` | Build / test core gate |
| `coverage.yml` | Codecov |
| `audit.yml` | Dependency audit |
| `codeql.yml` | CodeQL |
| `docker.yml` | Container |
| `qodana_code_quality.yml` | Qodana |
| `reviewdog.yml` | Review dog |
| `sentry-release.yml` | Sentry release on tags |

## Local quality

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo test --features sentry
```

## Related

- [Sentry](Sentry)
- [Benchmarks](Benchmarks)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `67c1573` (main, v0.5.0)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `67c1573`*

