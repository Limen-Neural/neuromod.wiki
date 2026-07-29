# Plasticity

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


## Classical Hebbian STDP

**Module:** `hebbian` (`apply_classical_stdp`, `StdpParams`, `HebbianIzhikevichNetwork`)

Pre-before-post → LTP; post-before-pre → LTD (standard timing rules).

## Reward-modulated STDP (R-STDP)

**Module:** `rm_stdp`

| Symbol | Role |
|--------|------|
| `EligibilityTrace` | Trace state |
| `RmStdpConfig` | Config |
| `RM_STDP_TAU_PLUS/MINUS` | Time constants (default 20) |
| `RM_STDP_A_PLUS/MINUS` | Amplitudes (0.01 / 0.012) |
| `RM_STDP_W_MIN/MAX` | Weight clamps |

Engine STDP paths are influenced by modulator state (e.g. dopamine gating) during `step`.

## Related

- [SpikingNetwork](SpikingNetwork)
- [Neuromodulators](Neuromodulators)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `67c1573` (main, v0.5.0)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `67c1573`*

