# Ecosystem Boundaries

![Wiki hero](assets/hero-16x9.jpg)

Canonical: [docs/neuromod-boundary-matrix.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/neuromod-boundary-matrix.md) (LIM-9 / #11 / #25).
Also: [org-modularization.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/org-modularization.md), [ADR 001](https://github.com/Limen-Neural/neuromod/blob/main/docs/adr/001-traits-in-neuromod.md) (shared traits live here), [ADR 002](https://github.com/Limen-Neural/neuromod/blob/main/docs/adr/002-wire-eligibility-traces.md) (eligibility traces wired into the engine).

## Layer role

| Layer | Responsibility | Examples |
|-------|----------------|----------|
| **Core library** | Dynamics, modulators, plasticity primitives | **neuromod** |
| **Supervisor / app** | Encoding, topology, training, IPC, daemon, reward | axon-encoder, synaptic-wiring, plasticity-lab, corpus-ipc, brainstem-daemon, thalamic-relay, limbic-critic |
| **Deployment / hardware** | Export, fixed-point, UART, HDL | silicon-bridge, silicon-hdl, Spikenaut-Hardware |

## Owns

- Neuron models (Lapicque, LIF, GIF, Izhikevich, FHN, HH) + `SparseGifHiddenLayer`
- `SpikingNetwork` / `StepError`
- `NeuroModulators`, `SignalProfile`, `Observation`, `GenericReward`, `UnitReward`, `apply_neuromodulation`
- Classical STDP + R-STDP primitives (`EligibilityTrace`, `RmStdpConfig`, …)
- Domain-agnostic contracts for downstream integration

## Does not own

| Concern | Owner |
|---------|--------|
| Sensory `Encoder` suite | axon-encoder |
| Topology / delays / mesh | synaptic-wiring |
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
| Tensor / MoE extraction | cortex-tensor / engram-parser |
| Application error monitoring (Sentry, etc.) | downstream binaries |

## Allowed deps

`serde`, `rand`. **No** optional `sentry` feature (removed in 0.5.2). **No** tokio/network/hardware crates, no domain reward/env impls, no training frameworks.

## Domain leaks (0.5.0)

Historical “spikenaut” / mining / HFT naming cleaned in **0.5.0**. `GenericReward` + `UnitReward` stay minimal; real reward logic belongs in limbic-critic or domain adapters.

## Related

- [Ecosystem](Ecosystem)
- [Architecture](Architecture)
- [Release Notes](Release-Notes)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
