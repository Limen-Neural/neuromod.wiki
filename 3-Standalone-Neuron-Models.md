<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Standalone Neuron Models

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/fitzhugh_nagumo.rs](src/fitzhugh_nagumo.rs)
- [src/gif.rs](src/gif.rs)
- [src/hodgkin_huxley.rs](src/hodgkin_huxley.rs)

</details>



The `neuromod` crate provides four research-grade neuron models as standalone entities. While the core `SpikingNetwork` engine primarily utilizes `LifNeuron` and `IzhikevichNeuron` banks, these standalone models are designed for research, comparative analysis, and specialized simulations outside the primary engine lifecycle.

### Model Comparison Overview

The standalone models range from the historically significant Lapicque model to the biophysically detailed Hodgkin-Huxley model.

| Model | Class | Complexity | Key Feature |
| :--- | :--- | :--- | :--- |
| **Lapicque** | `LapicqueNeuron` | Minimal | 1907 original Integrate-and-Fire. |
| **GIF** | `GifNeuron` | Moderate | Soft reset and spike-triggered adaptation. |
| **FitzHugh-Nagumo** | `FitzHughNagumoNeuron` | Moderate | 2D relaxation oscillator (excitable/oscillatory). |
| **Hodgkin-Huxley** | `HodgkinHuxleyNeuron` | High | Biophysical gold standard (ion channel gating). |

Sources: [src/hodgkin_huxley.rs:1-87](), [src/fitzhugh_nagumo.rs:1-38](), [src/gif.rs:1-97]()

---

### Biophysical and Oscillator Models

These models focus on the dynamical systems and biophysical properties of neural membranes, utilizing higher-order integration (such as RK4 sub-stepping) rather than simple discrete steps.

#### Hodgkin-Huxley and FitzHugh-Nagumo Models
The **Hodgkin-Huxley** model explicitly simulates Na⁺, K⁺, and leak currents using voltage-gated ion channels [src/hodgkin_huxley.rs:1-7](). It supports voltage conventions via `VoltageConvention` [src/hodgkin_huxley.rs:28-36]() and temperature scaling via Q₁₀ [src/hodgkin_huxley.rs:18-19](). 

The **FitzHugh-Nagumo** model is a 2D reduction of Hodgkin-Huxley, capturing essential dynamics like the refractory period and spontaneous oscillation using a fast activator `v` and a slow recovery variable `w` [src/fitzhugh_nagumo.rs:1-12]().

For implementation details, gating variables, rate functions, and nullcline analysis, see **[Hodgkin-Huxley and FitzHugh-Nagumo Models](#3.1)**.

Sources: [src/hodgkin_huxley.rs:28-87](), [src/fitzhugh_nagumo.rs:22-38]()

#### Code Entity Mapping: Biophysical Models
This diagram maps biophysical mathematical concepts to their corresponding Rust structs and methods.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Ion Channel Gating"]
        B["Relaxation Oscillator"]
        C["Squid Giant Axon"]
        D["Excitable Regime"]
    end

    subgraph "Code Entity Space (neuromod)"
        A --> HH["HodgkinHuxleyNeuron"]
        B --> FHN["FitzHughNagumoNeuron"]
        C --> HHNEW["HodgkinHuxleyNeuron::new"]
        D --> FHNEX["FitzHughNagumoNeuron::new"]
    end

    HH --- HHDER["derivatives"]
    FHN --- FHNREST["resting_state"]
```
Sources: [src/hodgkin_huxley.rs:38-51](), [src/hodgkin_huxley.rs:156-168](), [src/fitzhugh_nagumo.rs:27-38](), [src/fitzhugh_nagumo.rs:46-58]()

---

### Integrate-and-Fire Variants

These models are discrete-time abstractions suitable for simulations where individual ion channel dynamics are less critical than spike timing and adaptation.

#### Lapicque and GIF Models
The **Lapicque** model implements the classic 1907 RC circuit integrate-and-fire abstraction with membrane leak and threshold checking.

The **Generalized Integrate-and-Fire (GIF)** model extends this architecture with an adaptation variable `w` governed by `GifParams` [src/gif.rs:66-97](). This variable provides a hyperpolarizing pull and raises the effective threshold after spikes, utilizing a "soft reset" via `reset_ratio` that preserves supra-threshold drive by subtracting a fraction of the threshold rather than clamping to zero [src/gif.rs:1-25]().

For details on adaptation decay, soft reset ratios, and threshold modulation, see **[Lapicque and GIF Models](#3.2)**.

Sources: [src/gif.rs:1-150]()

#### Code Entity Mapping: IAF Models
This diagram associates Integrate-and-Fire logic with the API provided in the `gif` module.

```mermaid
graph TD
    subgraph "Natural Language Space"
        E["Spike-Triggered Adaptation"]
        F["Soft Reset"]
        G["Effective Threshold"]
        H["Membrane Leak"]
    end

    subgraph "Code Entity Space (neuromod)"
        E --> GIFP["GifParams"]
        F --> GIFCHK["check_for_spike"]
        G --> GIFEFF["effective_threshold"]
        H --> GIFINT["integrate"]
    end

    GIFP --- GIFNEUR["GifNeuron"]
    GIFINT --- GIFPARAM["GifParams::integrate"]
```
Sources: [src/gif.rs:66-97](), [src/gif.rs:114-150]()

---

### Standalone Plasticity Support

While these neurons are standalone entities, their states and firing properties can be analyzed alongside crate primitives or integrated into custom wrappers. The shared parameter blocks (such as `GifParams`) and dynamical equations ensure numerical consistency between single-neuron instances and structured hidden layers.

Sources: [src/gif.rs:66-97]()
