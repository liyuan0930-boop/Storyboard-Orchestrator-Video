# Storyboard-Orchestrator-Video
A Claude Skill that chains script → prompts → design sheets → storyboard panels → Seedance video into a single, stateful previs pipeline.
# Storyboard Orchestrator Video

> A Claude Skill that chains **script → prompts → design sheets → storyboard panels → Seedance video** into a single, stateful previs pipeline.

[![Skill Type](https://img.shields.io/badge/type-orchestrator-blueviolet)](#)
[![Pipeline](https://img.shields.io/badge/pipeline-script%E2%86%92video-blue)](#)
[![Depends On](https://img.shields.io/badge/depends%20on-5%20sub--skills-orange)](#required-dependencies)
[![License](https://img.shields.io/badge/license-Proprietary-lightgrey)](#license)

---

## ✨ Why this exists

Building an AI storyboard video typically means running five steps by hand, in order:
break down the script, generate character sheets, generate scene packages, render storyboard panels, then batch-run Seedance video jobs.

Each step has to consume the previous step's output. Along the way you also have to write back into prompts, check for missing frames, and serialize the video submissions. The moment you mix prompts, images, and video jobs into a single chat turn, state falls apart.

**Storyboard Orchestrator Video** organizes those five skills into a **stateful, single-flow pipeline** that runs in the right order — *skeleton docs first, hard references next, then storyboard panels, then batch video* — and automatically reuses anything that already exists in the thread.

---

## 🧭 Pipeline at a glance

```
                  ┌─────────────────────────────────┐
   script +        │   storyboard-orchestrator-video  │   storyboard videos +
   character refs ─▶│             (this skill)         │ ─▶ docs / design sheets /
   + scene refs    └─────────────────────────────────┘     panels / manifest /
                                │                          downloaded MP4s
       ┌────────────────────────┼────────────────────────┐
       ▼                        ▼                        ▼
 ① script-to-              ② character-              ③ scene-panorama-
   storyboard-prompts        design-sheet               topview
   (4 markdown files)        (character sheets)         (scene packages)
       │                        │                        │
       └────────────┬───────────┴────────────┬───────────┘
                    ▼                        ▼
          ④ storyboard-blocking-       ⑤ seedance-storyboard-
            keyframes                    video
            (blocking + panels)          (Seedance batch run)
```

---

## 📦 Required Dependencies

This skill is an **orchestrator** — it cannot run standalone. All five sibling skills must be installed alongside it:

| Skill | Role |
|---|---|
| [`script-to-storyboard-prompts`](../script-to-storyboard-prompts) | Breaks the script into a shot list, unit splits, blocking prompts, keyframe prompts, and Seedance prompts |
| [`character-design-sheet`](../character-design-sheet) | Produces character design sheets, expression sheets, turnarounds, and prop sheets from briefs or refs |
| [`scene-panorama-topview`](../scene-panorama-topview) | Produces scene concept art, reverse shots, equirectangular panoramas, and top-down views |
| [`storyboard-blocking-keyframes`](../storyboard-blocking-keyframes) | Generates blocking diagrams and sequential storyboard keyframes |
| [`seedance-storyboard-video`](../seedance-storyboard-video) | Serially batches Seedance 2.0 video jobs through the Dreamina CLI |

---

## 🎬 Input Contract

### Required
- ✅ One **single-scene script** (file path or pasted body text)
- ✅ At least **one reference image per main character** (unless the user explicitly opts into a text-only inference run)
- ✅ At least one **scene image, scene design doc, or rich textual scene description**

### Optional
- Character bio markdown / scene prompt markdown
- Master-shot reference, existing blocking diagrams, existing keyframe markdown
- Existing storyboard panels / existing `Seedance_Prompt_per_unit.md`
- Custom output directory, in-house format samples

> When materials are incomplete, the orchestrator asks **only for the missing items** — it never re-requests references already present in the thread.

---

## 🚀 Trigger phrases

Any of the following will route into this skill:

- *"Chain multiple skills into one full run and produce the video directly."*
- *"Run the complete script → storyboard → video pipeline using these character and scene refs."*
- *"Generate prompts first, then fill in design sheets, then panels, then videos."*
- *"Organize all my pre-production assets and batch-run the storyboard videos."*

---

## 🛠 Workflow (7 stages)

### Stage 1 · Build the scene package
Group materials by scene or location and write a minimal pipeline manifest `00_pipeline_manifest.md` recording character/scene reference paths, output paths, and existing assets. **Reuse anything already produced earlier in the thread** before requesting new uploads.

### Stage 2 · Shot-plan phase
Call `script-to-storyboard-prompts`. **Never skip `shot_list_and_unit_breakdown.md`** — it is the skeleton everything downstream depends on. Produces four canonical docs:

```
docs/
├── shot_list_and_unit_breakdown.md   ← the skeleton for everything below
├── blocking_prompt.md
├── keyframe_prompt_per_panel.md
└── seedance_prompt_per_unit.md
```

### Stage 3 · Character & scene refinement
- Call `character-design-sheet` for each principal character
- Call `scene-panorama-topview` for each scene group (default: fill in reverse / panorama / top-down at minimum)
- For mature, already-finalized design sets, **only fill missing angles** — do not re-render the full set

### Stage 4 · Reconcile prompts with new hard references
Cross-check the new design sheets against the four markdown files. Trigger a write-back **only when** character identity, costume silhouette, key prop, spatial layout, or main light direction has materially changed. Pure quality bumps (better materials, nicer lighting at the same angle) do **not** trigger a rewrite.

### Stage 5 · Blocking & storyboard generation
Once docs and hard references are aligned, call `storyboard-blocking-keyframes`: blocking diagram first, then keyframes in declared order. When a panel depends on a previously generated one, generate **serially in dependency order — never parallel-skip**.

### Stage 6 · Seedance video (full-flow runs only)
Call `seedance-storyboard-video`:
1. Read `manifest.md` first; if frames are missing, consume `missing_keyframes.json` and bounce back to `storyboard-blocking-keyframes` to patch them
2. Run **a single-unit smoke test by default** (`--unit A --run`)
3. Only after smoke passes, serialize the rest of the scene
4. Preserve all failure logs — **never silently skip failed units**

### Stage 7 · Report cleanly
Group results into five buckets: shot-plan docs / character sheets / scene packages / blocking + panels / Seedance video results. Mark which artifacts are ready to feed the next step and which are optional extensions.

---

## 🧠 Decision Rules

| User intent | Orchestrator behavior |
|---|---|
| Prompts / markdown docs only | **Stop at Stage 2** |
| Static pipeline only (no video) | Auto-continue through **Stage 5** |
| Full script-to-video pipeline | Auto-continue through **Stage 6** |
| User already has finalized character/scene sets | Reuse them — only fill the gaps |
| User already has panels or partial video output | Resume from the latest reusable stage — **do not roll back and redo earlier stages** |
| Multiple versions of the same character/scene | Pick the one closest to final, most complete, most consistent with the current script |

> **Visible image facts override stale text drafts.** Face shape, hairstyle, age read, costume silhouette, key props, furniture placement, door/window positions, and main light direction all defer to the latest hard reference.

---

## 🚫 Do Not

- ❌ Call `storyboard-blocking-keyframes` or `seedance-storyboard-video` before the prompt docs have landed
- ❌ Let the 9-grid extension in `scene-panorama-topview` block the main pipeline
- ❌ Mix assets from different scenes, costume versions, or time-of-day states into the same keyframe batch or video batch
- ❌ Quietly reuse outdated `blocking_prompt.md` / `keyframe_prompt_per_panel.md` / `seedance_prompt_per_unit.md` after spatial layout or costume identity has changed
- ❌ Batch-submit videos without inspecting `manifest.md` first
- ❌ Ask the user to re-upload references already visible in the thread

---

## 📁 Output Layout

Default directory structure for a full run:

```
storyboard_pipeline/
├── 00_pipeline_manifest.md
├── docs/
│   ├── shot_list_and_unit_breakdown.md
│   ├── blocking_prompt.md
│   ├── keyframe_prompt_per_panel.md
│   └── seedance_prompt_per_unit.md
├── characters/
│   └── {character_name} design sheet
├── scenes/
│   └── {scene_name} scene package
├── storyboards/
│   ├── {scene_name} blocking diagram
│   └── {scene_name} unit_X_panel_Y
└── videos/
    ├── manifest.json / manifest.md
    ├── dreamina_commands.sh
    ├── run_results.json
    ├── missing_keyframes.json
    ├── storyboard_blocking_keyframes_handoff.md
    └── downloads/
```

> See [`references/file-contract.md`](references/file-contract.md) for the full directory contract, write-back rules, reuse rules, and missing-frame handling.

---

## 📊 Minimum deliverables (full video flow)

- [x] `00_pipeline_manifest.md`
- [x] Four shot-plan markdown files
- [x] Character sheets that needed filling in
- [x] Scene packages that needed filling in
- [x] Blocking diagram
- [x] Sequential storyboard panels
- [x] `manifest.json` / `manifest.md` / `dreamina_commands.sh`
- [x] Successfully downloaded videos **or** a re-runnable failure report

> The 9-grid scene design extension is an **optional follow-up** and is *not* part of the minimum deliverables unless the user requests it up front.

---

## 🔌 Installation

Drop this repository into your Claude Skills directory, e.g.:

```
~/.claude/skills/
├── storyboard-orchestrator-video/   ← this skill
├── script-to-storyboard-prompts/
├── character-design-sheet/
├── scene-panorama-topview/
├── storyboard-blocking-keyframes/
└── seedance-storyboard-video/
```

**All five sub-skills must be present.** The orchestrator will halt at the corresponding stage if any are missing.

---

## 💡 Usage examples

**Example 1 · Full pipeline (script + 1 character ref + 1 scene ref → video)**
```
Run the full pipeline from this single-scene script all the way to video.
[attached: script.md, female_lead_turnaround.png, cafe_reference.jpg]
```

**Example 2 · Prompts only**
```
Hold off on image generation — just give me the four markdown files from the script.
[attached: script.md]
```

**Example 3 · Resume (already have panels, just need video)**
```
The storyboard panels are done. Run Seedance and batch out the videos.
[attached: storyboards/, seedance_prompt_per_unit.md]
```

---

## 📜 License                                                                              

Proprietary. See `LICENSE.txt` if bundled.

---

## 🙋 FAQ                                                          

**Q: I don't have Dreamina / Seedance CLI access — can I still use this?**
A: Yes. Stop at Stage 5 (static storyboard panels). The orchestrator will not auto-trigger Stage 6 unless you ask for video.

**Q: I only need character sheets. Do I still need the orchestrator?**
A: No. Use `character-design-sheet` directly. This skill earns its keep **only when you're chaining multiple previs stages together**.

**Q: What happens if a panel fails mid-run?**
A: The orchestrator pauses at the failure point, names exactly which panel is missing, writes the gap into `missing_keyframes.json` and `storyboard_blocking_keyframes_handoff.md`, and waits for your confirmation before patching.

**Q: Does it work for multi-scene scripts?**
A: Run one scene per pipeline invocation. The orchestrator is built around a single scene-package and explicitly refuses to mix assets from different scenes into the same batch.
