<!-- Wiki Keeper refresh: code main @ 1aaf21b (0.7.0). Prior DeepWiki mirror was f0c09427 / 2026-09-19. -->

# Examples, Benchmarks, and Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [benches/README.md](benches/README.md)
- [benches/stdp_bench.rs](benches/stdp_bench.rs)
- [examples/basic_lif.rs](examples/basic_lif.rs)
- [examples/hebbian_learning.rs](examples/hebbian_learning.rs)
- [examples/rstdp_demo.rs](examples/rstdp_demo.rs)
- [src/rm_stdp.rs](src/rm_stdp.rs)

</details>



This page provides a high-level overview of the runnable example programs, the Criterion performance benchmark suites, and the multi-layered test strategy implemented in the `neuromod` crate. These resources collectively verify correctness, document usage patterns, and track performance regressions across biological simulation primitives.

For deep technical details, see the child pages:
- [Example Programs](#7.1)
- [Performance Benchmarks](#7.2)
- [Test Strategy and Reference Data](#7.3)

---

## 7.1 Example Programs

The `examples/` directory contains complete, runnable programs demonstrating how to initialize and drive different abstractions within `neuromod`, ranging from standalone single-neuron models to reward-modulated network loops. 

Key examples include `basic_lif` for single-neuron integration [examples/basic_lif.rs:1-51](), `hebbian_learning` for classical spike-timing-dependent plasticity [examples/hebbian_learning.rs:9-102](), `rstdp_demo` for reward-modulated STDP [examples/rstdp_demo.rs:1-177](), and `sparse_gif_layer` for batched generalized integrate-and-fire execution. Additionally, a standalone consumer demo verifies that the published crate builds correctly without path or git dependencies.

### Natural Language to Code Mapping: Example Suite

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["SingleNeuronSimulation"]
        B["PlasticityAndLearning"]
        C["NetworkOrchestration"]
        D["ModulatedDynamics"]
    end

    subgraph "CodeEntitySpace"
        A1["examples/basic_lif.rs"]
        B1["examples/hebbian_learning.rs"]
        C1["examples/basic.rs"]
        D1["examples/rstdp_demo.rs"]
    end

    A --> A1
    B --> B1
    C --> C1
    D --> D1
```
**Sources:** [examples/basic_lif.rs:1-51](), [examples/hebbian_learning.rs:9-102](), [examples/rstdp_demo.rs:1-177]()

For detailed guides, walkthroughs, and execution instructions for each program, see [Example Programs](#7.1).

---

## 7.2 Performance Benchmarks

The `benches/` directory houses the Criterion-based benchmarking suite [benches/README.md:1-3](). These suites measure the computational cost of individual neuron model steps, plasticity updates, memory overhead, and neuromodulator interactions.

Four primary benchmark targets are provided: `neuron_bench`, `stdp_bench`, `memory_bench`, and `modulation_bench` [benches/README.md:13-17](). They establish runtime profiles for operations such as LIF integration, eligibility trace decay, and dopamine-gated weight conversions [benches/stdp_bench.rs:37-104]().

### Natural Language to Code Mapping: Benchmark Suites

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["NeuronModelSpeed"]
        B["PlasticityOverhead"]
        C["MemoryFootprint"]
        D["ModulatorCost"]
    end

    subgraph "CodeEntitySpace"
        A1["benches/neuron_bench.rs"]
        B1["benches/stdp_bench.rs"]
        C1["benches/memory_bench.rs"]
        D1["benches/modulation_bench.rs"]
    end

    A --> A1
    B --> B1
    C --> C1
    D --> D1
```
**Sources:** [benches/README.md:39-94](), [benches/stdp_bench.rs:1-148]()

For instructions on running benchmarks, establishing baselines, and reviewing performance targets, see [Performance Benchmarks](#7.2).

---

## 7.3 Test Strategy and Reference Data

The crate utilizes a comprehensive testing strategy combining unit tests, doc tests, snapshot/serde checks, and rigorous numerical validation. Test execution is coordinated via `cargo nextest`, configured using `.config/nextest.toml` to optimize test parallelism and reporting.

Numerical correctness for biophysical models like Hodgkin-Huxley is verified against Python-generated reference fixtures stored in `tests/reference/`. Additional test coverage includes serde backward-compatibility checks and step-counter overflow semantics.

For a full breakdown of the test suites, CI test profiles, and reference fixture generation, see [Test Strategy and Reference Data](#7.3).


## Child pages

- [7.1 Example Programs](7.1-Example-Programs)
- [7.2 Performance Benchmarks](7.2-Performance-Benchmarks)
- [7.3 Test Strategy and Reference Data](7.3-Test-Strategy-and-Reference-Data)
- [7.4 Reference Parity and Interop Harnesses](7.4-Reference-Parity-and-Interop-Harnesses)
