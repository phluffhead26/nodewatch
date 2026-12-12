# NodeWatch Weekly — Issue #1 (2026-12-12)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 6,938 registered.*

## The big picture
- **184** of 300 popular packs are **Active** (commit within the last year); **114** look **stale**, and **110** haven't had a commit in over a year (stale), and **55** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,218,068 downloads, 1225 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#10, 2,586,979 downloads, 2047 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,671,603 downloads, 6206 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,278,985 downloads, 322 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 806,408 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 725,254 downloads, 211 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 638,031 downloads, 1282 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 626,101 downloads, 1096 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **28** packs shipped commits this week; **25** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **ComfyUI-DaSiWa-Nodes** — 3 error-titled issues in last 30 days vs 1.33/month baseline; 1.88 per 100K downloads — worth checking recent issues; latest registry version deprecated. Recent reports: [0.5.73+: nodepack fails to import on Python 3.13+ (UnicodeEncodeError in relay_v](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/106); [Hi-Res Regenerate crashes in `refinement_memory_budget()` when loaded-model list](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/99); [MinimaxH3 Continuity - segment decode error](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/98)
- **AusBoss** — 6 error-titled issues in last 30 days vs 0.67/month baseline; 10.5 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/452); [ComfyUI master: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/448); [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/391)

## 🔥 Rising this week
- **rgthree-comfy** — +91 stars in 30 days
- **Prompt Assistant** — +90 stars in 30 days
- **ComfyUI-GGUF** — +89 stars in 30 days
- **VRGameDevGirl Custom Nodes** — +87 stars in 30 days
- **ComfyUI-Lora-Manager** — +84 stars in 30 days
- **FastVideo** — +75 stars in 30 days
- **VNCCS - Visual Novel Character Creation Suite** — +74 stars in 30 days
- **ComfyUI-KJNodes** — +66 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 134 commits ahead, last commit 2026-12-09
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 302 commits ahead, last commit 2026-12-03
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 60 commits ahead, last commit 2026-08-31
- **WAS Node Suite (Revised)** → [TZFC/was-node-suite-comfyui](https://github.com/TZFC/was-node-suite-comfyui): 78 commits ahead, last commit 2026-11-11

## 🚀 Fresh releases this week
- **ComfyUI Impact Pack** v9.6.0 (2026-12-12)
- **ComfyUI Inspire Pack** v1.27.0 (2026-12-12)
- **ComfyUI-DaSiWa-Nodes** v0.5.79 (2026-12-11)
- **ComfyUI-PlagueKind-Nodes** v1.7.4 (2026-12-11)
- **Comfyui-Resolution-Master** v2.0.4 (2026-12-10)
- **comfyui_AcademiaSD** v2.7.8 (2026-12-09)
- **DemonAlone-nodes-ComfyUI** v5.9.0 (2026-12-09)
- **WAS Node Suite v3** v3.18.2 (2026-12-09)
- **Qwen3-TTS - Voice Synthesis & Cloning** v1.1.0 (2026-12-09)
- **D2-nodes-ComfyUI** v43.1.1 (2026-12-09)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
