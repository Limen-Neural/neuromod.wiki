# Neuromodulators

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/modulators.rs` · **0.5.0** domain-agnostic API

## Four channels

| Field | Role (summary) |
|-------|----------------|
| `dopamine` | Reward / STDP learning drive |
| `serotonin` | Stability / tone |
| `acetylcholine` | Focus / decay influence |
| `norepinephrine` | Arousal (engine stress multiplier); **not** legacy `cortisol` |

All four are **dimensionless levels** with `0.0..=1.0` as the intended range. See `docs/signal-units.md` for the full contract and caveats.

## API surface

```rust
NeuroModulators::default()
NeuroModulators::from_signals(&profile, thermal, power, throughput, timing)  // requires &SignalProfile
mods.add_reward / add_norepinephrine / boost_focus / add_serotonin / decay
mods.apply_reward(&reward, &obs)  // GenericReward
mods.is_aroused / is_rewarded / is_focused / is_calm
apply_neuromodulation(&mods, &mut weights, &mut thresholds)
```

| Type | Role |
|------|------|
| `SignalProfile` | Map external signals → modulator levels (`default()`; `hardware_calibrated()` **deprecated since 0.6.0**) |
| `Observation` | Observation vector for reward traits (`from_slice`) |
| `GenericReward` | Trait for domain-specific reward shaping **in downstream crates** (e.g. limbic-critic) |
| `UnitReward` | Built-in mean-signal unit reward for tests/demos |
| `apply_neuromodulation` | Apply effects onto weight / threshold slices |

## Stochastic dynamics — caller-injected RNG

`NeuroModulators` itself is deterministic. The crate's two live stochastic paths are `SpikingNetwork::step` (Bernoulli encoding of `input_spike_times`) and `PoissonEncoder::encode`; each has a `*_with_rng` variant taking `&mut impl rand::Rng` so one caller stream drives a whole run reproducibly. `SparseGifHiddenLayer` is deterministic — its topology is seeded at construction via internal SplitMix64, not a live `rand` stream. Inventory: [docs/rng.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/rng.md).

## Signal units (summary)

- **Outputs:** `NeuroModulators` fields are dimensionless `0.0..=1.0` (intended, not enforced — see caveats).
- **Inputs:** the four `from_signals` channels (thermal, power, throughput, timing) are bare `f32`s with no unit.
- **Profiles:** each `SignalProfile` field is expressed in the same unit as the channel it pairs with, so every ratio cancels to a dimensionless number. Units are declared once per consumer, in the profile.
- Mapping: `dopamine = clamp(throughput / throughput_scale)`, `acetylcholine = clamp(timing / timing_scale)`, `serotonin = clamp(1 − 2·|throughput − stability_target|)`, `norepinephrine = max(thermal_stress, power_stress)`.
- **Known wart:** serotonin measures deviation from `stability_target` in raw throughput units with a fixed half-width of 0.5 — keep `stability_target` and `throughput_scale` in the same range, or normalize upstream.
- `hardware_calibrated()` is **deprecated since 0.6.0** and still returns the same values; deployment calibration belongs to the consuming crate. Migrate by copying the legacy literal (documented on the method and in `docs/signal-units.md`); a unit test pins the literal to the constructor.

Full detail: [docs/signal-units.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/signal-units.md).

## Breaking (0.4 → 0.5)

- Removed: `cortisol`, `tempo`, `aux_dopamine`
- `from_signals` requires `&SignalProfile` first
- `add_stress` → `add_norepinephrine`; `is_stressed` → `is_aroused`

Full table: [Release Notes](Release-Notes).

## Related

- [Plasticity](Plasticity)
- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [Getting Started](Getting-Started)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
