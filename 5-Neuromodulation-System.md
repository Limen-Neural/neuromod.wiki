<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Neuromodulation System

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [examples/basic.rs](examples/basic.rs)
- [src/izhikevich.rs](src/izhikevich.rs)
- [src/modulators.rs](src/modulators.rs)

</details>



The `neuromod` crate implements a biologically grounded neuromodulation framework that dynamically adjusts network behavior based on four primary chemical signals: **Dopamine**, **Serotonin**, **Acetylcholine**, and **Norepinephrine**. Unlike static neural networks, this system allows the `SpikingNetwork` to alter its synaptic sensitivity and firing thresholds in real-time, facilitating reward-modulated learning and state-dependent processing [src/modulators.rs:1-12]().

As a parent page, this document provides a high-level architectural overview of the neuromodulation framework. For deep technical details, refer to the child pages covering the signal pipeline and reward interface.

### Core Modulators and Homeostasis

The system tracks four scalar values in `NeuroModulators`, each representing the concentration of a specific neuromodulator. To maintain biological plausibility, these levels are not permanent; they undergo exponential decay toward zero during every network cycle, representing natural metabolic clearing [src/modulators.rs:43-46]().

| Modulator | Role in System | Decay Constant | Code Symbol |
| :--- | :--- | :--- | :--- |
| **Dopamine** | Reward, learning reinforcement, and Izhikevich drive. | 0.95 | `DOPAMINE_DECAY` [src/modulators.rs:43-43]() |
| **Serotonin** | Stability, mood, and gain control. | 0.92 | `SEROTONIN_DECAY` [src/modulators.rs:44-44]() |
| **Acetylcholine** | Focus, attention, and signal-to-noise ratio. | 0.99 | `ACETYLCHOLINE_DECAY` [src/modulators.rs:45-45]() |
| **Norepinephrine** | Arousal, stress, and emergency response. | 0.90 | `NOREPINEPHRINE_DECAY` [src/modulators.rs:46-46]() |

Sources: [src/modulators.rs:43-46]()

### Neuromodulation Signal Mapping

The following diagram illustrates how external environmental or hardware signals are transformed into the internal `NeuroModulators` state via the `SignalProfile` struct [src/modulators.rs:48-115]().

**Neuromodulator Signal Pipeline**
```mermaid
graph TD
    subgraph "External Input Space"
        TS["thermal_signal"]
        PS["power_signal"]
        TH["throughput_signal"]
        TI["timing_signal"]
    end

    subgraph "Code Entity: SignalProfile"
        SP["SignalProfile"]
        SP_DEF["default()"]
    end

    subgraph "Code Entity: NeuroModulators"
        NM["NeuroModulators"]
        DA["dopamine"]
        SE["serotonin"]
        AC["acetylcholine"]
        NE["norepinephrine"]
        FS["from_signals()"]
    end

    TS & PS & TH & TI --> SP
    SP_DEF -.-> SP
    SP -- "invokes" --> FS
    FS -- "populates" --> NM
    NM --> DA
    NM --> SE
    NM --> AC
    NM --> NE
```
Sources: [src/modulators.rs:48-142]()

---

### Functional Components

The neuromodulation system is divided into two primary functional areas: the signal pipeline that manages modulator levels, and the reward interface that allows external logic to influence those levels.

#### 1. API and Signal Pipeline
The `NeuroModulators` struct provides the central API for the `SpikingNetwork`. It includes constructors like `from_signals()`, which uses a `SignalProfile` to normalize raw inputs into the `0.0..=1.0` range [src/modulators.rs:48-115](). It also exposes state query helpers such as `is_aroused()` or `is_focused()` to allow high-level logic to react to the network's chemical state.

For a deep dive into the math behind signal scaling, decay constants, state queries, and the `apply_neuromodulation()` mapping function, see:
* **[NeuroModulators API and Signal Pipeline](#5.1)**

#### 2. Reward Interface
To keep the core engine domain-agnostic, `neuromod` defines generic reward abstractions [src/modulators.rs:1-12](). This allows downstream applications (like robotics or financial simulators) to define their own reward logic—transforming an observation into a dopamine signal—without modifying the library's internal source code.

For details on implementing custom rewards and using reference reward implementations, see:
* **[Reward Interface: GenericReward and Observation](#5.2)**

---

### System Integration

The `NeuroModulators` state is passed as an argument to the `SpikingNetwork::step` function. During each tick, the engine uses these levels to scale synaptic weights and shift the firing thresholds of neuron banks, effectively changing the operational dynamics of the network based on its current chemical environment.

**Engine Modulation Flow**
```mermaid
graph LR
    subgraph "Input Space"
        M["NeuroModulators"]
        O["Observation"]
    end

    subgraph "Code Entity: src/modulators.rs"
        GR["GenericReward trait"]
        AR["apply_reward()"]
        AN["apply_neuromodulation()"]
    end

    subgraph "Code Entity: src/lib.rs"
        SN["SpikingNetwork"]
        STEP["step()"]
    end

    O --> GR
    GR --> AR
    AR --> M
    M -- "passed to" --> STEP
    STEP -- "calls" --> AN
    AN -- "adjusts" --> W["Synaptic Weights"]
    AN -- "adjusts" --> T["Firing Thresholds"]
```
Sources: [src/modulators.rs:1-12](), [examples/basic.rs:19-30]()
