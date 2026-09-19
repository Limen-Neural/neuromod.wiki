<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [README.md](README.md)
- [src/lib.rs](src/lib.rs)

</details>



The `neuromod` crate provides biologically grounded Spiking Neural Network (SNN) primitives for the Rust ecosystem [README.md:13-13](). It serves as a foundational computation library, offering a topology-neutral engine, diverse neuron models, neuromodulation utilities, and reward-modulated plasticity [README.md:13-13]().

The library is designed for high-performance research and production use, emphasizing strict input validation, deterministic execution, and adherence to biological principles while remaining agnostic to specific application domains [README.md:13-16]().

### Purpose and Scope
`neuromod` is the core dynamics layer within the Limen-Neural ecosystem. It focuses exclusively on the mathematical integration of neuron states and the propagation of chemical signals [src/lib.rs:1-8]().

*   **What it is:** A library of "pure" computational blocks (neurons, modulators, plasticity rules) [src/lib.rs:1-8]().
*   **What it is NOT:** A training framework, a network topology builder, or a hardware driver [README.md:13-16]().

For a detailed breakdown of library responsibilities, see [Architecture and Ecosystem Boundaries](#1.2).

### System Mapping: Natural Language to Code
The following diagram maps high-level biological concepts to their specific implementations within the `neuromod` crate [src/lib.rs:1-107]().

**Conceptual Entity Mapping**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Spiking Neural Network"]
        B["Chemical Signaling"]
        C["Synaptic Plasticity"]
        D["Biological Neurons"]
    end

    subgraph "Code Entity Space"
        A --> SN["SpikingNetwork [src/engine.rs]"]
        B --> NM["NeuroModulators [src/modulators.rs]"]
        C --> STDP["StdpParams [src/hebbian.rs]"]
        C --> ET["EligibilityTrace [src/rm_stdp.rs]"]
        D --> LIF["LifNeuron [src/lif.rs]"]
        D --> IZH["IzhikevichNeuron [src/izhikevich.rs]"]
    end
```
Sources: [src/lib.rs:79-107](), [README.md:17-28]()

---

### Key Design Principles

#### 1. Topology-Neutral Engine
The core `SpikingNetwork` does not enforce a specific wiring diagram [README.md:13-16](). Instead, it provides a "flat" structure of two neuron banks—LIF and Izhikevich—and validates input dimensions at every step [README.md:29-37]().

#### 2. Domain-Agnostic Computation
The crate avoids domain-specific logic such as reward shaping for specific environments [README.md:13-16](). Instead, it provides the `GenericReward` trait, allowing downstream crates to inject domain-specific reward signals into the `NeuroModulators` system [README.md:24-24](), [src/modulators.rs:100-102]().

#### 3. Caller-Injected RNG
Stochastic paths such as Poisson spike encoding support a caller-injected generator via `SpikingNetwork::step_with_rng` and `PoissonEncoder::encode_with_rng` [README.md:27-27](), [src/lib.rs:29-31](). This enables exact replay runs without mutating network state or relying solely on thread-local state [README.md:27-27]().

#### 4. Pure Computation & Performance
`neuromod` is a pure computation library without async runtimes or network dependencies [README.md:13-16](). Performance is targeted via Rust 1.98.1 MSRV and Edition 2024 [README.md:83-84]().

**Engine Architecture Overview**
```mermaid
graph LR
    subgraph "SpikingNetwork Engine"
        Input["stimuli: &[f32]"] --> LIFBank["LifNeuron Bank"]
        LIFBank --> IZHBank["IzhikevichNeuron Bank"]
        IZHBank --> Output["spikes: Vec<usize>"]
    end

    subgraph "External Influence"
        Mods["NeuroModulators"] -.->|apply_neuromodulation| LIFBank
        Mods -.->|dopamine_gate| IZHBank
    end
```
Sources: [src/lib.rs:20-25](), [README.md:29-37]()

---

### Reading Guide

To navigate the documentation, follow the structure below:

#### [Getting Started](#1.1)
Practical onboarding: adding neuromod as a dependency, MSRV (Rust 1.98.1), edition 2024, cargo features (`default`, `wasm-js`), build profiles, running example programs, and a minimal `SpikingNetwork::new()` snippet [README.md:79-122]().

#### [Architecture and Ecosystem Boundaries](#1.2)
Layered architecture detailing what `neuromod` owns (neuron models, `SpikingNetwork`, `NeuroModulators`, plasticity, GIF hidden layer) vs. what it excludes (encoding policies, topologies, training loops) [README.md:13-78]().

#### [Release History and Versioning](#1.3)
Changelog walkthrough covering major API evolutions, semver policies, eligibility traces, and checkpoint backward compatibility [CHANGELOG.md:1-100]().

#### Core Components Summary
| Component | Responsibility | Primary File |
| :--- | :--- | :--- |
| **`SpikingNetwork`** | Orchestrates the LIF and Izhikevich banks during a `step` [README.md:29-37](). | `src/engine.rs` |
| **`NeuroModulators`** | Manages Dopamine, Serotonin, Acetylcholine, and Norepinephrine [README.md:23-23](). | `src/modulators.rs` |
| **`LifNeuron`** | Standard Leaky Integrate-and-Fire implementation [README.md:33-33](). | `src/lif.rs` |
| **`IzhikevichNeuron`**| Computationally efficient dynamical system for firing patterns [README.md:34-34](). | `src/izhikevich.rs` |
| **`SparseGifHiddenLayer`**| Structure-of-arrays bank of GIF neurons with CSR fan-in [README.md:49-57](). | `src/gif_layer.rs` |

Sources: [src/lib.rs:79-107](), [README.md:13-78]()
