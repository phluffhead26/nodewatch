# NodeWatch Weekly — Issue #1 (2026-12-22)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 7,031 registered.*

## The big picture
- **185** of 300 popular packs are **Active** (commit within the last year); **114** look **stale**, and **110** haven't had a commit in over a year (stale), and **54** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,237,635 downloads, 1226 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#10, 2,611,931 downloads, 2048 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,685,349 downloads, 6215 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,286,906 downloads, 320 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 810,977 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 730,036 downloads, 210 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 642,172 downloads, 1294 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 627,062 downloads, 1096 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **22** packs shipped commits this week; **20** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **AusBoss** — 8 error-titled issues in last 30 days vs 1.17/month baseline; 12.4 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/475); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/474); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/472)

## 🔥 Rising this week
- **ComfyUI-Lora-Manager** — +91 stars in 30 days
- **Prompt Assistant** — +90 stars in 30 days
- **VRGameDevGirl Custom Nodes** — +86 stars in 30 days
- **rgthree-comfy** — +84 stars in 30 days
- **ComfyUI-GGUF** — +77 stars in 30 days
- **VNCCS - Visual Novel Character Creation Suite** — +71 stars in 30 days
- **ComfyUI-KJNodes** — +66 stars in 30 days
- **FastVideo** — +61 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 135 commits ahead, last commit 2026-12-09
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 65 commits ahead, last commit 2026-12-13
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **DemonAlone-nodes-ComfyUI** v6.3.0 (2026-12-22)
- **Mickmumpitz-Nodes** v1.7.4 (2026-12-21)
- **ComfyUI-mnemic-nodes** v3.3.14 (2026-12-21)
- **ComfyUI-Lora-Manager** v1.3.4 (2026-12-21)
- **CRT-Nodes** v2.28.0 (2026-12-21)
- **ComfyUI-RMBG** v3.6.1 (2026-12-19)
- **ComfyUI-DaSiWa-Nodes** v0.5.91 (2026-12-19)
- **ComfyUI MCP | Agent Panel** v1.0.1 (2026-12-19)
- **ComfyUI_Custom_Nodes_AlekPet** v1.3.1 (2026-12-18)
- **ComfyUI-KikoTools** v1.13.0 (2026-12-18)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
