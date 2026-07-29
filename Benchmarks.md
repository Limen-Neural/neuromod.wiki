# Benchmarks

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


Criterion benches (`harness = false`):

| Bench | File |
|-------|------|
| Neurons | `benches/neuron_bench.rs` |
| STDP | `benches/stdp_bench.rs` |
| Memory | `benches/memory_bench.rs` |
| Modulation | `benches/modulation_bench.rs` |

```bash
cargo bench --bench neuron_bench
cargo bench --bench stdp_bench
# etc.
```

See `benches/README.md` in the repo.

## Related

- [CI and Quality](CI-and-Quality)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `67c1573` (main, v0.5.0)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `67c1573`*

