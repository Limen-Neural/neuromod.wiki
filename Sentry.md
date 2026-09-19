# Sentry / Observability

![Wiki hero](assets/hero-16x9.jpg)

As of **0.6.0**, **neuromod does not ship a `sentry` Cargo feature**, example, integration test, or Sentry release workflow. Earlier 0.5.x releases had an optional library feature; that path was removed so the core stays a pure computation crate (#88, #78).

## Application-owned Sentry

If a downstream binary needs error monitoring, depend on the [`sentry`](https://crates.io/crates/sentry) crate **in the application**, not on neuromod:

```toml
# in your binary crate — not neuromod
[dependencies]
sentry = "0.49"  # pin as appropriate
neuromod = "0.6.0"
```

Prefer env-based DSN configuration (`SENTRY_DSN`, environment, release) and **do not commit secrets**.

## Coverage (not Sentry)

Coverage is separate from Sentry — see [CI and Quality](CI-and-Quality) and the README Observability section.
Badge / dashboard: https://codecov.io/gh/Limen-Neural/neuromod

CI uploads use a repo `CODECOV_TOKEN` secret (tokenless upload returns HTTP 400 for this org). Coverage failures do not block the main gate.

## Related

- [CI and Quality](CI-and-Quality)
- [Release Notes](Release-Notes)
- [Getting Started](Getting-Started)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
