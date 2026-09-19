<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Architecture Decision Records and Design Docs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.deepsource.toml](.deepsource.toml)
- [docs/adr/001-traits-in-neuromod.md](docs/adr/001-traits-in-neuromod.md)
- [docs/adr/002-wire-eligibility-traces.md](docs/adr/002-wire-eligibility-traces.md)
- [docs/neuromod-boundary-matrix.md](docs/neuromod-boundary-matrix.md)
- [docs/org-modularization.md](docs/org-modularization.md)
- [docs/rng.md](docs/rng.md)
- [docs/signal-units.md](docs/signal-units.md)

</details>



This page documents the formal design decisions, organizational standards, and architectural boundaries governing the `neuromod` crate. These documents ensure that the library remains a pure, domain-agnostic computation engine while serving as the foundational layer for the broader Limen-Neural ecosystem.

## ADR 001: Shared Traits in neuromod

Architecture Decision Record (ADR) 001 establishes that `neuromod` serves as the canonical host for all shared traits within the Limen-Neural ecosystem. This decision centralizes the core interfaces for neurons, networks, modulators, and rewards to prevent interface drift and reduce repository overhead [docs/adr/001-traits-in-neuromod.md:21-25]().

### Rationale for Centralization
A dedicated `limen-traits` repository was rejected to avoid the friction of managing an additional release cadence and repository for a relatively thin set of contracts [docs/adr/001-traits-in-neuromod.md:37-38](). By hosting traits in `neuromod`, the library provides the natural home for contracts describing the dynamics it implements [docs/adr/001-traits-in-neuromod.md:25-26]().

### Design Logic: Trait Placement
The diagram below illustrates the relationship between the shared traits defined in `neuromod` and their consumption by the wider ecosystem.

**Trait Distribution and Implementation**
```mermaid
graph TD
    subgraph "neuromod_(Core_Library)"
        TR_GR["trait GenericReward"]
        TR_NE["Future: Neuron Traits"]
        TR_NW["Future: Network Traits"]
        
        IMPL_SN["struct SpikingNetwork"]
        IMPL_LIF["struct LifNeuron"]
        
        IMPL_SN -- "implements" --> TR_NW
        IMPL_LIF -- "implements" --> TR_NE
    end

    subgraph "Downstream_Crates"
        PL["plasticity-lab"]
        BD["brainstem-daemon"]
        LC["limbic-critic"]
        
        PL -- "depends on" --> TR_NW
        BD -- "depends on" --> TR_NW
        LC -- "implements" --> TR_GR
    end
```
**Sources:** [docs/adr/001-traits-in-neuromod.md:21-34](), [docs/org-modularization.md:16-21]()

---

## ADR 002: Wire Eligibility Traces into the Engine

ADR 002 formalizes the decision to fully integrate `EligibilityTrace` and `RmStdpConfig` into the `SpikingNetwork` engine's learning path, rather than demoting them to experimental status [docs/adr/002-wire-eligibility-traces.md:26-27](). This closes an "honesty gap" where the public API promised reward-modulated STDP (R-STDP) but the engine only delivered dopamine-gated direct STDP [docs/adr/002-wire-eligibility-traces.md:11-13]().

### Implementation Details
*   `LifNeuron` now includes `eligibility: Vec<EligibilityTrace>`, one for each input channel [docs/adr/002-wire-eligibility-traces.md:30-31]().
*   `SpikingNetwork` holds an `stdp_config: RmStdpConfig` to manage trace time constants, reward learning rates, and weight bounds [docs/adr/002-wire-eligibility-traces.md:32-33]().
*   `SpikingNetwork::apply_stdp` decays and accumulates traces every step, regardless of dopamine levels. Dopamine now gates only the conversion of the trace into a weight change [docs/adr/002-wire-eligibility-traces.md:34-35]().
*   Trace accumulation is event-gated, meaning a coincidence is recorded only when a pre- or post-synaptic spike occurs, preventing trace inflation [docs/adr/002-wire-eligibility-traces.md:45-49]().
*   New fields are `#[serde(default)]` for backward compatibility with pre-0.6 checkpoints in self-describing formats [docs/adr/002-wire-eligibility-traces.md:36-41]().

### Consequences
This decision results in a breaking behavior change for weight trajectories compared to pre-0.6 versions, leading to a minor version bump (`0.5.x` -> `0.6.0`) [docs/adr/002-wire-eligibility-traces.md:55-56](). Learning now has memory, allowing weight changes to occur even if reward arrives after the initial spike coincidence [docs/adr/002-wire-eligibility-traces.md:57-59](). The `apply_stdp` method now runs every step, though it remains cheap for inactive traces [docs/adr/002-wire-eligibility-traces.md:60-62]().

