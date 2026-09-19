# neuromod

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

**Biologically grounded Rust SNN primitives — LIF/Izhikevich `SpikingNetwork`, neuromodulators, STDP building blocks, standalone neuron models, and the `SparseGifHiddenLayer`.**

| | |
|--|--|
| **Version** | **0.6.0** ([release notes](Release-Notes)) |
| **Tip (main)** | `f0c0942` (0.6.0 + September fixes) |
| **MSRV** | 1.98.1 · **Edition** 2024 |
| **License** | MIT OR Apache-2.0 |
| **Repo** | https://github.com/Limen-Neural/neuromod |
| **docs.rs** | https://docs.rs/neuromod |

Topology-neutral, dynamically sized `SpikingNetwork` with strict, failure-atomic step validation. The engine integrates **LIF + Izhikevich** banks only; Lapicque, GIF, FitzHugh–Nagumo, and Hodgkin–Huxley ship as **standalone** types. Four-channel neuromodulators, caller-injected RNG on the stochastic paths, classical STDP and reward-modulated STDP **wired into the engine**. Pure computation library — no I/O, hardware, or training orchestration.

## Highlights

| Area | Capability |
|------|------------|
| Network | `SpikingNetwork::new` / `with_dimensions`, `step` → `Result<Vec<usize>, StepError>` (LIF + Izh banks), `step_with_rng` for seeded runs |
| Standalone neurons | Lapicque, GIF, FHN, HH (not alternate engine banks) |
| Sparse layer | `SparseGifHiddenLayer` — SoA GIF bank, CSR sparse fan-in, seeded SplitMix64 topology |
| Modulators | DA, 5-HT, ACh, NE + `GenericReward` / `SignalProfile` (units documented, `hardware_calibrated()` deprecated) |
| Plasticity | Classical Hebbian STDP; R-STDP **wired into the engine** (`EligibilityTrace` / `RmStdpConfig`) |
| Quality | Criterion benches (`harness = false`), multi-OS CI, Codecov, DeepSource, Docker Hub + GHCR |

## Start Here

| Page | Description |
|------|-------------|
| [Release Notes](Release-Notes) | **0.6.0** + on-main changes |
| [Overview](Overview) | Map + one-line mission |
| [Getting Started](Getting-Started) | Install & quick start |
| [Architecture](Architecture) | Engine and banks |
| [Ecosystem Boundaries](Ecosystem-Boundaries) | Owns / does not own |
| [SpikingNetwork](SpikingNetwork) | step contract + phase helpers |
| [Neuron Models](Neuron-Models) | Model suite + GIF layer |
| [SparseGifHiddenLayer](SparseGifHiddenLayer) | SoA sparse GIF hidden layer |
| [Neuromodulators](Neuromodulators) | DA/5-HT/ACh/NE API |
| [Plasticity](Plasticity) | STDP / R-STDP |
| [Poisson Encoding](Poisson-Encoding) | In-crate encoder note |
| [Benchmarks](Benchmarks) | Criterion suite + measured baseline |
| [CI and Quality](CI-and-Quality) | Workflows |
| [Sentry](Sentry) | App-owned observability (no library feature) |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Quick start

```rust
use neuromod::{NeuroModulators, SpikingNetwork};

let mut network = SpikingNetwork::new(); // 16 LIF, 5 Izh, 16 channels
let stimuli = [0.5_f32; 16];
let modulators = NeuroModulators::default();
let spikes = network.step(&stimuli, &modulators).unwrap();
```

```toml
[dependencies]
neuromod = "0.6.0"
```

> `0.6.0` is published on [crates.io](https://crates.io/crates/neuromod) (2026-09-17) — the newest release. `0.5.2` predates the wired R-STDP API.

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*

*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `f0c0942`*
