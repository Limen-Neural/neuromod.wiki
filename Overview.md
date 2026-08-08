# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


Wiki map for **Limen-Neural/neuromod**, grounded in package **main** @ `e59faf1` (crate **0.5.1**; tag `v0.5.1` = `37b0625`).

## Dual outline sources

| Source | URL / note |
|--------|------------|
| **Cubic** | https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro |
| **Devin DeepWiki** | https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main |
| **Package** | [CHANGELOG](https://github.com/Limen-Neural/neuromod/blob/main/CHANGELOG.md) · [README](https://github.com/Limen-Neural/neuromod/blob/main/README.md) · [docs.rs](https://docs.rs/neuromod) |

This GitHub wiki merges Cubic + Devin topologies with **package source of truth** (0.5.0 API + 0.5.1 packaging honesty).

## One-line mission

Reusable SNN **dynamics core**: neuron models, step engine, neuromodulators, foundational plasticity — not training, encoding, topology, or FPGA.

## Outline merge (best of both)

| Theme | Cubic | Devin | GitHub page |
|-------|-------|-------|-------------|
| Intro / quickstart | page-intro, quickstart | Overview, Getting Started | Home, Getting Started, **Release Notes** |
| Boundaries / ADR / modularization | boundaries, modularization, adr | Architecture & Org Boundaries | Ecosystem Boundaries, Architecture |
| Engine / step / topology | engine-dynamics, spiking-network, step-validation | Core Simulation Engine | SpikingNetwork, Architecture |
| Neuron models | lapicque…hh | Neuron Models suite | Neuron Models |
| Modulators / reward | modulators-api, signal-profiles, reward, apply | NeuroModulators System | Neuromodulators |
| Plasticity | stdp, rm-stdp, eligibility | Plasticity and Learning | Plasticity |
| Benchmarks / CI / sentry / docker | benchmarks, ci, sentry, codecov, docker | Benchmarking + CI/CD | Benchmarks, CI, Sentry |
| Poisson | (axon-encoder owns full suite) | Input Encoding PoissonEncoder | Poisson Encoding |

## 0.5.1 snapshot

- Same public 0.5.0 neuromodulator / network API
- Docs honesty: no unsubstantiated “high-performance”; `SpikingNetwork` = **LIF + Izhikevich** banks only
- HH mammalian gating fix + comment/hygiene cleanup
- MSRV 1.97.1; Criterion benches require `harness = false`
- Full detail: [Release Notes](Release-Notes)

## Page map

See [Home](Home) start table.


---

*Last updated: August 8, 2026*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `e59faf1` (main @ 0.5.1 + #91; tag v0.5.1 = `37b0625`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `e59faf1`*
