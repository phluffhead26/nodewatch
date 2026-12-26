# NodeWatch Weekly — Issue #1 (2026-12-26)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 7,085 registered.*

## The big picture
- **182** of 300 popular packs are **Active** (commit within the last year); **117** look **stale**, and **113** haven't had a commit in over a year (stale), and **52** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,245,060 downloads, 1229 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#11, 2,621,972 downloads, 2048 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,690,604 downloads, 6222 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,289,824 downloads, 320 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 812,698 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 731,774 downloads, 210 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 643,796 downloads, 1294 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 627,386 downloads, 1097 ★) — last commit 2025-07-12
- Only **8** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **19** packs shipped commits this week; **19** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **AusBoss** — 7 error-titled issues in last 30 days vs 1.33/month baseline; 10.35 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/475); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/474); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/472)

## 🔥 Rising this week
- **VRGameDevGirl Custom Nodes** — +88 stars in 30 days
- **Prompt Assistant** — +85 stars in 30 days
- **rgthree-comfy** — +84 stars in 30 days
- **ComfyUI-Lora-Manager** — +81 stars in 30 days
- **ComfyUI-GGUF** — +75 stars in 30 days
- **ComfyUI-KJNodes** — +61 stars in 30 days
- **FastVideo** — +60 stars in 30 days
- **ComfyUI-RMBG** — +58 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 146 commits ahead, last commit 2026-12-21
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 65 commits ahead, last commit 2026-12-13
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **DemonAlone-nodes-ComfyUI** v6.5.6 (2026-12-26)
- **ComfyUI Image Saver** v1.31.0 (2026-12-25)
- **ComfyUI LC123 Nodes** v1.58.27 (2026-12-24)
- **FastVideo** v0.2.5 (2026-12-24)
- **ComfyUI_LayerStyle_Advance** v2.0.41 (2026-12-24)
- **ComfyUI Inspire Pack** v1.28.0 (2026-12-24)
- **ComfyUI-DaSiWa-Nodes** v0.5.92 (2026-12-24)
- **AusBoss** v2.36.0 (2026-12-23)
- **ComfyUI-KikoTools** v1.14.0 (2026-12-23)
- **ComfyUI MCP | Agent Panel** v1.2.2 (2026-12-23)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
