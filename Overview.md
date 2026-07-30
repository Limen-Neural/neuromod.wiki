# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


Wiki map for **Limen-Neural/neuromod**, grounded in package **main** @ `553cc8e` (crate **0.5.0**; tag `v0.5.0` = `67c1573`).

## Dual outline sources

| Source | URL / note |
|--------|------------|
| **Cubic** | https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro |
| **Devin DeepWiki** | https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main |
| **Package** | [CHANGELOG](https://github.com/Limen-Neural/neuromod/blob/main/CHANGELOG.md) · [README](https://github.com/Limen-Neural/neuromod/blob/main/README.md) · [docs.rs](https://docs.rs/neuromod) |

This GitHub wiki merges Cubic + Devin topologies with **package source of truth** after the 0.5.0 merge.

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

## 0.5.0 snapshot

- Domain-agnostic four-channel modulators + `SignalProfile` / `GenericReward`
- Dual MIT/Apache-2.0 license
- MSRV 1.97.1; Criterion benches require `harness = false`
- Full detail: [Release Notes](Release-Notes)

## Page map

See [Home](Home) start table.


---

*Last updated: July 30, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `553cc8e` (main @ 0.5.0 + post-tag; tag v0.5.0 = `67c1573`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `553cc8e`*
