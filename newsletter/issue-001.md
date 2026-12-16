# NodeWatch Weekly — Issue #1 (2026-12-16)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 6,980 registered.*

## The big picture
- **185** of 300 popular packs are **Active** (commit within the last year); **114** look **stale**, and **110** haven't had a commit in over a year (stale), and **55** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,224,654 downloads, 1225 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#10, 2,595,637 downloads, 2046 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,676,050 downloads, 6206 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,281,664 downloads, 322 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 807,899 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 726,912 downloads, 211 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 639,460 downloads, 1286 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 626,439 downloads, 1096 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **27** packs shipped commits this week; **19** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **AusBoss** — 6 error-titled issues in last 30 days vs 0.83/month baseline; 10.06 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/467); [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/452); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/448)

## 🔥 Rising this week
- **Prompt Assistant** — +94 stars in 30 days
- **rgthree-comfy** — +89 stars in 30 days
- **VRGameDevGirl Custom Nodes** — +86 stars in 30 days
- **ComfyUI-Lora-Manager** — +83 stars in 30 days
- **ComfyUI-GGUF** — +80 stars in 30 days
- **VNCCS - Visual Novel Character Creation Suite** — +71 stars in 30 days
- **FastVideo** — +70 stars in 30 days
- **ComfyUI-KJNodes** — +59 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 134 commits ahead, last commit 2026-12-09
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 65 commits ahead, last commit 2026-12-13
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **Mickmumpitz-Nodes** v1.7.2 (2026-12-15)
- **rgthree-comfy** v1.0.2612150049 (2026-12-15)
- **ComfyUI MCP | Agent Panel** v0.15.188 (2026-12-15)
- **ComfyUI Impact Pack** v9.6.1 (2026-12-14)
- **comfyui-inpaint-nodes** v1.5.0 (2026-12-14)
- **ComfyUI-ppm** v1.1.28 (2026-12-13)
- **ComfyUI_MieNodes** v1.6.0 (2026-12-13)
- **ComfyUI-VRAM-Manager** v2.5.9 (2026-12-13)
- **ComfyUI Inspire Pack** v1.27.0 (2026-12-12)
- **ComfyUI-DaSiWa-Nodes** v0.5.81 (2026-12-11)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