**Eligibility Trace Data Flow**
```mermaid
graph TD
    A[SpikingNetwork::step()] --> B{Spike Coincidence?};
    B -- "Yes" --> C[EligibilityTrace::accumulate()];
    B -- "No" --> D[EligibilityTrace::decay()];
    C --> E[LifNeuron::eligibility];
    D --> E;
    E --> F{Dopamine > 0?};
    F -- "Yes" --> G[Apply weight change based on trace and RmStdpConfig];
    F -- "No" --> H[Trace persists, no weight change];
    G --> I[LifNeuron::weights];
```
**Sources:** [docs/adr/002-wire-eligibility-traces.md:30-49]()

---

## Runtime/Deployment Boundary Matrix

The Boundary Matrix defines the strict scope of `neuromod` as a pure computation library. It explicitly separates core dynamics from application orchestration, hardware concerns, and domain-specific logic [docs/neuromod-boundary-matrix.md:6-11]().

### Ownership and Responsibilities

| Category | Owned by `neuromod` | Explicitly NOT Owned |
| :--- | :--- | :--- |
| **Dynamics** | LIF, Izhikevich, HH, FnM, Lapicque, GIF [docs/neuromod-boundary-matrix.md:14-14]() | Encoding (`axon-encoder`), Topology (`synaptic-mesh`) [docs/neuromod-boundary-matrix.md:24-25]() |
| **Signals** | `NeuroModulators`, `SignalProfile`, `GenericReward` [docs/neuromod-boundary-matrix.md:16-16]() | Reward shaping, Credit assignment (`limbic-critic`) [docs/neuromod-boundary-matrix.md:26-26]() |
| **Plasticity** | `EligibilityTrace`, `StdpParams`, Hebbian rules [docs/neuromod-boundary-matrix.md:18-19]() | Training loops, Checkpointing (`plasticity-lab`) [docs/neuromod-boundary-matrix.md:27-27]() |
| **Infrastructure** | `SpikingNetwork`, `StepError` [docs/neuromod-boundary-matrix.md:15-15]() | IPC (`corpus-ipc`), Hardware export (`silicon-bridge`) [docs/neuromod-boundary-matrix.md:28-30]() |

### Dependency Policy
To maintain portability and minimize footprint, `neuromod` adheres to a strict dependency whitelist:
*   **Allowed:** `serde` (derives), `rand` (stochasticity), and `std` [docs/neuromod-boundary-matrix.md:38-41]().
*   **Forbidden:** Any I/O, networking, async runtimes (`tokio`), hardware, FPGA, fixed-point crates, or training/optimization frameworks [docs/neuromod-boundary-matrix.md:44-49]().

**Data Flow Across Boundaries**
```mermaid
flowchart LR
    subgraph "External_Input"
        EN[axon-encoder]
    end

    subgraph "neuromod_(Computation)"
        SN[SpikingNetwork]
        NM[NeuroModulators]
        SN -- "queries" --> NM
    end

    subgraph "Supervisor_&_IO"
        BD[brainstem-daemon]
        IPC[corpus-ipc]
    end

    EN -- "Spikes" --> SN
    BD -- "Orchestrates" --> SN
    SN -- "State" --> IPC
```
**Sources:** [docs/neuromod-boundary-matrix.md:53-58](), [docs/neuromod-boundary-matrix.md:24-30]()

---

## RNG Determinism Policy

The `neuromod` crate's policy on Random Number Generation (RNG) emphasizes caller-injected determinism for reproducible runs. `neuromod` does not manage a global seed or cryptographic generator; instead, it provides variants of stochastic functions that accept a mutable reference to an `impl rand::Rng` [docs/rng.md:8-10]().

### WebAssembly Entropy
For WebAssembly environments, the `wasm-js` feature must be explicitly enabled to select `getrandom`'s `wasm_js` backend, providing entropy for stochastic operations [docs/rng.md:13-21]().

### Live Stochastic Paths
Only specific public APIs draw from a `rand` generator during dynamics. These include:
*   `SpikingNetwork::step()`: Uses a thread-local RNG for Bernoulli encoding of `input_spike_times`. The injected variant is `SpikingNetwork::step_with_rng()` [docs/rng.md:34-35]().
*   `lif::PoissonEncoder::encode()`: Uses a thread-local RNG for Bernoulli trials. The injected variant is `PoissonEncoder::encode_with_rng()` [docs/rng.md:36-37]().

