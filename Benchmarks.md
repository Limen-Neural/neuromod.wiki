# Benchmarks

![Wiki hero](assets/hero-16x9.jpg)

Criterion benches — **every** `[[bench]]` must use `harness = false` (fixed in #62; guarded by `REVIEW.md`). With `harness = true`, Cargo's default libtest harness stays attached and `cargo bench` silently reports `running 0 tests`.

| Bench | File |
|-------|------|
| Neurons | `benches/neuron_bench.rs` |
| STDP | `benches/stdp_bench.rs` |
| Memory | `benches/memory_bench.rs` |
| Modulation | `benches/modulation_bench.rs` |

```bash
cargo bench --bench neuron_bench
cargo bench --bench stdp_bench
cargo bench --bench memory_bench
cargo bench --bench modulation_bench
cargo bench --no-run   # compile-only check
```

Notes:

- Run via terminal / Cargo, not an IDE “Run Test” gutter action on Criterion targets (`benches/README.md`).
- Explicit `[profile.bench]` inherits `release` so Criterion uses the same LTO/codegen as release builds.

## Measured baseline (published 2026-09-06)

`benches/README.md` publishes the measured Criterion table (commit `5a6ac98`, rustc 1.97.1, 4-core cloud CI container — single-machine snapshot, not an SLA). Headline numbers (point estimates):

| Bench | Value |
|-------|-------|
| `lif_full_step` | 4.64 ns |
| `izhikevich_step` | 10.05 ns |
| `fitzhugh_nagumo_step` | 321 ns |
| `hodgkin_huxley_step` | 627 ns |
| `engine_step/unrewarded` (64 LIF, 64 ch, steady state) | 35.6 µs |
| `engine_step/rewarded` (dopamine = 0.9) | 51.2 µs |
| `network_step_baseline` (no modulators, 16 LIF + 5 Izh) | 1.24 µs |

Re-run the suite with `cargo bench` before relying on any of this for a decision — see the bench README for the full table, the memory `size_of::<T>()` byte table, and the save/compare baseline workflow.

## Related

- [CI and Quality](CI-and-Quality)
- [Release Notes](Release-Notes)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
