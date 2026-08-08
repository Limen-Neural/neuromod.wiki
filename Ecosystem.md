# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


| Package | Relation to neuromod |
|---------|----------------------|
| **neuromod** (this) | Core neuron dynamics + modulators + STDP primitives |
| **axon-encoder** | Sensory continuous→spikes |
| **synaptic-mesh** | Topology / delays (no neuromod Cargo dep either way by design) |
| **limbic-critic** | Reward / critic mapping |
| **plasticity-lab** | Training orchestration (consumer) |
| **thalamic-relay** | Telemetry + steps neuromod SNN |
| **brainstem-daemon** | Runtime host |
| **silicon-bridge / silicon-hdl** | Host export / FPGA RTL |
| **SynapticDistill.jl** | Julia training glue (inject models) |

## Related

- [Ecosystem Boundaries](Ecosystem-Boundaries)


---

*Last updated: August 8, 2026*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `e59faf1` (main @ 0.5.1 + #91; tag v0.5.1 = `37b0625`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `e59faf1`*
