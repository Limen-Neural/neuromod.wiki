<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Plasticity and Learning

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [benches/README.md](benches/README.md)
- [benches/stdp_bench.rs](benches/stdp_bench.rs)
- [examples/rstdp_demo.rs](examples/rstdp_demo.rs)
- [src/hebbian/classical.rs](src/hebbian/classical.rs)
- [src/hebbian/mod.rs](src/hebbian/mod.rs)
- [src/lapicque.rs](src/lapicque.rs)
- [src/rm_stdp.rs](src/rm_stdp.rs)

</details>



The `neuromod` crate implements two primary plasticity sub-systems: **Classical Hebbian STDP** and **Reward-Modulated STDP (R-STDP)**. These systems provide the biological basis for learning by adjusting synaptic weights based on the relative timing of spikes and the presence of neuromodulatory signals.

The architecture is split between the `hebbian` module, which provides pure timing-based rules, and the `rm_stdp` module, which introduces eligibility traces and reward-based scaling.

### System Overview

| Sub-system | Module | Primary Mechanism | Modulator Gated? |
| :--- | :--- | :--- | :--- |
| **Classical STDP** | `hebbian` | Spike timing difference ($\Delta t$) | No |
| **R-STDP** | `rm_stdp` | Eligibility traces + Dopamine | Yes |

### Mapping Concepts to Code

```mermaid
graph TD
    subgraph "Natural Language Space"
        Hebb["Hebbian Learning"]
        Reward["Reward Modulation"]
        Trace["Memory Trace"]
        Stability["Weight Stability"]
    end

    subgraph "Code Entity Space"
        AP["apply_classical_stdp"]
        SP["StdpParams"]
        ET["EligibilityTrace"]
        RM["RmStdpConfig"]
        SN["SpikingNetwork::apply_stdp"]
        CONST["RM_STDP_A_MINUS"]
    end

    Hebb --> AP
    Hebb --> SP
    Reward --> RM
    Reward --> SN
    Trace --> ET
    Stability --> CONST
    
    AP -.-> SN
    SP -.-> RM
```
**Sources:** [src/hebbian/mod.rs:1-10](), [src/rm_stdp.rs:1-24](), [src/rm_stdp.rs:22-24]()

---

## Classical STDP and HebbianIzhikevichNetwork

Classical Spike-Timing-Dependent Plasticity (STDP) implements the unmodulated foundation of learning. It follows the principle that if a pre-synaptic neuron fires just before a post-synaptic neuron, the connection is strengthened (Long-Term Potentiation, LTP). Conversely, if the post-synaptic neuron fires before the pre-synaptic input, the connection is weakened (Long-Term Depression, LTD).

### Core Components
*   **`apply_classical_stdp`**: The pure mathematical implementation of the STDP rule using exponential decay functions [src/hebbian/classical.rs:53-68]().
*   **`StdpParams`**: Configuration for LTP/LTD amplitudes (`a_plus`, `a_minus`) and time constants (`tau_plus`, `tau_minus`) [src/hebbian/classical.rs:19-32]().
*   **`HebbianIzhikevichNetwork`**: A standalone network implementation using `IzhikevichNeuron` banks that demonstrates weight updates in a discrete loop [src/hebbian/classical.rs:75-80]().

For implementation details, parameter configurations, and the `hebbian_learning` example walkthrough, see **[Classical STDP and HebbianIzhikevichNetwork](#6.1)**.

**Sources:** [src/hebbian/classical.rs:1-108]()

---

## Reward-Modulated STDP (R-STDP) and Eligibility Traces

R-STDP extends classical plasticity by making weight changes dependent on a global reward signal (typically Dopamine). This allows the network to bridge the temporal gap between spike timing coincidences and subsequent reward delivery.

### Mechanism Architecture
The system uses an **Eligibility Trace** to retain recent pre/post spike timing coincidences:
1.  **Coincidence Accumulation**: Each synapse maintains an `EligibilityTrace` that accumulates spike timing correlation.
2.  **Decay**: Traces decay exponentially over time via `decay()` [src/rm_stdp.rs:60-74]().
3.  **Dopamine Gating**: Per ADR 002, the live engine wires eligibility traces directly into `SpikingNetwork::apply_stdp`. Traces accumulate continuously on spike activity regardless of dopamine, while reward arrival converts the active traces into permanent weight changes.

For details on `EligibilityTrace`, `RmStdpConfig`, weight bounds, and checkpoint compatibility, see **[Reward-Modulated STDP and Eligibility Traces](#6.2)**.

**Sources:** [src/rm_stdp.rs:1-134]()

---

## Plasticity Data Flow

The following diagram illustrates how spike timings and modulators interact to drive weight updates across the engine.

```mermaid
sequenceDiagram
    participant Pre as Pre-Synaptic Neuron
    participant Post as Post-Synaptic Neuron
    participant Trace as EligibilityTrace
    participant Net as SpikingNetwork

    Pre->>Post: Spike Event
    Net->>Trace: accumulate() coincidence
    loop Every Step
        Trace->>Trace: decay()
    end
    Net->>Net: apply_stdp() with Dopamine
    Note right of Net: Weight += Reward * Trace * LearningRate
```

### Performance Targets
Plasticity operations are optimized for high-frequency updates and measured in the `stdp_bench.rs` suite:
*   **STDP update**: Target < 50 ns per synapse [benches/README.md:123]().
*   **LIF step (inc. STDP)**: Target < 1 µs per neuron [benches/README.md:124]().
*   **Eligibility Trace decay**: Implemented as an optimized exponential decay factor [benches/README.md:103]().

**Sources:** [benches/README.md:119-153](), [src/hebbian/classical.rs:59-67](), [src/rm_stdp.rs:60-74](), [benches/stdp_bench.rs:37-104]()
