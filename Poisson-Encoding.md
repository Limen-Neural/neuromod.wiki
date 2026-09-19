# Poisson Encoding

![Wiki hero](assets/hero-16x9.jpg)

**In-crate:** `PoissonEncoder` lives in `src/lif.rs` as a lightweight helper for rate→spikes inside neuromod demos and the engine's Bernoulli encoding path.

As of #62 (on main after the `v0.5.0` tag): full-intensity (probability **1.0**) and zero-intensity (**0.0**) paths are **deterministic** — they no longer depend on floating-point RNG bounds (avoids flaky all-ones / all-zeros encoding).

**Reproducible encoding:** `encode_with_rng(input, rng)` takes a caller-injected `&mut impl rand::Rng`; the convenience `encode` draws from the thread-local generator. Same story as `SpikingNetwork::step_with_rng` — one caller stream for the whole run. See [docs/rng.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/rng.md).

**Org boundary:** Full sensory encoding suite (`Encoder` trait, Rate/Delta/Population/…) is owned by **[axon-encoder](https://github.com/Limen-Neural/axon-encoder)**. Prefer axon-encoder for production sensory pipelines; use neuromod's Poisson helper only when staying inside this crate's examples/engine context.

## Related

- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [Getting Started](Getting-Started)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
