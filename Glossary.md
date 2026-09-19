# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Meaning here |
|------|----------------|
| **SpikingNetwork** | Dual-bank LIF+Izh engine with `step()` |
| **StepError** | Failure-atomic step failures: `InputLenMismatch`, `NonFiniteStimulus`, `NonFiniteModulator`, `StepCounterExhausted` |
| **NeuroModulators** | DA / 5-HT / ACh / NE state (dimensionless `0.0..=1.0` levels) |
| **GenericReward** | Downstream reward trait |
| **STDP** | Spike-timing-dependent plasticity |
| **R-STDP** | Reward-modulated STDP (wired into the engine since 0.6.0) |
| **EligibilityTrace** | Per-synapse credit buffer for R-STDP |
| **RmStdpConfig** | R-STDP hyperparameters (normalized on the way in) |
| **WEIGHT_BUDGET** | L1 weight normalization target |
| **GIF / FHN / HH** | Neuron model families |
| **SparseGifHiddenLayer** | SoA sparse GIF bank with seeded SplitMix64 topology |
| **LIM-9** | Org boundary matrix program |
| **SignalProfile** | Maps external signals → modulator levels; units documented in `docs/signal-units.md`; `hardware_calibrated()` deprecated since 0.6.0 |
| **MSRV** | Minimum Supported Rust Version (1.98.1 for 0.6.0) |
| **UnitReward** | Built-in mean-signal `GenericReward` for demos/tests |

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
