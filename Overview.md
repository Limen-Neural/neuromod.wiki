# Overview

![Wiki hero](assets/hero-16x9.jpg)

Wiki map for **Limen-Neural/neuromod**, grounded in package **main** @ `f0c0942` (crate **0.6.0**).

## Source of truth

Docs SoT in-repo: rustdoc (`src/`), `README.md`, `docs/`. See the crate-root syllabus on docs.rs, the [boundary matrix](https://github.com/Limen-Neural/neuromod/blob/main/docs/neuromod-boundary-matrix.md), and the [RNG inventory](https://github.com/Limen-Neural/neuromod/blob/main/docs/rng.md).

## One-line mission

Reusable SNN **dynamics core**: neuron models, step engine, neuromodulators, foundational plasticity — not training, encoding, topology, or FPGA.

## 0.6.0 snapshot

- R-STDP **wired into the engine**: per-synapse `EligibilityTrace` on every `LifNeuron`, `RmStdpConfig` hyperparameters, dopamine-gated trace → weight conversion
- `SparseGifHiddenLayer`: SoA sparse GIF bank with seeded SplitMix64 topology (upstream port from `corinth-canal`)
- Caller-injected RNG: `SpikingNetwork::step_with_rng`, `PoissonEncoder::encode_with_rng`
- `StepError` is failure-atomic: `InputLenMismatch` / `NonFiniteStimulus` / `NonFiniteModulator` / `StepCounterExhausted` returned before any mutation
- Signal unit conventions documented (`docs/signal-units.md`); `SignalProfile::hardware_calibrated()` deprecated
- No library `sentry` feature; apps own observability
- Multi-OS CI (Linux / macOS / Windows); Codecov via `CODECOV_TOKEN`; DeepSource Rust + secrets analyzers
- Docker Hub + GHCR dual-push; doctests gate every release candidate
- MSRV 1.98.1; Criterion benches require `harness = false`; measured baseline published in `benches/README.md`
- Full detail: [Release Notes](Release-Notes)

## Page map

See [Home](Home) start table.

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
