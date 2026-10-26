<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [README.md](README.md)
- [src/engine.rs](src/engine.rs)
- [src/lib.rs](src/lib.rs)

</details>



This page provides technical definitions for codebase-specific terms, biological concepts, and architectural components within the `neuromod` library. It serves as a reference for engineers onboarding to the Limen-Neural ecosystem.

## Core Engine Terms

### SpikingNetwork
The central orchestrator and simulation engine. It is "topology-neutral," meaning it does not enforce a specific connectivity graph (e.g., layers or grids) upon initialization [README.md:14-17](). It manages two distinct banks of neurons: a primary **LIF** bank and a secondary **Izhikevich** bank [src/lib.rs:24-31]().
*   **Source:** [src/engine.rs:35-50]()

### Step Contract
The formal execution requirement for the `SpikingNetwork::step` method. It requires a slice of `f32` stimuli matching the `num_channels` count and returns a `Result<Vec<usize>, StepError>` containing the indices of LIF neurons that fired [src/engine.rs:130-135]().
*   **Source:** [src/engine.rs:88-140]()

### Lateral Inhibition
A mechanism implemented during the `step` lifecycle where, if any LIF neuron fires, a small negative charge is applied to all non-firing neurons in the same bank to prevent runaway excitation [src/engine.rs:42-42]().
*   **Source:** [src/engine.rs:42-42]()

### Predictive Coding / Surprise
The engine maintains a `predictive_state` using an Exponential Moving Average (EMA) of input stimuli. The "surprise" or prediction error is the absolute difference between the current stimulus and this state, which is integrated into the neurons to favor novel inputs [src/engine.rs:40-41]().
*   **Source:** [src/engine.rs:40-41]()

**Engine Data Flow:**
```mermaid
graph TD
    subgraph "Natural Language Space"
        STIM_RAW["Raw Input Signals"]
        MOD_RAW["Chemical States"]
    end

    subgraph "Code Entity Space: SpikingNetwork::step [src/engine.rs:130]"
        VAL["validate_step_inputs [src/engine.rs:161]"]
        PRED_STATE["predictive_state (EMA) [src/engine.rs:200]"]
        LIF_INTEGRATE["LifNeuron::integrate [src/lif.rs:108]"]
        LAT_INH["apply_lateral_inhibition [src/engine.rs:219]"]
        STDP_APPLY["apply_stdp_dopamine_gated [src/engine.rs:233]"]
        IZH_DRIVE["izhikevich_bank update [src/engine.rs:261]"]
    end

    STIM_RAW --> VAL
    MOD_RAW --> VAL
    VAL --> PRED_STATE
    PRED_STATE --> LIF_INTEGRATE
    LIF_INTEGRATE --> LAT_INH
    LAT_INH --> STDP_APPLY
    STDP_APPLY --> IZH_DRIVE
    IZH_DRIVE --> OUT["Vec<usize> (LIF Spikes)"]
```
*   **Sources:** [src/engine.rs:161-270](), [src/lif.rs:100-128]()

---

## Neuron Models

### LIF (Leaky Integrate-and-Fire)
The primary computational unit of the engine. It simulates an RC circuit where the membrane potential integrates charge and leaks over time [src/lif.rs:61-65]().
*   **Implementation:** `LifNeuron` [src/lif.rs:67-84]()
*   **Key Methods:** `integrate()` [src/lif.rs:108-114](), `check_fire()` [src/lif.rs:120-128]()

### Izhikevich Neuron
A biologically plausible 2D dynamical system that can reproduce various firing patterns (regular spiking, bursting, etc.) with low computational cost [src/izhikevich.rs:13-21]().
*   **Implementation:** `IzhikevichNeuron` [src/izhikevich.rs:23-35]()
*   **Factory Methods:** `new_regular_spiking()`, `new_bursting()`, `new_fast_spiking()`, `new_chattering()`, `new_low_threshold()` [src/izhikevich.rs:40-121]()

### GIF (Generalized Integrate-and-Fire)
A neuron model that extends the basic integrate-and-fire with spike-triggered adaptation, allowing for more complex firing patterns and dynamics. It uses a soft reset mechanism [src/gif.rs:1-10]().
*   **Implementation:** `GifNeuron` [src/gif.rs:12-23](), `GifParams` [src/gif.rs:25-40]()
*   **Key Methods:** `integrate()` [src/gif.rs:100-108](), `check_for_spike()` [src/gif.rs:110-120]()

