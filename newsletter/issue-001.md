# NodeWatch Weekly — Issue #1 (2026-12-31)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 7,185 registered.*

## The big picture
- **182** of 300 popular packs are **Active** (commit within the last year); **117** look **stale**, and **113** haven't had a commit in over a year (stale), and **53** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,255,224 downloads, 1234 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#11, 2,634,869 downloads, 2052 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,698,137 downloads, 6223 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,293,734 downloads, 320 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 814,849 downloads, 457 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#38, 734,099 downloads, 210 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 645,963 downloads, 1297 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 627,859 downloads, 1098 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **23** packs shipped commits this week; **21** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **AusBoss** — 7 error-titled issues in last 30 days vs 1.33/month baseline; 9.75 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/475); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/474); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/472)

## 🔥 Rising this week
- **VRGameDevGirl Custom Nodes** — +90 stars in 31 days
- **ComfyUI-GGUF** — +82 stars in 31 days
- **ComfyUI-Lora-Manager** — +82 stars in 31 days
- **Prompt Assistant** — +76 stars in 31 days
- **rgthree-comfy** — +73 stars in 31 days
- **FastVideo** — +69 stars in 31 days
- **ComfyUI-KJNodes** — +64 stars in 31 days
- **ComfyUI-RMBG** — +60 stars in 31 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 146 commits ahead, last commit 2026-12-21
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 65 commits ahead, last commit 2026-12-13
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **ComfyUI LC123 Nodes** v1.58.34 (2026-12-30)
- **TTS Audio Suite** v6.4.0 (2026-12-30)
- **ComfyUI-Nunchaku QwenImage&Z-Image Turbo LoraStack** v3.0.5 (2026-12-30)
- **ComfyUI-VRAM-Manager** v2.6.2 (2026-12-30)
- **ComfyUI-Spectrum-MiniMax-H3** v0.2.31 (2026-12-29)
- **ComfyUI Impact Pack** v9.7.3 (2026-12-29)
- **ComfyUI Inspire Pack** v1.29.1 (2026-12-29)
- **ComfyUI MCP | Agent Panel** v1.3.3 (2026-12-29)
- **comfyui-tooling-nodes** v3.5.0 (2026-12-28)
- **comfyui-inpaint-nodes** v1.6.0 (2026-12-28)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
