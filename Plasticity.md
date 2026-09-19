# Plasticity

![Wiki hero](assets/hero-16x9.jpg)

## Classical Hebbian STDP

**Module:** `hebbian` (`apply_classical_stdp`, `StdpParams`, `HebbianIzhikevichNetwork`)

Pre-before-post → LTP; post-before-pre → LTD (standard timing rules). `HebbianIzhikevichNetwork::update_weights` **skips neurons without spike history**: a pair is updated only when both `last_spike_time` values are non-negative, so unspiked neurons never distort a weight.

Example: `cargo run --example hebbian_learning`.

## Reward-modulated STDP (R-STDP) — wired into the engine

**Module:** `rm_stdp` · **Wired in 0.6.0** (see [ADR 002](https://github.com/Limen-Neural/neuromod/blob/main/docs/adr/002-wire-eligibility-traces.md)).

| Symbol | Role |
|--------|------|
| `EligibilityTrace` | Per-synapse credit buffer: `new` / `kernel` / `accumulate` / `decay` / `reset` |
| `RmStdpConfig` | Hyperparameters: `tau_eligibility`, `reward_lr`, `w_min`, `w_max` (normalized on the way in via `weight_bounds`, `effective_reward_lr`, `effective_tau_eligibility`) |
| `RM_STDP_TAU_ELIGIBILITY` / `RM_STDP_REWARD_LR` / `RM_STDP_W_MIN` / `RM_STDP_W_MAX` | Published defaults behind the guards |

Every `SpikingNetwork::step` runs `apply_stdp`: each `LifNeuron`'s eligibility vector (one trace per input channel) **decays and accumulates on every step regardless of dopamine** — a coincidence is recorded once, on the step it happens, and stale `last_spike_time` values are never re-applied. Only the trace → weight conversion is gated on the dopamine-derived learning rate, so reward arriving *after* a coincidence still pays for it. Exactly-zero weights stay unconnected; a non-finite trace value is cleared rather than paid out. `set_rm_stdp_config` re-`tau`s existing traces without wiping accumulated values.

`EligibilityTrace::kernel` returns `0.0` for non-finite `Δt` — no usable timing, no credit.

Example: `cargo run --example rstdp_demo` (prints real measured trace/weight numbers).

Full training loops live in **plasticity-lab** / **SynapticDistill.jl** — neuromod only provides primitives.

## Related

- [SpikingNetwork](SpikingNetwork)
- [Neuromodulators](Neuromodulators)
- [Ecosystem Boundaries](Ecosystem-Boundaries)

---

*Last updated: September 18, 2026 · Package tip: `f0c0942` (main, 0.6.0 + September fixes) · Devin (Cognition)*
