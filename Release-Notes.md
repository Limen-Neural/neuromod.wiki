# Release Notes

![Wiki hero](assets/hero-16x9.jpg)

Grounded in package **main** @ `1067c17` (crate **0.6.0**).
Canonical changelog: [CHANGELOG.md](https://github.com/Limen-Neural/neuromod/blob/main/CHANGELOG.md).

| Pin | Value |
|-----|--------|
| crates.io / Cargo | `neuromod = "0.6.0"` |
| MSRV | **1.98.1** (`rust-version` in `Cargo.toml`) |
| Edition | 2024 |
| License | **MIT OR Apache-2.0** (dual; GPL removed in 0.5.0) |
| docs.rs | https://docs.rs/neuromod |
| Wiki tip (main) | `1067c17` |

> The `0.6.0` tag hasn't landed yet — until it does, the newest *published* crates.io / GitHub release is `0.5.2`. The `0.6.0` APIs exist on `main`; depend on the git repository to use them early.

## [0.6.0] — 2026-08-29

Reward-modulated STDP wired into the engine learning path. **Breaking** for downstream struct literals and for weight trajectories; see the README migration notes.

### Added

- **R-STDP wired into the engine.** `LifNeuron` gains `eligibility: Vec<EligibilityTrace>` (one trace per input channel) and `SpikingNetwork` gains `stdp_config: RmStdpConfig`. `apply_stdp` decays and accumulates those traces on every step and converts them into weight changes under the dopamine gate, so reward arriving *after* a coincidence still pays for it (#72, #73).
- `SpikingNetwork::set_rm_stdp_config` — replace R-STDP hyperparameters and re-`tau` existing traces in one call.
- `EligibilityTrace::new` / `kernel` / `accumulate` / `reset`; `Default` for `EligibilityTrace` and `RmStdpConfig`; `RM_STDP_TAU_ELIGIBILITY` / `RM_STDP_REWARD_LR` / `RM_STDP_W_MIN` / `RM_STDP_W_MAX`.
- `RmStdpConfig::weight_bounds` / `effective_reward_lr` / `effective_tau_eligibility` — reversed or non-finite values fall back to the published defaults instead of panicking or poisoning weights.
- `EligibilityTrace::kernel` returns `0.0` for non-finite `Δt`; `apply_stdp` clears non-finite trace values instead of paying them out.
- **SparseGifHiddenLayer** — SoA sparse GIF hidden layer with deterministic seeded topology (upstream port from `corinth-canal`) (#101, #115).
- Signal unit conventions — `docs/signal-units.md` (#75).

### Deprecated

- **`SignalProfile::hardware_calibrated()`** — deprecated since **0.6.0** (`#[deprecated]`; still compiles, returns the same values). Deployment calibration belongs to the consuming crate. Migrate by copying the legacy literal documented on the method.

### Changed (breaking)

- Weight updates flow through a decaying eligibility trace instead of being recomputed from raw spike times — same-input runs will not reproduce pre-0.6 weight trajectories.
- `LifNeuron` and `SpikingNetwork` are not `#[non_exhaustive]`, so the new `eligibility` / `stdp_config` fields break downstream struct literals that spell out every field. Pre-0.6 checkpoints still deserialize in self-describing formats via `#[serde(default)]`; positional binary formats (`bincode`/`postcard`) will not load pre-0.6 bytes.
- `apply_stdp` no longer early-returns when dopamine ≈ 0 — only trace → weight conversion is gated. Bounds take documented precedence over the L1 budget; a blank neuron stays blank; a zero-weight synapse is left alone.
- **Docker:** CI pushes example runtime images to Docker Hub (`pelon23/neuromod`) and **GHCR** (`ghcr.io/limen-neural/neuromod`) with SHA, version, and `latest` tags (#97).

### On main after 0.6.0 (tip `1067c17`)

- **Step safety:** reject non-finite stimuli/modulators before mutation (`NonFiniteStimulus` / `NonFiniteModulator`); `StepError::StepCounterExhausted` on `global_step` overflow/negative — all failure-atomic (#126, #127).
- `SpikingNetwork::step` decomposed into named phase helpers; `reset()` resets **both** neuron banks (#124, #150).
- Caller-injected RNG: `step_with_rng`, `PoissonEncoder::encode_with_rng` (#123); WASM browser getrandom backend opt-in via the `wasm-js` feature (#130).
- `GifNeuron::threshold` is now the live firing knob (was reading `base_threshold`) (#121).
- HH: action potentials detected **above resting voltage** (0 mV absolute crossing); voltage convention separated from temperature scaling (#152, #153). FHN + HH conserve integration duration; Izhikevich applies voltage half steps (#146, #147).
- Classical STDP skips neurons without spike history (#149).
- Published Criterion baseline table (`benches/README.md`) (#107).
- CI: doctests gate every release candidate (#148); DeepSource Rust + secrets analyzers (#118); Qodana removed after Cloud membership expired (#111); MSRV 1.98.1 (#108).
- crates.io-only outsider demo (`examples/crates-io-standalone`, depends on published `neuromod = "0.5"` only; CI asserts registry source) (#122).

### Links

- Tip (main): [`1067c17`](https://github.com/Limen-Neural/neuromod/commit/1067c1741994e9073c090f4abe824d492e8450bf)
- Changelog: [CHANGELOG.md](https://github.com/Limen-Neural/neuromod/blob/main/CHANGELOG.md)
- Prior release: [v0.5.2](https://github.com/Limen-Neural/neuromod/releases/tag/v0.5.2)

## [0.5.2] — 2026-08-12

Docs, CI, and packaging hygiene. Published to [crates.io](https://crates.io/crates/neuromod/0.5.2).

**Install pin:** `neuromod = "0.5.2"`

### Removed

- Optional `sentry` Cargo feature, `examples/sentry.rs`, `tests/sentry_integration.rs`, and `.github/workflows/sentry-release.yml`. Observability belongs in application binaries (depend on `sentry` there); the library no longer pulls or demos Sentry (#88, #78).

### Changed

- Stop tracking `.cubic/wiki` in git; ignore `.cubic/` and exclude it from the crates.io package (#90, #91).
- **Rustdoc textbook spine:** crate-root syllabus, module docs for `engine` / `lif` / `izhikevich` / `modulators`, and expanded `SpikingNetwork::step` contract (pipeline order, STDP honesty, doctest) (#89).
- **MSRV policy:** README Requirements + crate docs state Rust **1.97.1**; CI verifies `Cargo.toml` / `rust-toolchain.toml` / workflow pin stay identical (#79).
- **CI OS matrix:** core CI runs build/clippy/tests on Linux, macOS, and Windows (#94, #95).
- **Codecov:** official badge; CI uploads via repo `CODECOV_TOKEN` (tokenless returns HTTP 400 for this org); upload steps use `fail_ci_if_error: false` so coverage remains non-blocking.

### On main after the tag (tip `328ea9c`)

- **Docker dual-push:** example runtime images to Docker Hub (`pelon23/neuromod`) and **GHCR** (`ghcr.io/limen-neural/neuromod`) with SHA, version, and `latest` tags (#97).
- **Docker verify:** PR job asserts example binaries exist in the runtime image; publish job requires full `X.Y.Z` crate version for tags (#98).

### Links

- Tag commit: [`ef9fba8`](https://github.com/Limen-Neural/neuromod/commit/ef9fba8)
- Tip (main): [`328ea9c`](https://github.com/Limen-Neural/neuromod/commit/328ea9c)
- Changelog: [CHANGELOG.md @ v0.5.2](https://github.com/Limen-Neural/neuromod/blob/v0.5.2/CHANGELOG.md)
- Prior release: [v0.5.1](https://github.com/Limen-Neural/neuromod/releases/tag/v0.5.1)

## [0.5.1] — 2026-08-08

Trust & packaging honesty + Hodgkin–Huxley hygiene.

**Install pin:** `neuromod = "0.5.1"`

### Changed

- **Docs / packaging honesty:** honest crates.io `description` (no unsubstantiated “high-performance”); README badges and dual-license presentation; crate and README docs state that `SpikingNetwork` wires **LIF + Izhikevich** only, with other models available as **standalone** types (#66, #67, #69, #70 / #84).
- `src/hodgkin_huxley.rs`: stripped verbose AI-generated commentary and consolidated repeated RK4/gating calculations (#85).
- Tag tip also includes post-merge Actions dependency group bump (#87).
- **#91** (on `main` after the tag): untrack committed cubic AI wiki (`.cubic/`), gitignore + crate exclude — docs SoT is rustdoc / README / `docs/` (+ this GitHub Wiki).

### Fixed

- Fixed `HodgkinHuxleyNeuron::derivatives` to shift the membrane potential back to the HH relative convention before evaluating α/β gating rates for cortical (mammalian) parameterizations (#85).

### Links

- Tag commit: [`37b0625`](https://github.com/Limen-Neural/neuromod/commit/37b0625)
- Changelog: [CHANGELOG.md @ v0.5.1](https://github.com/Limen-Neural/neuromod/blob/v0.5.1/CHANGELOG.md)
- Prior release: [v0.5.0](https://github.com/Limen-Neural/neuromod/releases/tag/v0.5.0)

## [0.5.0] — 2026-07-30

Published to [crates.io](https://crates.io/crates/neuromod/0.5.0). Tag commit: `67c1573`.

### Added

- **Generic neuromodulator API** — `NeuroModulators` fields: `dopamine`, `serotonin`, `acetylcholine`, `norepinephrine`
- **`SignalProfile`** — map external signals → modulator levels (`default()`, optional `hardware_calibrated()`)
- **`GenericReward` + `Observation`** — domain-agnostic reward shaping for downstream crates
- **`UnitReward`** — mean-signal demo/test reward
- **`apply_neuromodulation`** — apply modulator effects to weight / threshold slices
- **GitHub Actions CI** — fmt, clippy, build, test on push/PR to `main`
- Unit tests for `EligibilityTrace::decay` and LIF/Poisson paths
- Org boundary / modularization docs (boundary matrix, ADR 001, org modularization)

### Breaking changes (from 0.4.x)

| Old | New |
|-----|-----|
| `cortisol`, `tempo`, `aux_dopamine` fields | **Removed** |
| `from_signals(...)` without profile | `from_signals(&SignalProfile, …)` |
| `add_stress` / `is_stressed` | `add_norepinephrine` / `is_aroused` |

### Fixed / quality (also in 0.5.0 line)

- Criterion benches: all four `[[bench]]` set `harness = false` (fixes silent `running 0 tests`)
- PoissonEncoder deterministic at intensity 0.0 / 1.0
- Sentry example (later removed in 0.5.2): `SENTRY_ENVIRONMENT`, drop info-level probe
- License dual MIT/Apache-2.0; domain-agnostic docs (mining/HFT / Eagle-Lander cleaned)

## Upgrade notes

```toml
# Cargo.toml
neuromod = "0.6.0"
```

```rust
use neuromod::{NeuroModulators, SignalProfile};

// 0.5.0+: SignalProfile required
let profile = SignalProfile::default();
let mut mods = NeuroModulators::from_signals(&profile, 0.2, 0.1, 0.8, 0.9);
mods.add_norepinephrine(0.1); // not add_stress
```

**0.5.0 → 0.5.1:** API-compatible. Prefer README wording that `SpikingNetwork` is LIF+Izh only; use standalone types for Lapicque / GIF / FHN / HH.

**0.5.1 → 0.5.2:** API-compatible for neuron/modulator surfaces. Drop any `features = ["sentry"]` on the neuromod dependency; wire Sentry in the application binary if needed.

**0.5.x → 0.6.0:** Breaking — struct literals naming every field of `LifNeuron` / `SpikingNetwork` need `..LifNeuron::new()` / `..Default::default()` tails for the new `eligibility` / `stdp_config` fields; same-input runs will not reproduce pre-0.6 weight trajectories; exhaustive `match` on `StepError` needs new arms. See README migration notes.

## Related

- [Home](Home)
- [Getting Started](Getting-Started)
- [Neuron Models](Neuron-Models)
- [Neuromodulators](Neuromodulators)
- [CI and Quality](CI-and-Quality)

---

*Last updated: September 16, 2026 · Package tip: `1067c17` (main, 0.6.0 + September fixes) · KAI*
