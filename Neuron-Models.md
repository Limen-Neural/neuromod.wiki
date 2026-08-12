# Neuron Models

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*


Models included in-crate (balance of efficiency vs biophysics):

| Model | Type | Role |
|-------|------|------|
| **LIF** | `LifNeuron` | Primary **engine** bank |
| **Izhikevich** | `IzhikevichNeuron` | Secondary **engine** bank (regular-spiking ctor) |
| **Lapicque** | `LapicqueNeuron` | Standalone classic integrate-and-fire |
| **GIF** | `GifNeuron` | Standalone generalized IF with adaptation |
| **FitzHugh–Nagumo** | `FitzHughNagumoNeuron` | Standalone reduced biophysical oscillator |
| **Hodgkin–Huxley** | `HodgkinHuxleyNeuron` | Standalone ion-channel model (mammalian gating fix in **0.5.1**) |

`SpikingNetwork` steps **LIF + Izhikevich** banks only. Lapicque, GIF, FHN, and HH are **not** alternate banks inside the engine — use them directly for research/composition. `HebbianIzhikevichNetwork` is a small classical-STDP helper separate from `SpikingNetwork`.

## Related

- [SpikingNetwork](SpikingNetwork)
- [Release Notes](Release-Notes)
- Cubic pages: page-lif, page-izhikevich, page-gif, page-fhn, page-hh


---

*Last updated: August 12, 2026*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `328ea9c` (main @ 0.5.2 + #97/#98; tag v0.5.2 = `ef9fba8`)*
*Cubic: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/neuromod?page=page-intro)*
*Devin DeepWiki: [neuromod](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/neuromod?branch=main) @ `328ea9c`*
