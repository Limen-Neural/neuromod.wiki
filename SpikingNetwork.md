# SpikingNetwork

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


**Module:** `src/engine.rs`

The engine integrates **LIF + Izhikevich** banks only; other neuron models are standalone types (see [Neuron Models](Neuron-Models)).

## Construction

```rust
SpikingNetwork::new()  // 16 LIF, 5 Izh, NUM_INPUT_CHANNELS (16)
SpikingNetwork::with_dimensions(num_lif, num_izh, num_channels)
```

## Step

```rust
pub fn step(
    &mut self,
    stimuli: &[f32],
    modulators: &NeuroModulators,
) -> Result<Vec<usize>, StepError>
```

| Success | `Ok(indices)` of neurons that spiked this step |
| Error | `StepError::InputLenMismatch { expected, got }` |

## Accessors

- `get_membrane_potentials()` / `get_thresholds()`  
- `reset()`  

## Constants

- `NUM_INPUT_CHANNELS = 16` (default channel count)  
- Internal `WEIGHT_BUDGET` for per-neuron weight normalization  

Public re-exports: `SpikingNetwork`, `StepError` from `neuromod::engine` via crate root.

## Related

- [Neuron Models](Neuron-Models)
- [Neuromodulators](Neuromodulators)
- [Plasticity](Plasticity)
- [Architecture](Architecture)


---

*Last updated: August 12, 2026*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `328ea9c` (main @ 0.5.2 + #97/#98; tag v0.5.2 = `ef9fba8`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `328ea9c`*
