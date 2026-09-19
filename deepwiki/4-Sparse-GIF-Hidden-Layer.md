<!-- DeepWiki source=Limen-Neural/neuromod branch=main locale=en commit=f0c09427 generated_at=2026-09-19T01:13:54.866141 -->

# Sparse GIF Hidden Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/gif_layer/layer.rs](src/gif_layer/layer.rs)
- [src/gif_layer/mod.rs](src/gif_layer/mod.rs)

</details>



The `SparseGifHiddenLayer` structure provides a structure-of-arrays (SoA) bank of Generalized Integrate-and-Fire (GIF) neurons. It features deterministic sparse Compressed Sparse Row (CSR) fan-in topology, batched execution paths, and robust `serde`-based checkpointing with invariant validation [src/gif_layer/mod.rs:1-43](), [src/gif_layer/layer.rs:30-172](). 

As a parent page, this section provides a high-level overview of the layer's architecture. For comprehensive implementation details, configuration specs, and test coverage, refer to the child pages linked below.

```mermaid
graph TD
    SparseGifHiddenLayer["SparseGifHiddenLayer"] --> SparseGifLayerConfig["SparseGifLayerConfig"]
    SparseGifHiddenLayer --> GifParams["GifParams"]
    SparseGifHiddenLayer --> SpikeRaster["SpikeRaster"]
    SparseGifHiddenLayer --> GifLayerError["GifLayerError"]
```
Sources: [src/gif_layer/mod.rs:81-90](), [src/gif_layer/layer.rs:30-49]()

---

## 4.1 Layer Configuration, Topology, and RNG

The configuration layer governs the structural dimensions, initial weight distributions, and random seeding of the hidden layer. Topology generation relies on a deterministic `SplitMix64` pseudo-random number generator stream to build sparse fan-in connectivity via a Compressed Sparse Row (CSR) representation. Deserialization safety is enforced via a strict `TryFrom` validation pass over the layer's representation struct (`SparseGifHiddenLayerRepr`), checking both structural array layouts and value ranges [src/gif_layer/layer.rs:51-172]().

For deep technical details on configuration fields, error variants, seeding mechanics, and topology generation, see [Layer Configuration, Topology, and RNG](#4.1).

Sources: [src/gif_layer/mod.rs:34-40](), [src/gif_layer/layer.rs:51-172]()

---

## 4.2 Layer Execution, SpikeRaster, and Tests

Execution within the layer proceeds via batched forward-pass methods (`step`, `step_into`, and `run`), processing inputs against parallel Structure-of-Arrays (SoA) state vectors (`membrane`, `adaptation`, and `last_spike_time`) [src/gif_layer/layer.rs:30-49](). Output is structured as a `SpikeRaster` container capturing discrete spike events across temporal steps and neuron indices [src/gif_layer/mod.rs:75-79]().

```mermaid
graph TD
    InputSpikeTrain["InputSpikeTrain"] --> CSRFanIn["fan_in_offsets / fan_in_sources / weights"]
    CSRFanIn --> SoAState["membrane / adaptation / last_spike_time"]
    SoAState --> SpikeRasterOutput["SpikeRaster"]
```
Sources: [src/gif_layer/layer.rs:38-49](), [src/gif_layer/mod.rs:73-79]()

For comprehensive coverage of the execution paths, SoA state management, output serialization formats, and test suites, see [Layer Execution, SpikeRaster, and Tests](#4.2).

Sources: [src/gif_layer/mod.rs:40-43](), [src/gif_layer/layer.rs:30-49]()
