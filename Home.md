# neuromod

![Banner](images/banner.jpg)


[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Biologically grounded Rust SNN primitives — LIF/Izhikevich `SpikingNetwork`, neuromodulators, STDP building blocks, standalone neuron models, and the `SparseGifHiddenLayer`.**

| | |
|--|--|
| **Version** | **0.7.0** (`Cargo.toml`; tag `v0.7.0`) |
| **Tip (main)** | `1aaf21b` |
| **MSRV** | 1.98.1 · **Edition** 2024 |
| **License** | MIT OR Apache-2.0 |
| **Repo** | https://github.com/Limen-Neural/neuromod |
| **docs.rs** | https://docs.rs/neuromod |
| **Live wiki** | https://github.com/Limen-Neural/neuromod/wiki |

> [!IMPORTANT]
> **Wiki refreshed to main @ `1aaf21b` (0.7.0 + post-tag engine allocation work).** Code always wins over DeepWiki/Notion.
> - **`StepError` grew two variants** (breaking for exhaustive `match`): `CheckpointShapeMismatch { field, expected, got }` (`ChannelVector`) and `NonFinitePredictiveState { index, class }` — checked before mutation or RNG draw on all four step entry points (`src/engine.rs`).
> - **`SparseGifHiddenLayer` live numeric validation** — `GifLayerError` gains `NonFiniteParam` / `NonFiniteWeight` / `NonFiniteInput` / `NumericOverflow`; constructors and `step`/`step_into` reject non-finite inputs before state mutation.
> - **Corinth parity fixtures** committed under `tests/reference/corinth_gif_parity.json` (upstream `rmems/corinth-canal` @ `8e54e234…`); offline replay in `src/gif_layer/layer_corinth_parity_tests.rs`. NIR→`LapicqueNeuron` smoke lives in excluded workspace `tests/reference/nir_huggingface/`.
> - **Distribution**: crates.io library only; production container / Docker Hub / GHCR publishing removed. VS Code `.devcontainer/` retained. Trusted crates.io publish on `v*` tags (`.github/workflows/publish.yml`); Linear release sync (`.github/workflows/linear-release.yml`).
> - **Perf (#197)**: per-step engine path reserves spike output, reuses firing flags, and precomputes channel drive; gated by `tests/engine_allocations.rs`.
> - DeepWiki structure also lists pages **7.4**, **8.4**, **9.1**, **9.2** — mirrored here as [7.4](7.4-Reference-Parity-and-Interop-Harnesses) and [8.4](8.4-Release-and-Publishing-Automation); ADR/docs stay on [9](9-Architecture-Decision-Records-and-Design-Docs).

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | What neuromod is and is not |
| [2. Core Engine: SpikingNetwork](2-Core-Engine-SpikingNetwork) | LIF + Izhikevich banks, step contract |
| [3. Standalone Neuron Models](3-Standalone-Neuron-Models) | HH, FHN, Lapicque, GIF (not engine banks) |
| [4. Sparse GIF Hidden Layer](4-Sparse-GIF-Hidden-Layer) | SoA GIF layer, CSR fan-in, parity |
| [5. Neuromodulation System](5-Neuromodulation-System) | `NeuroModulators`, reward traits |
| [6. Plasticity and Learning](6-Plasticity-and-Learning) | Classical STDP and R-STDP |
| [7. Examples, Benchmarks, and Testing](7-Examples-Benchmarks-and-Testing) | Examples, Criterion, reference harnesses |
| [8. CI/CD and Infrastructure](8-CICD-and-Infrastructure) | CI, coverage, publish, Linear |
| [9. Architecture Decision Records and Design Docs](9-Architecture-Decision-Records-and-Design-Docs) | ADRs, boundary matrix, RNG, units |
| [10. Glossary](10-Glossary) | Terms |

<details>
<summary><b>Full index</b></summary>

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
- [7.4. Reference Parity and Interop Harnesses](7.4-Reference-Parity-and-Interop-Harnesses)
- [8. CI/CD and Infrastructure](8-CICD-and-Infrastructure)
- [8.1. CI Pipeline and Code Quality](8.1-CI-Pipeline-and-Code-Quality)
- [8.2. Coverage, Security Auditing, and Dependencies](8.2-Coverage-Security-Auditing-and-Dependencies)
- [8.3. Dev Container and Agent Tooling](8.3-Dev-Container-and-Agent-Tooling)
- [8.4. Release and Publishing Automation](8.4-Release-and-Publishing-Automation)
- [9. Architecture Decision Records and Design Docs](9-Architecture-Decision-Records-and-Design-Docs)
- [10. Glossary](10-Glossary)

</details>

---

*Last updated: 2026-10-14 · Wiki Keeper (Grok Bot) · code `1aaf21b`*
