# neuromod

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


**High-performance Rust SNN core — neuron models, neuromodulation, and plasticity primitives.**

| | |
|--|--|
| **Version** | **0.5.0** ([release notes](Release-Notes)) |
| **Tip (main)** | `553cc8e` · tag `v0.5.0` = `67c1573` |
| **MSRV** | 1.97.1 · **Edition** 2024 |
| **License** | MIT OR Apache-2.0 |
| **Repo** | https://github.com/Limen-Neural/neuromod |
| **docs.rs** | https://docs.rs/neuromod |

Topology-neutral, dynamically sized `SpikingNetwork` with strict step validation. Canonical models (Lapicque, LIF, GIF, Izhikevich, FitzHugh–Nagumo, Hodgkin–Huxley), four-channel neuromodulators, classical STDP and reward-modulated STDP. Pure computation library — no I/O, hardware, or training orchestration.

## Highlights

| Area | Capability |
|------|------------|
| Network | `SpikingNetwork::new` / `with_dimensions`, `step` → `Result<Vec<usize>, StepError>` |
| Neurons | LIF, Lapicque, GIF, Izhikevich, FHN, HH |
| Modulators | DA, 5-HT, ACh, NE + `GenericReward` / `SignalProfile` |
| Plasticity | Classical Hebbian STDP, R-STDP / eligibility traces |
| Features | optional `sentry` |
| Quality | Criterion benches (`harness = false`), Codecov, Qodana, Sentry releases on `v*` tags |

## Start Here

| Page | Description |
|------|-------------|
| [Release Notes](Release-Notes) | **0.5.0** breaking changes + main since tag |
| [Overview](Overview) | Cubic + Devin map |
| [Getting Started](Getting-Started) | Install & quick start |
| [Architecture](Architecture) | Engine and banks |
| [Ecosystem Boundaries](Ecosystem-Boundaries) | LIM-9 owns / does not own |
| [SpikingNetwork](SpikingNetwork) | step contract |
| [Neuron Models](Neuron-Models) | Model suite |
| [Neuromodulators](Neuromodulators) | DA/SE/ACh/NE API |
| [Plasticity](Plasticity) | STDP / R-STDP |
| [Poisson Encoding](Poisson-Encoding) | In-crate encoder note |
| [Benchmarks](Benchmarks) | Criterion suite |
| [CI and Quality](CI-and-Quality) | Workflows |
| [Sentry](Sentry) | Optional observability |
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
neuromod = "0.5.0"
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.


---

*Last updated: July 30, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `553cc8e` (main @ 0.5.0 + post-tag; tag v0.5.0 = `67c1573`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `553cc8e`*
