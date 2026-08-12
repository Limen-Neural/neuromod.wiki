# Poisson Encoding

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


**In-crate:** `PoissonEncoder` lives in `src/lif.rs` as a lightweight helper for rate→spikes inside neuromod demos.

As of #62 (on main after `v0.5.0` tag): full-intensity (probability **1.0**) and zero-intensity (**0.0**) paths are **deterministic** — they no longer depend on floating-point RNG bounds (avoids flaky all-ones / all-zeros encoding).

**Org boundary:** Full sensory encoding suite (`Encoder` trait, Rate/Delta/Population/…) is owned by **[axon-encoder](https://github.com/Limen-Neural/axon-encoder)**. Prefer axon-encoder for production sensory pipelines; use neuromod’s Poisson helper only when staying inside this crate’s examples/engine context.

## Related

- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [Getting Started](Getting-Started)


---

*Last updated: August 12, 2026*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `328ea9c` (main @ 0.5.2 + #97/#98; tag v0.5.2 = `ef9fba8`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `328ea9c`*
