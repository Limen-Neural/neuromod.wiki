# Ecosystem Boundaries

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


Canonical: [docs/neuromod-boundary-matrix.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/neuromod-boundary-matrix.md) (LIM-9).  
Also: [org-modularization.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/org-modularization.md), [ADR 001](https://github.com/Limen-Neural/neuromod/blob/main/docs/adr/001-traits-in-neuromod.md) (shared traits live here).

## Owns

- Neuron models (Lapicque, LIF, GIF, Izhikevich, FHN, HH)
- `SpikingNetwork` / `StepError`
- `NeuroModulators`, `SignalProfile`, `Observation`, `GenericReward`, `UnitReward`, `apply_neuromodulation`
- Classical STDP + R-STDP primitives (`EligibilityTrace`, `RmStdpConfig`, …)

## Does not own

| Concern | Owner |
|---------|--------|
| Sensory `Encoder` suite | axon-encoder |
| Topology / delays / mesh | synaptic-mesh |
| Reward shaping / environments | limbic-critic |
| Full training loops | plasticity-lab / SynapticDistill.jl |
| IPC | corpus-ipc |
| Headless daemon | brainstem-daemon |
| Host FPGA export / UART | silicon-bridge |
| HDL | silicon-hdl |
| Hybrid ANN↔SNN glue | hybrid-fusion |
| Kinetic continuous features | kinetic-signals |
| Energy ledger | metabolic-ledger |
| Telemetry relay | thalamic-relay |

## Allowed deps

`serde`, `rand`, optional `sentry` (feature-gated). **No** tokio/network/hardware crates.

## Related

- [Ecosystem](Ecosystem)
- [Architecture](Architecture)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `67c1573` (main, v0.5.0)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `67c1573`*

