# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

## Install

Requires **Rust 1.98.1+** (MSRV; pinned in `rust-toolchain.toml`, `Cargo.toml` `rust-version`, and the CI job — they must agree).

```toml
[dependencies]
neuromod = "0.6.0"
```

> The `0.6.0` tag hasn't landed yet: until it reaches crates.io, the newest *published* release is `0.5.2` (which predates the wired R-STDP API). Depend on the git repository if you need `0.6.0` APIs before the release.

There is **no** optional `sentry` Cargo feature as of **0.6.0**. For error monitoring, depend on the `sentry` crate in your application binary — see [Sentry](Sentry).

```bash
cargo test
cargo test --all-features
cargo run --example basic
cargo run --example rstdp_demo
cargo run --example sparse_gif_layer
cargo run --example basic_lif
cargo run --example hebbian_learning
```

## crates.io-only outsider demo

`examples/crates-io-standalone` is a detached Cargo package that depends on the **published** `neuromod = "0.5"` only — no git, no path deps — so an outsider can onboard without the repo. CI asserts the resolved source is the crates.io registry. Copy its `Cargo.toml` + `src/main.rs` into any empty binary to reproduce outside this repository.

## Default network

`SpikingNetwork` integrates **LIF + Izhikevich** only (default: 16 LIF, 5 Izh, 16 channels).

```rust
use neuromod::{NeuroModulators, SpikingNetwork};

let mut network = SpikingNetwork::new(); // 16 LIF, 5 Izhikevich, 16 channels
let stimuli = [0.5_f32; 16];
let modulators = NeuroModulators::default();
let spikes = network.step(&stimuli, &modulators).unwrap(); // indices that fired
```

## Reproducible runs (caller-injected RNG)

The only live stochastic paths are `SpikingNetwork::step` (Bernoulli encoding of `input_spike_times`) and `PoissonEncoder::encode`. Pass one caller-owned generator through `step_with_rng` / `encode_with_rng` and reuse it across steps; the engine never stores it. See [docs/rng.md](https://github.com/Limen-Neural/neuromod/blob/main/docs/rng.md).

```rust
use neuromod::{NeuroModulators, SeedableRng, SpikingNetwork, StdRng};

let mut net = SpikingNetwork::with_dimensions(4, 1, 4);
let mut rng = StdRng::seed_from_u64(0xC0FF_EE01);
let spikes = net.step_with_rng(&[0.5; 4], &NeuroModulators::default(), &mut rng).unwrap();
```

## Dynamic dimensions

```rust
use neuromod::{NeuroModulators, SpikingNetwork};

let mut network = SpikingNetwork::with_dimensions(518, 5, 518);
let stimuli = vec![0.25_f32; 518];
let spikes = network.step(&stimuli, &NeuroModulators::default()).unwrap();
```

## WASM entropy backend (opt-in)

Browser / Web Worker / JavaScript-hosted `wasm32-unknown-unknown` consumers must explicitly enable the upstream getrandom backend:

```toml
[dependencies]
neuromod = { version = "0.6.0", features = ["wasm-js"] }
```

Non-Web WASM consumers leave this feature disabled and choose the entropy backend for their final application.

## Shape validation

`step` requires `stimuli.len() == num_channels` or returns `StepError::InputLenMismatch { expected, got }`. It also rejects non-finite stimuli/modulators (`StepError::NonFiniteStimulus` / `NonFiniteModulator`) and an exhausted step counter (`StepError::StepCounterExhausted`) — all before any mutation. See [SpikingNetwork](SpikingNetwork).

## Neuromodulators (0.5.0+ API)

```rust
use neuromod::{
    apply_neuromodulation, GenericReward, NeuroModulators, Observation, SignalProfile, UnitReward,
};

let profile = SignalProfile::default();
let mut mods = NeuroModulators::from_signals(&profile, 0.2, 0.1, 0.8, 0.9);
mods.add_reward(0.2);
mods.add_norepinephrine(0.1); // renamed from add_stress in 0.5.0
mods.boost_focus(0.3);
mods.add_serotonin(0.4);
mods.decay();

let reward = UnitReward;
let obs = Observation::from_slice(&[0.5, 0.7]);
mods.apply_reward(&reward, &obs);

let mut weights = vec![1.0, 0.8];
let mut thresholds = vec![0.20, 0.25];
apply_neuromodulation(&mods, &mut weights, &mut thresholds);
```

Signal units are documented in `docs/signal-units.md`; `SignalProfile::hardware_calibrated()` is **deprecated since 0.6.0** (still compiles — copy the legacy literal into your own code to migrate).

## Breaking changes from 0.5

See [Release Notes](Release-Notes) — wired R-STDP changes weight trajectories (struct literals naming every field break), `StepError` gained variants and `Display`/`Error` impls.

## Next

- [SpikingNetwork](SpikingNetwork)
- [Neuron Models](Neuron-Models)
- [Neuromodulators](Neuromodulators)
- [Plasticity](Plasticity)
- [Release Notes](Release-Notes)

---

*Last updated: September 16, 2026 · Package tip: `1067c17` (main, 0.6.0 + September fixes) · KAI*
