# NodeWatch Weekly — Issue #1 (2026-12-09)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 6,893 registered.*

## The big picture
- **184** of 300 popular packs are **Active** (commit within the last year); **114** look **stale**, and **110** haven't had a commit in over a year (stale), and **56** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,211,157 downloads, 1224 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#10, 2,577,581 downloads, 2047 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,667,197 downloads, 6203 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,276,166 downloads, 322 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 804,691 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 723,441 downloads, 211 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 636,599 downloads, 1282 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 625,786 downloads, 1096 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **27** packs shipped commits this week; **26** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **ComfyUI-DaSiWa-Nodes** — 3 error-titled issues in last 30 days vs 1.33/month baseline; 1.9 per 100K downloads — worth checking recent issues; latest registry version deprecated. Recent reports: [0.5.73+: nodepack fails to import on Python 3.13+ (UnicodeEncodeError in relay_v](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/106); [Hi-Res Regenerate crashes in `refinement_memory_budget()` when loaded-model list](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/99); [MinimaxH3 Continuity - segment decode error](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/98)
- **AusBoss** — 5 error-titled issues in last 30 days vs 0.67/month baseline; 9.24 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/448); [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/391); [Import fails on Python 3.10 (`No module named 'tomllib'`)](https://github.com/ausboss/ComfyUI-AusBoss/issues/387)

## 🔥 Rising this week
- **rgthree-comfy** — +94 stars in 30 days
- **Prompt Assistant** — +91 stars in 30 days
- **VRGameDevGirl Custom Nodes** — +88 stars in 30 days
- **ComfyUI-GGUF** — +87 stars in 30 days
- **FastVideo** — +84 stars in 30 days
- **ComfyUI-Lora-Manager** — +83 stars in 30 days
- **VNCCS - Visual Novel Character Creation Suite** — +71 stars in 30 days
- **ComfyUI-KJNodes** — +65 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 134 commits ahead, last commit 2026-12-09
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 60 commits ahead, last commit 2026-08-31
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **DemonAlone-nodes-ComfyUI** v5.9.0 (2026-12-09)
- **comfyui_AcademiaSD** v2.7.7 (2026-12-09)
- **VRGameDevGirl Custom Nodes** v10.0.12 (2026-12-09)
- **ComfyUI-DaSiWa-Nodes** v0.5.73 (2026-12-07)
- **Pixaroma** v1.4.272 (2026-12-07)
- **ComfyUI-RMBG** v3.5.1 (2026-12-07)
- **ComfyUI-Apt_Preset** v9.2.10 (2026-12-07)
- **CRT-Nodes** v2.26.2 (2026-12-07)
- **VNCCS - Collection of utility nodes** v0.7.11 (2026-12-07)
- **ComfyUI-VRAM-Manager** v2.5.8 (2026-12-07)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
