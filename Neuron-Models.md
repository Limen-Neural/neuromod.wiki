# Neuron Models

![Wiki hero](assets/hero-16x9.jpg)

Models included in-crate (balance of efficiency vs biophysics):

| Model | Type | Role |
|-------|------|------|
| **LIF** | `LifNeuron` | Primary **engine** bank |
| **Izhikevich** | `IzhikevichNeuron` | Secondary **engine** bank (regular-spiking ctor) |
| **Lapicque** | `LapicqueNeuron` | Standalone classic integrate-and-fire |
| **GIF** | `GifNeuron` | Standalone generalized IF with adaptation |
| **FitzHugh–Nagumo** | `FitzHughNagumoNeuron` | Standalone reduced biophysical oscillator |
| **Hodgkin–Huxley** | `HodgkinHuxleyNeuron` | Standalone ion-channel model |
| **GIF layer** | `SparseGifHiddenLayer` | Standalone SoA sparse GIF bank — [own page](SparseGifHiddenLayer) |

`SpikingNetwork` steps **LIF + Izhikevich** banks only. Lapicque, GIF, FHN, and HH are **not** alternate banks inside the engine — use them directly for research/composition. `HebbianIzhikevichNetwork` is a small classical-STDP helper separate from `SpikingNetwork`.

## GIF — `GifNeuron::threshold` is the live firing knob

Effective threshold is `θ_eff = threshold + w · adaptation_scale`, where `w` is the spike-triggered adaptation variable. `GifNeuron::threshold` is the **runtime-mutable** `θ_0`: `check_for_spike` reads it, so neuromodulation should move this field. `base_threshold` is only the restore point seeded at construction — writing it does not change firing, matching `LifNeuron`. `GifNeuron::params()` snapshots the live `threshold` into `GifParams::base_threshold`.

Firing uses a **soft reset** (subtract `reset_ratio · θ_eff` from the membrane rather than clamping to zero) and a hyperpolarizing adaptation pull, so supra-threshold drive survives spikes.

## Izhikevich — voltage half steps

`step` simulates 1 ms with the **half-step Euler** method from Izhikevich (2003): two 0.5 ms voltage sub-steps for numerical stability. `v` crosses 30.0 mV to spike, then resets to `c` (`u += d`). Constructors: `new_regular_spiking`, `new_bursting`, `new_fast_spiking`, `new_chattering`, `new_low_threshold`. `step_with_time(i, t)` records spike time for STDP use. Deterministic — no RNG.

## FitzHugh–Nagumo & Hodgkin–Huxley — duration conservation

`FitzHughNagumoNeuron::step` and `HodgkinHuxleyNeuron::step(i_app, dt_ms)` integrate a requested `dt_ms` with adaptive sub-steps (HH: RK4 at ≤ 0.01 ms) and conserve the full duration — large intervals are halved exactly so nothing is dropped or over-counted. Zero, negative, or non-finite `dt_ms` return `false` without mutation.

## Hodgkin–Huxley — event criterion & voltage conventions

- **Action-potential detection:** `step` returns `true` on an *upward crossing of 0 mV absolute* (65 mV in `VoltageConvention::RelativeToRest`, 0 mV in `Absolute`). This above-rest event criterion distinguishes true action potentials from small resting-voltage oscillations; it does not recalibrate the dynamics.
- **Voltage convention vs temperature scaling:** `voltage_convention` (`RelativeToRest` / `Absolute`) fixes the coordinates of `v`, `e_na`, `e_k`, `e_l` and is *independent of temperature* — `temperature` (°C) only scales gating kinetics through the Q₁₀ factor `φ = 3^((T−6.3)/10)`.
- Constructors: `HodgkinHuxleyNeuron::new()` (squid giant axon, 6.3 °C), `new_cortical()` (mammalian parameters, 37 °C, absolute convention). Units: mV / ms / µA/cm² / mS/cm².

## Related

- [SpikingNetwork](SpikingNetwork)
- [SparseGifHiddenLayer](SparseGifHiddenLayer)
- [Neuromodulators](Neuromodulators)
- [Plasticity](Plasticity)
- [Release Notes](Release-Notes)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
