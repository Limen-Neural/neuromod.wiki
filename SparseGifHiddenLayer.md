# SparseGifHiddenLayer

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/gif_layer` · New in 0.6.0 (#115; upstream port of the reusable GIF hidden layer from `rmems/corinth-canal` `src/funnel.rs`, tracked as Limen-Neural/neuromod #101).

A standalone bank of Generalized Integrate-and-Fire (GIF) neurons with **layer-owned sparse fan-in** — not an engine bank. It is a pure integrate-and-fire structure: it takes **no** `NeuroModulators` (wiring one in would perturb the numerics a port is meant to preserve). External modulation goes through `weights_mut()` / `params_mut()` between steps.

## Design

- **Structure-of-arrays state.** `membrane` / `adaptation` / `last_spike_time` are three parallel `Vec`s indexed by neuron — never a `Vec<GifNeuron>`. The dynamics are shared with the single-neuron model through `GifParams`, so both representations compute identical values.
- **CSR fan-in topology.** Sparse fan-in is stored as compressed rows (`fan_in_offsets`, `fan_in_sources`, `weights`).
- **Deterministic generation.** Topology and initial weights come from a seeded SplitMix64 stream with a **per-neuron sub-stream**: the same seed and shape always produce the same layer, on any platform. Growing a layer does not reshuffle existing neurons. SplitMix64 (not `rand`) keeps topology reproducible across `rand` releases — no new dependency.
- **Deterministic execution.** `step` / `step_into` / `run` are sequential folds; identical input yields bit-identical output. No threading, no order-varying reduction.
- **Parity-fixture caveat:** the reference implementation wasn't available when the port was written, so regression fixtures are internal goldens that pin this implementation — not cross-repo bit-parity vectors (follow-up to #101).

## API

```rust
use neuromod::gif_layer::{SparseGifHiddenLayer, SparseGifLayerConfig};

let mut layer = SparseGifHiddenLayer::new(&SparseGifLayerConfig {
    num_inputs: 8,
    num_neurons: 4,
    fan_in: 3,
    seed: 7,
    ..Default::default()
})
.unwrap();

let fired = layer.step(&[1.0; 8]).unwrap(); // indices that fired
```

| Symbol | Role |
|--------|------|
| `SparseGifLayerConfig` | `num_inputs`, `num_neurons`, `fan_in` (default 16), `seed`, weight range (`GIF_LAYER_DEFAULT_W_MIN/MAX` = 0.0/1.0) |
| `SparseGifHiddenLayer` | `new`, `from_topology` (caller-supplied CSR), `step` → `Result<Vec<usize>, GifLayerError>`, `step_into` (allocation-free into `&mut [bool]`), `run` (batched over spike trains, generic over `AsRef<[f32]>`), `reset` |
| `SpikeRaster` | Result of `run`: `num_steps`, `num_neurons`, `step(i)`, `fired_at(i)`, `total_spikes`, `per_neuron_counts`, `as_flat` |
| `GifLayerError` | Errors incl. `MalformedCheckpoint` (serde decodes through a `TryFrom` repr that validates CSR/SoA invariants before anything is observable) |

Serialization round-trips: the public type is `#[serde(try_from)]` a private repr, so every decoded checkpoint passes shape + value validation.

## Example

`cargo run --example sparse_gif_layer`

## Related

- [Neuron Models](Neuron-Models)
- [Architecture](Architecture)
- [Ecosystem Boundaries](Ecosystem-Boundaries)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
