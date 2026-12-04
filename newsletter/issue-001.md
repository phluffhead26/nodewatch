# NodeWatch Weekly — Issue #1 (2026-12-04)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 6,808 registered.*

## The big picture
- **187** of 300 popular packs are **Active** (commit within the last year); **112** look **stale**, and **108** haven't had a commit in over a year (stale), and **57** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,199,274 downloads, 1218 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#10, 2,561,861 downloads, 2047 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,659,508 downloads, 6196 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,271,453 downloads, 322 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 801,937 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 720,534 downloads, 211 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 634,061 downloads, 1279 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 625,136 downloads, 1096 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **27** packs shipped commits this week; **21** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **AusBoss** — 5 error-titled issues in last 30 days vs 0.5/month baseline; 10.09 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/391); [Import fails on Python 3.10 (`No module named 'tomllib'`)](https://github.com/ausboss/ComfyUI-AusBoss/issues/387); [Krea2 Inpaint Masked Workflow tone match not working](https://github.com/ausboss/ComfyUI-AusBoss/issues/361)

## 🔥 Rising this week
- **FastVideo** — +92 stars in 30 days
- **VRGameDevGirl Custom Nodes** — +89 stars in 30 days
- **rgthree-comfy** — +85 stars in 30 days
- **Prompt Assistant** — +84 stars in 30 days
- **ComfyUI-GGUF** — +83 stars in 30 days
- **ComfyUI-Lora-Manager** — +82 stars in 30 days
- **VNCCS - Visual Novel Character Creation Suite** — +78 stars in 30 days
- **ComfyUI-KJNodes** — +73 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 130 commits ahead, last commit 2026-11-26
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 60 commits ahead, last commit 2026-08-31
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **ComfyUI_LayerStyle_Advance** v2.0.39 (2026-12-03)
- **ComfyUI-Distributed** v1.7.2 (2026-12-02)
- **ComfyUI vsLinx Nodes** v1.17.2 (2026-12-02)
- **ComfyUI_StarNodes** v3.6.9 (2026-12-02)
- **Deno Custom Nodes** v0.7.134 (2026-12-02)
- **Pixaroma** v1.4.267 (2026-12-02)
- **Mickmumpitz-Nodes** v1.7.0 (2026-12-01)
- **ComfyUI-DaSiWa-Nodes** v0.5.65 (2026-12-01)
- **TTS Audio Suite** v5.12.0 (2026-12-01)
- **CRT-Nodes** v2.25.0 (2026-12-01)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
