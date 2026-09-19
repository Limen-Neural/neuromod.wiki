<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Core Engine: SpikingNetwork

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/engine.rs](src/engine.rs)
- [src/lib.rs](src/lib.rs)

</details>



The `SpikingNetwork` is the central orchestrator of the `neuromod` crate [src/lib.rs:3-5](). It implements a topology-neutral design, meaning it does not enforce a specific connection graph (like a grid or a fully connected layer) upon initialization. Instead, it provides a "blank slate" of dual neuron banks—**Leaky Integrate-and-Fire (LIF)** and **Izhikevich**—and manages their state transitions, neuromodulation, and plasticity through a unified step contract [src/engine.rs:3-16]().

### Dual-Bank Architecture

The engine maintains two distinct populations of neurons that serve different computational roles. The LIF bank handles the primary input processing and learning, while the Izhikevich bank provides complex dynamical spiking patterns driven by the network's aggregate state [src/engine.rs:5-8]().

| Component | Code Entity | Role |
| :--- | :--- | :--- |
| **Primary Bank** | `neurons: Vec<LifNeuron>` [src/engine.rs:6]() | Input integration, predictive coding, and STDP learning. |
| **Secondary Bank** | `iz_neurons: Vec<IzhikevichNeuron>` [src/engine.rs:7]() | Dynamical output driven by mean LIF potential and dopamine. |
| **Modulators** | `modulators: NeuroModulators` [src/engine.rs:8]() | Global chemical signals (DA, 5-HT, ACh, NE) affecting parameters. |
| **State** | `predictive_state: Vec<f32>` | Moving average of inputs used to calculate "surprise." |

**System Mapping: Orchestration Logic**

```mermaid
graph TD
    subgraph "SpikingNetwork [src/engine.rs]"
        SN_NEW["SpikingNetwork::with_dimensions()"]
        SN_STEP["SpikingNetwork::step()"]
        SN_RNG["SpikingNetwork::step_with_rng()"]
    end

    subgraph "Neuron Banks"
        LIF["LifNeuron [src/lif.rs]"]
        IZH["IzhikevichNeuron [src/izhikevich.rs]"]
    end

    subgraph "Chemical Control"
        MOD["NeuroModulators [src/modulators.rs]"]
    end

    SN_NEW -->|"initializes"| LIF
    SN_NEW -->|"initializes"| IZH
    SN_STEP -->|"reads/updates"| MOD
    SN_STEP -->|"integrates"| LIF
    SN_STEP -->|"drives"| IZH
    SN_RNG -->|"injects_rng"| LIF
```
Sources: [src/engine.rs:3-26](), [src/lib.rs:30-34]()

---

### The Step Contract and Error Boundaries

The engine operates on a discrete-time basis via the `step` and `step_with_rng` methods [src/lib.rs:29-31](). This method acts as a failure-atomic transaction: input validation runs preflight before any mutation occurs, ensuring that invalid stimuli or non-finite modulators leave the network state untouched [src/engine.rs:116-171]().

- **Input Validation**: `validate_step_inputs` checks that `stimuli.len()` matches `num_channels`, scanning for non-finite values (`NonFiniteClass::Nan`, `NonFiniteClass::PosInfinity`, `NonFiniteClass::NegInfinity`) and checking modulator fields (`ModulatorField`) [src/engine.rs:122-184]().
- **Predictive Coding**: The engine maintains an internal `predictive_state` for each channel using `PRED_ALPHA` and `PRED_ERR_WEIGHT` to compute surprise [src/engine.rs:40-42]().
- **Determinism**: The only live stochastic work in `step` is Bernoulli encoding of input spike times [src/engine.rs:22-26](). Callers can inject an RNG via `step_with_rng` for reproducible execution [src/lib.rs:29-31]().

**System Mapping: Data Flow and Validation**

```mermaid
graph LR
    INPUT["stimuli: &[f32]"] --> VALIDATE["validate_step_inputs [src/engine.rs:161]"]
    VALIDATE -->|"StepError"| ERR["Return Err(StepError) Atomic No-op"]
    VALIDATE -->|"Ok"| PRED["Predictive Coding EMA"]
    PRED --> INTEGRATE["LIF Bank Integration"]
    INTEGRATE --> STDP["Dopamine-Gated STDP"]
    STDP --> IZH_DRIVE["Izhikevich Bank Drive"]
    IZH_DRIVE --> OUTPUT["Result<Vec<usize>, StepError>"]
```
Sources: [src/engine.rs:116-184](), [src/lib.rs:29-31]()

---

### Child Pages

For detailed technical specifications of the engine's sub-systems, refer to the following pages:

#### [The Step Lifecycle](#2.1)
A deep dive into the pipeline of `SpikingNetwork::step()` / `step_with_rng()`. This covers preflight validation, modulator-driven LIF retuning, predictive coding / surprise, Bernoulli input encoding, LIF integration and lateral inhibition, dopamine-gated eligibility-trace STDP, L1 weight renormalization (`WEIGHT_BUDGET`), Izhikevich bank drive, and spike collection. For details, see [The Step Lifecycle](#2.1).
- **Key Symbols**: `apply_stdp`, `WEIGHT_BUDGET`, `PRED_ALPHA`, `validate_step_inputs`.

#### [LIF Neuron Bank](#2.2)
Details the `LifNeuron` struct (`membrane_potential`, `decay_rate`, `threshold`, `base_threshold`, `weights`, `last_spike_time`, `eligibility`), hard reset mechanics, lateral inhibition, and `PoissonEncoder` (`encode` / `encode_with_rng`). For details, see [LIF Neuron Bank](#2.2).
- **Key symbols**: `LifNeuron`, `PoissonEncoder`, `check_fire`.

#### [Izhikevich Neuron Bank](#2.3)
Explains the secondary bank of `IzhikevichNeuron` units governed by the two-equation dynamical system (`v`, `u`), factory constructors (regular spiking, bursting, fast spiking, chattering, low-threshold), half-step Euler integration, and engine drive from mean LIF potential plus dopamine. For details, see [Izhikevich Neuron Bank](#2.3).
- **Key symbols**: `IzhikevichNeuron`, `v`, `u`.

#### [Error Handling, Validation, and Determinism](#2.4)
Covers `StepError` variants (`InputLenMismatch`, `NonFiniteStimulus`, `NonFiniteModulator`, `StepCounterExhausted`), `NonFiniteClass`, `ModulatorField`, the failure-atomic no-op guarantee, caller-injected RNG policy from `docs/rng.md`, reproducible replay, and the wasm-js entropy feature. For details, see [Error Handling, Validation, and Determinism](#2.4).
- **Key symbols**: `StepError`, `NonFiniteClass`, `ModulatorField`.

Sources: [src/engine.rs:38-156](), [src/lib.rs:17-32]()