The injected methods take `rng: &mut impl Rng`, allowing callers to pass a single, consistent generator for an entire run [docs/rng.md:39-42]().

### Deterministic Public Paths
Most public surfaces in `neuromod` are deterministic and do not draw from `rand` during execution. This includes:
*   `LifNeuron::{integrate, check_fire}` [docs/rng.md:54-54]()
*   `IzhikevichNeuron::{step, step_with_time}` [docs/rng.md:55-55]()
*   `GifNeuron` / `GifParams` [docs/rng.md:56-56]()
*   `SparseGifHiddenLayer::{step, step_into, run}`: Topology and initial weights are generated at construction from `SparseGifLayerConfig::seed` using an internal `SplitMix64`, not `rand` [docs/rng.md:57-59]().
*   `LapicqueNeuron`, `FitzHughNagumoNeuron`, `HodgkinHuxleyNeuron` [docs/rng.md:60-61]()
*   `apply_classical_stdp` / `HebbianIzhikevichNetwork` [docs/rng.md:62-62]()
*   Engine R-STDP (`apply_stdp`, `EligibilityTrace`, `RmStdpConfig`): Deterministic given spike times; stochasticity only enters via Bernoulli encoding [docs/rng.md:63-65]().
*   `NeuroModulators`, `SignalProfile`, `apply_neuromodulation`, `UnitReward` [docs/rng.md:66-66]()

### Checkpoints and Reproducibility
`SpikingNetwork`, `LifNeuron`, and `PoissonEncoder` do not store an RNG, so `serde` snapshots do not capture the random stream [docs/rng.md:67-68]().
*   **Replay from start:** Persist the original seed with the initial network state.
*   **Resume mid-run:** Persist the generator's *advanced* state, or replay all prior draws from the original seed. Reconstructing `StdRng` from the original seed alone will rewind the stream, leading to divergence [docs/rng.md:70-78]().

`SparseGifHiddenLayer` serializes its generated topology and state, not a live generator [docs/rng.md:80-81]().

**RNG Flow in `SpikingNetwork::step()`**
```mermaid
graph TD
    A[Caller] --> B{SpikingNetwork::step_with_rng(rng)};
    B --> C{Input Stimuli > 0.01?};
    C -- "Yes" --> D[Bernoulli Encoding (rng.gen_bool())];
    C -- "No" --> E[No Bernoulli Encoding];
    D --> F[LIF Integration];
    E --> F;
    F --> G[Izhikevich Drive];
    G --> H[STDP / R-STDP];
    H --> I[Weight Renormalization];
    I --> J[Spike Collection];
    J --> K[Return Spikes];
```
**Sources:** [docs/rng.md:34-42](), [docs/rng.md:63-65]()

---

## Signal Unit Conventions

The `neuromod` crate defines strict conventions for signal units, primarily for `SignalProfile` and `NeuroModulators::from_signals()`. As a pure neuron-dynamics library, `neuromod` does not validate signal measurements but enforces a contract for dimensionless levels and unit-consistent profiles [docs/signal-units.md:6-10]().

### The Contract
*   **Outputs:** All `NeuroModulators` fields (`dopamine`, `serotonin`, `acetylcholine`, `norepinephrine`) are **dimensionless levels** within the `0.0..=1.0` range. `from_signals()` and `decay()` clamp values within this range for finite inputs [docs/signal-units.md:13-15]().
*   **Inputs:** The four channels passed to `from_signals()` (thermal, power, throughput, timing) are bare `f32`s with no unit [docs/signal-units.md:16-16]().
*   **Profiles:** Each `SignalProfile` field must be expressed in the **same unit as its paired channel**, ensuring ratios cancel to a dimensionless number [docs/signal-units.md:17-19]().

This design means units are declared once per consumer in the profile, with no runtime checks or conversion layers [docs/signal-units.md:21-22]().

### Channels and Mapping
The four input channels map to neuromodulator levels as follows:

| Channel | Profile field(s) | Field unit | Drives |
| :--- | :--- | :--- | :--- |
| thermal | `thermal_threshold` | thermal units | norepinephrine (max with power) |
| power | `power_baseline`, `power_scale` | power units | norepinephrine (max with thermal) |
| throughput | `throughput_scale`, `stability_target` | throughput units | dopamine, serotonin |
| timing | `timing_scale` | timing units | acetylcholine |

The mapping functions use `clamp(x)` to ensure values are within `0.0..=1.0`. Division by near-zero or `NaN` profile fields results in `0.0` for that term [docs/signal-units.md:34-47]().

