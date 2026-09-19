# Architecture

![Wiki hero](assets/hero-16x9.jpg)

## Layer role

`neuromod` is the **core SNN library** in the Limen-Neural stack: dynamics and plasticity building blocks for supervisors, trainers, and hardware exporters to depend on.

## SpikingNetwork banks

| Field | Role |
|-------|------|
| `neurons: Vec<LifNeuron>` | LIF bank (each carries `weights` + `eligibility: Vec<EligibilityTrace>`) |
| `iz_neurons: Vec<IzhikevichNeuron>` | Izhikevich bank |
| `modulators` | Cached modulator snapshot (stored after preflight) |
| `global_step: i64` | STDP timing counter, steps `0..=i64::MAX` (`-1` = never spiked) |
| `num_channels` | Expected stimulus length |
| `input_spike_times` / `predictive_state` | Pre times + EMA of inputs |
| `stdp_config: RmStdpConfig` | R-STDP hyperparameters (`set_rm_stdp_config` updates traces too) |

Weights initialize **blank** (zeros) — no hardcoded domain topology. `reset()` clears both neuron banks (LIF membrane/spike state + eligibility values; Izhikevich voltage/recovery/spike state), the clock, timestamps, and predictive state; learned weights and neuron parameters are preserved.

## Step pipeline (`SpikingNetwork::step`)

`step` is a thin wrapper over `step_with_rng(..., &mut rand::rng())`; the work is decomposed into phase helpers (see [SpikingNetwork](SpikingNetwork)):

1. **Preflight** — length check + non-finite stimulus/modulator scan (allocation-free); `StepCounterExhausted` on `global_step < 0` or would-overflow
2. `retune_lif_from_modulators` — recompute LIF `decay_rate` / soft-update `threshold` from modulators
3. `update_predictive_errors` — per-channel EMA of `|stimuli|` + surprise
4. `encode_input_spikes` — Bernoulli trials on channels with `|stimuli| > 0.01` (the RNG-injected path)
5. `integrate_lif_bank` — weighted stimuli + surprise
6. `fire_lif_and_inhibit` — `check_fire`, lateral inhibition on non-firers
7. `apply_stdp` — decay + accumulate every eligibility trace (dopamine only gates trace → weight conversion)
8. `renormalize_lif_weights` — L1 budget, then clamp to `RmStdpConfig` bounds (bounds take precedence; zero weights left alone)
9. `drive_izhikevich_bank` — mean LIF membrane + dopamine → each Izh neuron

Any `Err` is failure-atomic: returned before the counter increments, before the modulator snapshot, and before any RNG draw.

## Module map

```text
src/
├── engine.rs           # SpikingNetwork, StepError
├── lif.rs              # LifNeuron, PoissonEncoder
├── lapicque.rs, gif.rs, izhikevich.rs
├── fitzhugh_nagumo.rs, hodgkin_huxley.rs
├── gif_layer/          # SparseGifHiddenLayer (SoA sparse GIF bank)
├── modulators.rs
├── hebbian/            # classical STDP (standalone)
└── rm_stdp.rs          # R-STDP / eligibility (wired into engine)
```

## Planning docs (in-repo)

- [Boundary matrix](https://github.com/Limen-Neural/neuromod/blob/main/docs/neuromod-boundary-matrix.md)
- [Org modularization](https://github.com/Limen-Neural/neuromod/blob/main/docs/org-modularization.md)
- [RNG inventory](https://github.com/Limen-Neural/neuromod/blob/main/docs/rng.md)
- [Signal unit conventions](https://github.com/Limen-Neural/neuromod/blob/main/docs/signal-units.md)
- [ADR 001 — traits in neuromod](https://github.com/Limen-Neural/neuromod/blob/main/docs/adr/001-traits-in-neuromod.md)
- [ADR 002 — wire eligibility traces](https://github.com/Limen-Neural/neuromod/blob/main/docs/adr/002-wire-eligibility-traces.md)

## Related

- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [SpikingNetwork](SpikingNetwork)
- [Release Notes](Release-Notes)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
