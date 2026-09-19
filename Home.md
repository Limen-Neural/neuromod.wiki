# neuromod

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Biologically grounded Rust SNN primitives — LIF/Izhikevich `SpikingNetwork`, neuromodulators, STDP building blocks, standalone neuron models, and the `SparseGifHiddenLayer`.**




| | |
|--|--|
| **Version** | **0.6.0** (release notes) |
| **Tip (main)** | `f0c0942` (0.6.0 + September fixes) |
| **MSRV** | 1.98.1 · **Edition** 2024 |
| **License** | MIT OR Apache-2.0 |
| **Repo** | https://github.com/Limen-Neural/neuromod |
| **docs.rs** | https://docs.rs/neuromod |

> Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `f0c09427`, branch `main`) by **Devin (Cognition)** against `main` @ `f0c0942`.
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main)

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | The neuromod crate provides biologically grounded Spiking Neural Network (SNN) primitives for the Rust ecosyst… |
| [2. Core Engine: SpikingNetwork](2-Core-Engine-SpikingNetwork) | The SpikingNetwork is the central orchestrator of the neuromod crate src/lib.rs:3-5. It implements a topol… |
| [3. Standalone Neuron Models](3-Standalone-Neuron-Models) | The neuromod crate provides four research-grade neuron models as standalone entities. While the core SpikingNe… |
| [4. Sparse GIF Hidden Layer](4-Sparse-GIF-Hidden-Layer) | The SparseGifHiddenLayer structure provides a structure-of-arrays (SoA) bank of Generalized Integrate-and-Fire… |
| [5. Neuromodulation System](5-Neuromodulation-System) | The neuromod crate implements a biologically grounded neuromodulation framework that dynamically adjusts netwo… |
| [6. Plasticity and Learning](6-Plasticity-and-Learning) | The neuromod crate implements two primary plasticity sub-systems: Classical Hebbian STDP and Reward-Modulated… |
| [7. Examples, Benchmarks, and Testing](7-Examples-Benchmarks-and-Testing) | This page provides a high-level overview of the runnable example programs, the Criterion performance benchmark… |
| [8. CI/CD and Infrastructure](8-CICD-and-Infrastructure) | This section provides a high-level overview of the automation, containerization, and quality assurance infrast… |
| [9. Architecture Decision Records and Design Docs](9-Architecture-Decision-Records-and-Design-Docs) | This page documents the formal design decisions, organizational standards, and architectural boundaries govern… |
| [10. Glossary](10-Glossary) | This page provides technical definitions for codebase-specific terms, biological concepts, and architectural c… |

<details>
<summary><b>Full index</b> — 31 pages</summary>

- [1. Overview](1-Overview)
- [1.1. Getting Started](1.1-Getting-Started)
- [1.2. Architecture and Ecosystem Boundaries](1.2-Architecture-and-Ecosystem-Boundaries)
- [1.3. Release History and Versioning](1.3-Release-History-and-Versioning)
- [2. Core Engine: SpikingNetwork](2-Core-Engine-SpikingNetwork)
- [2.1. The Step Lifecycle](2.1-The-Step-Lifecycle)
- [2.2. LIF Neuron Bank](2.2-LIF-Neuron-Bank)
- [2.3. Izhikevich Neuron Bank](2.3-Izhikevich-Neuron-Bank)
- [2.4. Error Handling, Validation, and Determinism](2.4-Error-Handling-Validation-and-Determinism)
- [3. Standalone Neuron Models](3-Standalone-Neuron-Models)
- [3.1. Hodgkin-Huxley and FitzHugh-Nagumo Models](3.1-Hodgkin-Huxley-and-FitzHugh-Nagumo-Models)
- [3.2. Lapicque and GIF Models](3.2-Lapicque-and-GIF-Models)
- [4. Sparse GIF Hidden Layer](4-Sparse-GIF-Hidden-Layer)
- [4.1. Layer Configuration, Topology, and RNG](4.1-Layer-Configuration-Topology-and-RNG)
- [4.2. Layer Execution, SpikeRaster, and Tests](4.2-Layer-Execution-SpikeRaster-and-Tests)
- [5. Neuromodulation System](5-Neuromodulation-System)
- [5.1. NeuroModulators API and Signal Pipeline](5.1-NeuroModulators-API-and-Signal-Pipeline)
- [5.2. Reward Interface: GenericReward and Observation](5.2-Reward-Interface-GenericReward-and-Observation)
- [6. Plasticity and Learning](6-Plasticity-and-Learning)
- [6.1. Classical STDP and HebbianIzhikevichNetwork](6.1-Classical-STDP-and-HebbianIzhikevichNetwork)
- [6.2. Reward-Modulated STDP and Eligibility Traces](6.2-Reward-Modulated-STDP-and-Eligibility-Traces)
- [7. Examples, Benchmarks, and Testing](7-Examples-Benchmarks-and-Testing)
- [7.1. Example Programs](7.1-Example-Programs)
- [7.2. Performance Benchmarks](7.2-Performance-Benchmarks)
- [7.3. Test Strategy and Reference Data](7.3-Test-Strategy-and-Reference-Data)
- [8. CI/CD and Infrastructure](8-CICD-and-Infrastructure)
- [8.1. CI Pipeline and Code Quality](8.1-CI-Pipeline-and-Code-Quality)
- [8.2. Coverage, Security Auditing, and Dependencies](8.2-Coverage-Security-Auditing-and-Dependencies)
- [8.3. Dev Container and Agent Tooling](8.3-Dev-Container-and-Agent-Tooling)
- [9. Architecture Decision Records and Design Docs](9-Architecture-Decision-Records-and-Design-Docs)
- [10. Glossary](10-Glossary)

</details>

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `f0c0942` (main)*
