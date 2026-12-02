# NodeWatch Weekly — Issue #1 (2026-12-02)

*The health report for ComfyUI custom nodes. We track the top 300 node packs (by Comfy Registry downloads) out of 6,753 registered.*

## The big picture
- **186** of 300 popular packs are **Active** (commit within the last year); **112** look **stale**, and **108** haven't had a commit in over a year (stale), and **58** active packs are *Quiet* (6–12 months without a commit).
- In the **top 50**, 10 are stale (no commit in 12+ months), including household names:
  - **ComfyUI_essentials** (#7, 3,193,795 downloads, 1218 ★) — last commit 2025-04-14
  - **ComfyUI-Crystools** (#10, 2,553,913 downloads, 2043 ★) — last commit 2025-10-26
  - **ComfyUI_IPAdapter_plus** (#20, 1,655,979 downloads, 6196 ★) — last commit 2025-04-14
  - **ComfyUI-mxToolkit** (#21, 1,269,443 downloads, 321 ★) — last commit 2025-05-07
  - **Derfuu_ComfyUI_ModdedNodes** (#36, 800,687 downloads, 456 ★) — last commit 2024-06-22
  - **ControlAltAI_Nodes** (#39, 719,326 downloads, 211 ★) — last commit 2025-06-05
  - **ComfyUI-WD14-Tagger** (#42, 632,946 downloads, 1272 ★) — last commit 2025-07-11
  - **ComfyUI-TeaCache** (#43, 624,868 downloads, 1096 ★) — last commit 2025-07-12
- Only **13** of 300 declare a `requires-comfyui` range in pyproject.toml — so version compatibility is mostly guesswork for users.
- **22** packs shipped commits this week; **19** published a new registry release.

## 📈 Error spikes (worth checking recent issues)
- **ComfyUI-DaSiWa-Nodes** — 3 error-titled issues in last 30 days vs 1.17/month baseline; 1.95 per 100K downloads — worth checking recent issues; latest registry version deprecated. Recent reports: [Hi-Res Regenerate crashes in `refinement_memory_budget()` when loaded-model list](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/99); [MinimaxH3 Continuity - segment decode error](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/98); [Continuity with REF2VA timeline audio reference fails: shape mismatch in audio r](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes/issues/94)
- **AusBoss** — 5 error-titled issues in last 30 days vs 0.5/month baseline; 10.49 per 100K downloads — worth checking recent issues. Recent reports: [ComfyUI release: the pack's nightly check fails](https://github.com/ausboss/ComfyUI-AusBoss/issues/391); [Import fails on Python 3.10 (`No module named 'tomllib'`)](https://github.com/ausboss/ComfyUI-AusBoss/issues/387); [Krea2 Inpaint Masked Workflow tone match not working](https://github.com/ausboss/ComfyUI-AusBoss/issues/361)

## 🔥 Rising this week
- **FastVideo** — +94 stars in 30 days
- **Prompt Assistant** — +85 stars in 30 days
- **ComfyUI-GGUF** — +82 stars in 30 days
- **VRGameDevGirl Custom Nodes** — +81 stars in 30 days
- **rgthree-comfy** — +78 stars in 30 days
- **ComfyUI-Lora-Manager** — +78 stars in 30 days
- **VNCCS - Visual Novel Character Creation Suite** — +78 stars in 30 days
- **ComfyUI-KJNodes** — +69 stars in 30 days

## 🍴 Active forks of stale packs (suggestions, not endorsements)
- **ComfyUI-GGUF** → [molbal/ComfyUI-GGUF](https://github.com/molbal/ComfyUI-GGUF): 130 commits ahead, last commit 2026-11-26
- **ComfyUI-SaveImageWithMetaData** → [xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal](https://github.com/xxmjskxx/ComfyUI_SaveImageWithMetaDataUniversal): 684 commits ahead, last commit 2026-10-20
- **ComfyUI-WD14-Tagger** → [nestflow/ComfyUI-Booru-Tagger](https://github.com/nestflow/ComfyUI-Booru-Tagger): 58 commits ahead, last commit 2026-10-07
- **Civicomfy** → [KBYSHanahira/Civicomfy](https://github.com/KBYSHanahira/Civicomfy): 67 commits ahead, last commit 2026-11-21
- **ComfyUI-Autocomplete-Plus** → [Aaalice233/ComfyUI-Autocomplete-Aaalice](https://github.com/Aaalice233/ComfyUI-Autocomplete-Aaalice): 60 commits ahead, last commit 2026-08-31
- **ComfyUI_BiRefNet_ll** → [set-soft/ComfyUI-RemoveBackground_SET](https://github.com/set-soft/ComfyUI-RemoveBackground_SET): 259 commits ahead, last commit 2025-10-27

## 🚀 Fresh releases this week
- **ComfyUI-Tripo** v2.0.1 (2026-11-30)
- **ComfyUI Impact Pack** v9.4.0 (2026-11-30)
- **ComfyUI Inspire Pack** v1.25.0 (2026-11-30)
- **ComfyUI-PlagueKind-Nodes** v1.6.10 (2026-11-30)
- **Deno Custom Nodes** v0.7.132 (2026-11-29)
- **VRGameDevGirl Custom Nodes** v10.0.11 (2026-11-28)
- **VNCCS - Collection of utility nodes** v0.7.10 (2026-11-28)
- **VNCCS - Visual Novel Character Creation Suite** v3.4.3 (2026-11-28)
- **WAS Node Suite v3** v3.15.8 (2026-11-28)
- **AusBoss** v2.30.0 (2026-11-28)

## 🪦 Gone missing
- **comfyui-reactor-node** — `Gourieff/comfyui-reactor-node` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-LTXVideoLoRA** — `dorpxam/ComfyUI-LTXVideoLoRA` no longer resolves on GitHub (still listed in the registry)
- **ComfyUI-SoundFlow** — `fredconex/ComfyUI-SoundFlow` no longer resolves on GitHub (still listed in the registry)
- **comfyui-upscale-by-model** — `TheBill2001/comfyui-upscale-by-model` no longer resolves on GitHub (still listed in the registry)

## Tip for node authors
Add `requires-comfyui = ">=0.3.x"` under `[tool.comfy]` in your pyproject.toml ([spec](https://docs.comfy.org/registry/specifications)) so users and tools like ComfyUI-Manager know what you support.

---
*Data: Comfy Registry API, ComfyUI-Manager node list, GitHub. Status is heuristic — "stale" can mean "finished". Methodology on the site.*
