# Benchmarks

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


Criterion benches — **every** `[[bench]]` must use `harness = false` (fixed in #62; guarded by `REVIEW.md`). With `harness = true`, Cargo’s default libtest harness stays attached and `cargo bench` silently reports `running 0 tests`.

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

## Related

- [CI and Quality](CI-and-Quality)
- [Release Notes](Release-Notes)


---

*Last updated: August 12, 2026*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `328ea9c` (main @ 0.5.2 + #97/#98; tag v0.5.2 = `ef9fba8`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `328ea9c`*