### Hodgkin-Huxley (HH)
The "gold standard" biophysical model. It explicitly models ion channel gating variables ($m, h, n$) and sodium/potassium currents [src/hodgkin_huxley.rs:1-24]().
*   **Implementation:** `HodgkinHuxleyNeuron` [src/hodgkin_huxley.rs:32-64]()
*   **Integration:** 4th-order Runge-Kutta (RK4) [src/hodgkin_huxley.rs:215-248]()

### FitzHugh-Nagumo (FHN)
A 2D reduction of the Hodgkin-Huxley model, acting as a relaxation oscillator [src/fitzhugh_nagumo.rs:1-6]().
*   **Implementation:** `FitzHughNagumoNeuron` [src/fitzhugh_nagumo.rs:27-38]()

**Neuron Model Hierarchy:**
```mermaid
graph TD
    subgraph "Engine Space (Wired)"
        LIF["LifNeuron [src/lif.rs]"]
        IZH["IzhikevichNeuron [src/izhikevich.rs]"]
    end

    subgraph "Standalone Space (Research)"
        HH["HodgkinHuxleyNeuron [src/hodgkin_huxley.rs]"]
        FHN["FitzHughNagumoNeuron [src/fitzhugh_nagumo.rs]"]
        LAP["LapicqueNeuron [src/lapicque.rs]"]
        GIF["GifNeuron [src/gif.rs]"]
    end

    SN["SpikingNetwork [src/engine.rs]"] --- LIF
    SN --- IZH
```
*   **Sources:** [src/lib.rs:28-38](), [CHANGELOG.md:33-34]()

---

## Sparse GIF Hidden Layer

### SparseGifHiddenLayer
A specialized structure-of-arrays (SoA) bank of GIF neurons designed for batched execution. It is a layer abstraction, not an engine bank, and manages its own sparse fan-in topology [README.md:49-51]().
*   **Implementation:** `SparseGifHiddenLayer` [src/gif_layer.rs:100-115]()
*   **Configuration:** `SparseGifLayerConfig` [src/gif_layer.rs:30-50]()
*   **Key Methods:** `new()` [src/gif_layer.rs:120-122](), `run()` [src/gif_layer.rs:240-242]()

### SoA (Structure-of-Arrays)
An optimization technique where neuron state variables (e.g., `membrane`, `adaptation`, `last_spike_time`) are stored in separate parallel `Vec`s, indexed by neuron, rather than a `Vec<GifNeuron>` [README.md:53-54](). This improves cache locality for batched operations.
*   **Source:** [README.md:53-54]()

### CSR (Compressed Sparse Row)
The data structure used to represent the sparse fan-in topology of the `SparseGifHiddenLayer`. It stores `(offsets, sources, weights)` to efficiently represent connections where most possible connections are absent [README.md:55-55]().
*   **Source:** [README.md:55-55]()

**Sparse GIF Layer Architecture:**
```mermaid
graph TD
    CFG["SparseGifLayerConfig [src/gif_layer.rs:30]"]
    RNG_SEED["seed: u64 [src/gif_layer.rs:36]"]
    TOPOLOGY_GEN["generate_csr_topology [src/gif_layer.rs:150]"]
    LAYER["SparseGifHiddenLayer [src/gif_layer.rs:100]"]
    INPUT_TRAIN["Vec<Vec<f32>> (Input Spike Train)"]
    RUN_METHOD["layer.run() [src/gif_layer.rs:240]"]
    SOA_MEM["membrane: Vec<f32> [src/gif_layer.rs:102]"]
    SOA_ADAPT["adaptation: Vec<f32> [src/gif_layer.rs:103]"]
    SOA_LAST_SPIKE["last_spike_time: Vec<i64> [src/gif_layer.rs:104]"]
    CSR_OFFSETS["csr_offsets: Vec<usize> [src/gif_layer.rs:105]"]
    CSR_SOURCES["csr_sources: Vec<usize> [src/gif_layer.rs:106]"]
    CSR_WEIGHTS["csr_weights: Vec<f32> [src/gif_layer.rs:107]"]
    GIF_PARAMS["params: GifParams [src/gif_layer.rs:108]"]
    SPIKE_RASTER["SpikeRaster [src/gif_layer.rs:60]"]

    CFG --> LAYER
    RNG_SEED --> TOPOLOGY_GEN
    TOPOLOGY_GEN --> CSR_OFFSETS
    TOPOLOGY_GEN --> CSR_SOURCES
    TOPOLOGY_GEN --> CSR_WEIGHTS
    LAYER --> SOA_MEM
    LAYER --> SOA_ADAPT
    LAYER --> SOA_LAST_SPIKE
    LAYER --> CSR_OFFSETS
    LAYER --> CSR_SOURCES
    LAYER --> CSR_WEIGHTS
    LAYER --> GIF_PARAMS
    INPUT_TRAIN --> RUN_METHOD
    RUN_METHOD --> LAYER
    LAYER --> SPIKE_RASTER
```
*   **Sources:** [src/gif_layer.rs:30-242](), [README.md:53-55]()

