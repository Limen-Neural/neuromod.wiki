# SpikingNetwork

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/engine.rs`

The engine integrates **LIF + Izhikevich** banks only; other neuron models are standalone types (see [Neuron Models](Neuron-Models)). `step` is decomposed into phase helpers — the order below is the actual execution order in `step_with_rng`.

## Construction

```rust
SpikingNetwork::new()  // 16 LIF, 5 Izh, NUM_INPUT_CHANNELS (16)
SpikingNetwork::with_dimensions(num_lif, num_izh, num_channels)
```

## Step

```rust
pub fn step(
    &mut self,
    stimuli: &[f32],
    modulators: &NeuroModulators,
) -> Result<Vec<usize>, StepError>

/// Same contract, reproducible: Bernoulli encoding draws from the caller RNG.
pub fn step_with_rng<R: Rng + ?Sized>(
    &mut self,
    stimuli: &[f32],
    modulators: &NeuroModulators,
    rng: &mut R,
) -> Result<Vec<usize>, StepError>
```

`step` is `step_with_rng(stimuli, modulators, &mut rand::rng())`. The RNG is never stored and is not part of a serde checkpoint. `Rng`, `SeedableRng`, and `StdRng` are re-exported so one `neuromod` dependency is enough to seed a run.

### Order of work (phase helpers)

1. **Preflight** — `validate_step_inputs`: length check, non-finite stimulus scan (returns `NonFiniteStimulus { index, class }`), non-finite modulator fields (`NonFiniteModulator { field, class }`). Linear, allocation-free. Then the step-counter guard: `global_step < 0` or increment would overflow `i64::MAX` → `StepError::StepCounterExhausted`.
2. Store the modulator snapshot; derive stress multiplier and dopamine learning rate.
3. `retune_lif_from_modulators` — assign LIF `decay_rate` from acetylcholine; soft-update LIF `threshold` toward its modulator target (learning-rate blend), clamped to `0.05..=0.50`.
4. `update_predictive_errors` — per-channel EMA of `|stimuli|` and the surprise it implies.
5. `encode_input_spikes` — for channels with `|stimuli| > 0.01`, one Bernoulli trial at `clamp(|stimuli|, 0.0, 1.0)`; stamp `input_spike_times` on success. This is the injected-RNG path.
6. `integrate_lif_bank` — weighted stimuli + surprise into each LIF membrane.
7. `fire_lif_and_inhibit` — `check_fire` on each LIF cell; lateral inhibition pulls non-firers down when anyone spiked.
8. `apply_stdp` — R-STDP over per-synapse eligibility traces: **decay and accumulate every trace regardless of dopamine**; the trace → weight conversion is the only dopamine-gated part, so reward arriving *after* a coincidence still pays for it. One spike pair is counted once (stale `last_spike_time` values are not re-applied). Non-finite trace values are cleared, not paid out.
9. `renormalize_lif_weights` — scale toward the L1 `WEIGHT_BUDGET`, then clamp to the `RmStdpConfig` bounds. **Bounds take precedence over the budget.** A blank neuron (weights sum ≤ 1e-6) stays blank; a synapse at exactly zero is left alone so a positive `w_min` cannot conjure a connection.
10. `drive_izhikevich_bank` — each Izh neuron steps on a drive from mean LIF membrane potential + dopamine.

### Failure-atomic contract

Any `Err` is returned **before** `global_step` increments, before the modulator snapshot is stored, before predictive state / membranes / traces / weights change, and before any RNG draw. A rejected step is a no-op. Debug and release builds share the counter behavior (`checked_add`, never wrapping or panicking).

Returns the indices of **LIF** neurons that fired this step (Izhikevich spikes are not listed).

## Errors

| Variant | Meaning |
|---------|---------|
| `InputLenMismatch { expected, got }` | `stimuli.len() != num_channels` |
| `NonFiniteStimulus { index, class }` | `NaN` / `+∞` / `−∞` stimulus at `index` (`NonFiniteClass::classify`) |
| `NonFiniteModulator { field, class }` | non-finite dopamine/serotonin/acetylcholine/norepinephrine |
| `StepCounterExhausted { global_step }` | counter at `i64::MAX` or negative — call `reset()` for a new epoch |

`StepError` implements `Display` and `core::error::Error`.

## Accessors

- `get_membrane_potentials()` / `get_thresholds()`
- `set_rm_stdp_config(config)` — replace R-STDP hyperparameters and re-`tau` every existing trace (normalized on the way in)
- `reset()` — clear the clock, input timestamps, predictive state, both neuron banks' dynamic state and spike history, eligibility values; learned weights and neuron parameters preserved

## Constants

- `NUM_INPUT_CHANNELS = 16` (default channel count)
- Internal `WEIGHT_BUDGET` for per-neuron weight normalization

Public re-exports: `SpikingNetwork`, `StepError`, `NonFiniteClass` from `neuromod::engine` via crate root.

## Related

- [Neuron Models](Neuron-Models)
- [Neuromodulators](Neuromodulators)
- [Plasticity](Plasticity)
- [Architecture](Architecture)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
