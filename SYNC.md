# Sync with ComfyUI-MAINodes

The Dials code in this pack is a copy of the Dials code in ComfyUI-MAINodes. This file is written by
`tools/sync_from_mainodes.py`; run that script to update the copy, and do not edit the copied files here.

- source: https://github.com/matlowai/ComfyUI-MAINodes.git
- commit: `6c0c2d488f4b815740affe976445935b83727031` (2026-12-16T18:10:47-05:00 release: v1.2.14)
- MAINodes version at that commit: 1.2.14
- synced: 2026-12-16
- command: `python tools/sync_from_mainodes.py <MAINodes checkout>`
- check without writing: `python tools/sync_from_mainodes.py <MAINodes checkout> --check`

**Example workflows are newer than the rest.** On 2026-12-31 the 46 workflow files in `examples/dials/` were updated by hand from MAINodes v1.2.23
(`d84732f`). Only their save node changed (Save Video and Save Image became the signed MAI Video Out and MAI Image Out). The code is still the
version named above, so `--check` against that commit reports these files. The next full sync makes this note obsolete.

## What was copied

| area | files | bytes |
|---|---|---|
| dials docs (README, ROADMAP, LESSONS, docs/) | 7 | 323646 |
| dials package (Python) | 12 | 231291 |
| probe banks | 16 | 190530 |
| dials research notes | 65 | 322191 |
| example workflows | 46 | 1339072 |
| blueprints | 2 | 153412 |
| tests | 19 | 233708 |
| rack web file | 1 | 139670 |
| node help pages | 4 | 16882 |
| generated | 1 | 8728 |
| **total** | 173 | 2959130 |

The full list is in `tools/sync_manifest.json`.

## Differences from MAINodes

Every copied file is byte-identical to MAINodes at the commit above, except:

1. `web/dial_rack.js`: two import lines (sha256 of this pack's copy: `e23aa3f853ad15f0d91ba1f8d3af86192473ffc4d18e7bb65b650125cf44c96d`).
   ```diff
   -import * as dialCatalog from "./snap/dials.js";
   +import * as dialCatalog from "./standalone/dial_catalog.js";
   -import * as modelCatalog from "./snap/models.js";
   +import * as modelCatalog from "./standalone/model_catalog.js";
   ```
   `web/standalone/dial_catalog.js` and `web/standalone/model_catalog.js` are this pack's own files: they give the
   rack the two functions it uses from each Snap module (`load`, `find`; `load`, `entry`) without MAINodes' Snap.
2. `web/standalone/model_graph.js` is generated from MAINodes' `snap_cards/models.json`: the family name patterns and, per
   known model file, its family and kind. The rack uses it to tell which model family is wired in.
3. Paths that differ (contents identical):
   - `subgraphs/Dials - H3 + De-rope.json` -> `blueprints/Dials - H3 + De-rope.json`
   - `subgraphs/Dials - Image.json` -> `blueprints/Dials - Image.json`

## Not copied

Weight files (outside bundled `dials/_probes/` banks) are never copied by the script. Skipped at this commit:

- `dials/research/word_dials/h3_jc_biolum.safetensors`
- `dials/research/word_dials/h3_jc_bland.safetensors`
- `dials/research/word_dials/h3_jc_honey.safetensors`
- `dials/research/word_dials/h3_jc_hush.safetensors`
- `dials/research/word_dials/h3_jc_origami.safetensors`
- `dials/research/word_dials/h3_jc_rust.safetensors`
- `dials/research/word_dials/h3_jc_stainedglass.safetensors`
- `dials/research/word_dials/h3_jc_static.safetensors`
- `dials/research/word_dials/h3_jc_still.safetensors`
- `dials/research/word_dials/h3_jc_thunder.safetensors`
- `dials/research/word_dials/h3_jc_underwater.safetensors`
- `dials/research/word_dials/h3_jc_vertigo.safetensors`

Dials-related files in MAINodes that are left there on purpose:

- `tests/test_hold_map_remap.py`: tests H3 Hold Map Remap in MAINodes' motion.py (Motion Lab), which is not in this pack.
- `render.py, web/render_preset.js, web/docs/MAIRenderPreset.md, web/docs/H3DeropeSigmas.md, tests/test_render_preset.py`: Render Preset and H3 De-rope Sigmas sit in the MAINodes/Dials menu but are render/de-rope nodes outside the dials package.
- `web/snap/dials.js, web/snap/models.js, web/snap/director/dialog.mjs, tests/snap/*dial*, .claude/skills/snap-dials/`: MAINodes' Snap (its dial picker, model graph and agent skill); this pack has small stand-ins in web/standalone/ instead.
- `snap_cards/models.json`: only family patterns and each file's family and kind are taken, into web/standalone/model_graph.js.
