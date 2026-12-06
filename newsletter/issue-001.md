# NodeWatch Weekly — Issue #1 (2026-12-06)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 6,834 registered.*

## The big picture
- **185** of 300 popular packs are **Active** (commit within the last year); **114** look **stale**, and **110** haven't had a commit in over a year (stale), and **55** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,203,849 downloads, 1224 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#10, 2,568,035 downloads, 2047 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,662,561 downloads, 6203 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,273,273 downloads, 322 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 803,037 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 721,662 downloads, 211 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 635,130 downloads, 1279 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 625,402 downloads, 1096 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **22** packs shipped commits this week; **24** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **AusBoss** — 6 error-titled issues in last 30 days vs 0.5/month baseline; 11.71 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/448); [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/391); [Import fails on Python 3.10 (`No module named 'tomllib'`)](https://github.com/ausboss/ComfyUI-AusBoss/issues/387)

## 🔥 Rising this week
- **rgthree-comfy** — +92 stars in 30 days
- **Prompt Assistant** — +90 stars in 30 days
- **VRGameDevGirl Custom Nodes** — +89 stars in 30 days
- **FastVideo** — +87 stars in 30 days
- **ComfyUI-GGUF** — +86 stars in 30 days
- **ComfyUI-Lora-Manager** — +84 stars in 30 days
- **VNCCS - Visual Novel Character Creation Suite** — +80 stars in 30 days
- **ComfyUI-KJNodes** — +71 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 130 commits ahead, last commit 2026-11-26
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 60 commits ahead, last commit 2026-08-31
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **ComfyUI-DaSiWa-Nodes** v0.5.71 (2026-12-06)
- **ComfyUI-ReActor** v0.7.2-b4 (2026-12-06)
- **ComfyUI-Nunchaku QwenImage&Z-Image Turbo LoraStack** v2.7.3 (2026-12-06)
- **Pixaroma** v1.4.269 (2026-12-05)
- **ComfyUI Impact Pack** v9.5.0 (2026-12-05)
- **ComfyUI Inspire Pack** v1.26.0 (2026-12-05)
- **AusBoss** v2.31.0 (2026-12-04)
- **TTS Audio Suite** v5.12.2 (2026-12-04)
- **Civicomfy** v1.3.0 (2026-12-04)
- **ComfyUI_StarNodes** v3.7.1 (2026-12-04)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
