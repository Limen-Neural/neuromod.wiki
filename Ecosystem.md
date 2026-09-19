# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

| Package | Relation to neuromod |
|---------|----------------------|
| **neuromod** (this) | Core neuron dynamics + modulators + STDP primitives |
| **axon-encoder** | Sensory continuous→spikes |
| **synaptic-wiring** | Topology / delays (no neuromod Cargo dep either way by design) |
| **limbic-critic** | Reward / critic mapping |
| **plasticity-lab** | Training orchestration (consumer) |
| **thalamic-relay** | Telemetry + steps neuromod SNN |
| **brainstem-daemon** | Runtime host |
| **silicon-bridge / silicon-hdl** | Host export / FPGA RTL |
| **SynapticDistill.jl** | Julia training glue (inject models) |

## Related

- [Ecosystem Boundaries](Ecosystem-Boundaries)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