---

## Plasticity and Learning

### STDP (Spike-Timing-Dependent Plasticity)
A biological learning rule where synaptic weights are adjusted based on the millisecond-scale timing of pre-synaptic and post-synaptic spikes [src/hebbian.rs:1-10]().
*   **LTP (Long-Term Potentiation):** Weight increase when pre-spikes occur before post-spikes [src/rm_stdp.rs:17-18]().
*   **LTD (Long-Term Depression):** Weight decrease when post-spikes occur before pre-spikes [src/rm_stdp.rs:19-20]().

### R-STDP (Reward-Modulated STDP)
An extension of STDP where weight changes are gated or scaled by a third signal, typically dopamine [src/rm_stdp.rs:1-15]().
*   **Eligibility Trace:** A temporary "memory" of a spike coincidence that decays over time, waiting for a reward signal to trigger a weight update [src/rm_stdp.rs:38-43]().

### Weight Budget
A normalization constraint where the sum of all synaptic weights for a single LIF neuron is targeted to a constant (default: 2.0) to maintain network stability [src/engine.rs:39-39]().
*   **Source:** [src/engine.rs:39-39]()

---

## Neuromodulation System

### NeuroModulators
A struct containing the levels of four key chemical signals that influence network dynamics [src/modulators.rs:99-105]():
1.  **Dopamine:** Controls the learning rate and reward state [src/modulators.rs:135]().
2.  **Serotonin:** Represents stability and mood [src/modulators.rs:150-151]().
3.  **Acetylcholine:** Influences focus and neuron decay rates [src/modulators.rs:153]().
4.  **Norepinephrine:** Signals arousal, stress, and increases firing thresholds [src/modulators.rs:148]().

### SignalProfile
Configuration used to map raw external signals (thermal, power, throughput, timing) into normalized `NeuroModulators` levels [src/modulators.rs:23-36]().
*   **Hardware Calibrated:** A preset profile for legacy hardware integration (e.g., thermal threshold at 83.0) [src/modulators.rs:53-62]().

### GenericReward
A trait that allows downstream crates to implement custom reward shaping logic (via the `Observation` struct) without modifying the core `neuromod` library [src/modulators.rs:79-82]().

---

## Ecosystem Acronyms

| Acronym | Meaning | Context |
| :--- | :--- | :--- |
| **SNN** | Spiking Neural Network | The primary technology of the library [src/lib.rs:1](). |
| **MSRV** | Minimum Supported Rust Version | Currently **1.99.0** [README.md:83](). |
| **LTP/LTD** | Long-Term Potentiation / Long-Term Depression | Types of synaptic plasticity [src/rm_stdp.rs:17-20](). |
| **GHCR** | GitHub Container Registry | Hosting for example runtime images (removed in 0.6.0) [CHANGELOG.md:9](). |
| **ADR** | Architecture Decision Record | Formal design documents located in `docs/` [src/lib.rs:31-31](). |
| **SARIF** | Static Analysis Results Interchange Format | A JSON-based format for static analysis tools to report their results, used in CI for security auditing [README.md:165](). |

*   **Sources:** [README.md:83](), [src/lib.rs:1-15](), [src/modulators.rs:1-13](), [CHANGELOG.md:9-13]()