### Range Caveats
While `0.0..=1.0` is the intended range, it's not an invariant enforced by the type.
*   **Negative amounts:** Methods like `add_reward()` cap the upper bound but do not clamp the lower bound, allowing negative levels. `decay()` will eventually recover negative levels to `0.0` [docs/signal-units.md:60-64]().
*   **`NaN` signals:** `f32::clamp` propagates `NaN` inputs, so `NaN` signals can lead to `NaN` neuromodulator levels [docs/signal-units.md:65-68]().
*   **`NaN` in profile fields:** The effect of `NaN` in profile fields varies, from causing terms to become `0.0` (divisors) to propagating `NaN` to `serotonin` (for `stability_target`) [docs/signal-units.md:73-82]().

Callers are responsible for validating signals and profiles upstream if `NaN` values are possible [docs/signal-units.md:84-84]().

### Serotonin Scale Normalization Wart
Serotonin measures deviation from `stability_target` in raw throughput units, without dividing by a profile scale. This can lead to serotonin being pinned at `0.0` if the throughput unit is far from `1.0` [docs/signal-units.md:89-93](). The deprecated `SignalProfile::hardware_calibrated()` is an example where `throughput_scale` and `stability_target` are orders of magnitude apart, making serotonin uninformative [docs/signal-units.md:95-99](). It is recommended to keep `stability_target` and `throughput_scale` in the same range or pre-normalize the throughput channel [docs/signal-units.md:112-113]().

**Neuromodulator Signal Flow**
```mermaid
graph TD
    subgraph "Input_Signals"
        I_TH[thermal: f32]
        I_PO[power: f32]
        I_TP[throughput: f32]
        I_TI[timing: f32]
    end

    subgraph "SignalProfile"
        P_TH[thermal_threshold]
        P_PB[power_baseline]
        P_PS[power_scale]
        P_TS[throughput_scale]
        P_ST[stability_target]
        P_TI[timing_scale]
    end

    I_TH, P_TH --> NE_TH{thermal_stress};
    I_PO, P_PB, P_PS --> NE_PO{power_stress};
    NE_TH, NE_PO --> NM_NE[norepinephrine];

    I_TP, P_TS --> NM_DO[dopamine];
    I_TP, P_ST --> NM_SE[serotonin];

    I_TI, P_TI --> NM_AC[acetylcholine];

    NM_DO, NM_SE, NM_AC, NM_NE --> O[NeuroModulators (0.0..=1.0)];
```
**Sources:** [docs/signal-units.md:24-41]()

---

## Org Modularization Standards

The modularization program establishes cross-cutting standards for the ~22 repositories in the Limen-Neural ecosystem to ensure consistency in builds, dependencies, and development workflows [docs/org-modularization.md:14-15]().

### Git Dependency Standard
Inter-repo dependencies must follow a non-pinned pattern to avoid version fragmentation, unless a specific exception is documented [docs/org-modularization.md:50-52]().
*   **Correct:** `neuromod = { git = "https://github.com/Limen-Neural/neuromod", branch = "main" }` [docs/org-modularization.md:55-57]().
*   **Prohibited:** Hardcoded `rev` pins (to be removed per issue #42) [docs/org-modularization.md:52-53]().

### Standard Release Profile
All Rust crates in the organization are required to use a high-performance release profile to ensure uniform optimization across the SNN stack [docs/org-modularization.md:61-63]():
```toml
[profile.release]
opt-level = 3
lto = true
codegen-units = 1
```
*Note: This profile is already implemented and validated in `neuromod/Cargo.toml` [docs/org-modularization.md:71-71]().*

### Domain Hygiene and Validation
The library enforces "Domain Hygiene" via CI guards to ensure no application-specific terms (e.g., "mining", "HFT", "crypto") leak into the core library documentation [docs/org-modularization.md:96-97](). This is verified using a grep-based scan of the generated documentation [docs/org-modularization.md:97-98]().

**Workstream Index (Selected)**
| Issue | Phase | Summary |
| :--- | :--- | :--- |
| #37 | Traits | Implement traits in neuromod [docs/org-modularization.md:28-28]() |
| #43 | Traits | ADR: traits live in neuromod [docs/org-modularization.md:29-29]() |
| #38 | Deps | Fix git dependency URLs [docs/org-modularization.md:30-30]() |
| #40 | Build | Validate neuromod release profile [docs/org-modularization.md:32-32]() |

**Sources:** [docs/org-modularization.md:24-71](), [docs/adr/001-traits-in-neuromod.md:44-50]()
