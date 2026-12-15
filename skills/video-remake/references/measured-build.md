# Measured Remake — Part 2: Build, Assemble, and Check

Continuation of `references/measured.md` after slots and keyframes are approved.

## Phase 3 — Make the Pieces

Inspect the selected video model's live limits again before generating.

### Generation Units

For each unit (and each part of a split unit):
1. Register its source clip (`an/remake/units/G1_ref.mp4` or `G1_partN_ref.mp4`) once with `upload_files`.
2. Write the prompt: source lock + shared style line (`cast.style`) + unit's timestamped `prompt_lines` in order + exact `@material:{id}` tokens for every slot and keyframe ("Shot 2 opens exactly as @material:…"). Request no added captions/titles/labels (overlays are built in code; in-scene text stays in shot prompts). Zero unresolved placeholders.
3. Attach the source clip as `reference_video`. Put the unit's first keyframe in `first_frame` if combinable with `reference_video`, otherwise pass keyframes and slots as `reference_image` tied to their shots. If reference count is tight, prioritize: source clip → keyframes → slots. Set duration to `request_s` (or nearest supported length at/above) and ratio to the source's.
4. For a unit continuing the previous one (or next part of a split shot) with no approved keyframe, open on the previous result's last frame (`rn frame prev.mp4 --last -o last.png`).
5. **Person-swap unit** (marked `"keyframe": false`): follow `references/person-swap.md` directly—source clip in edit form, user's own photos as `reference_image`, no keyframe/first-frame/continuity frame, no `request_s`.

Estimate and submit all units in **one `create_tasks` batch**. Record every task ID immediately, run `wait_tasks`, `download_results` into `gen/`, and write `results.json` (`{"G1": "gen/G1.mp4", "G2": ["gen/G2_part1.mp4", "gen/G2_part2.mp4"]}`).

### Check Units Together

Run `python3 <skill>/scripts/check_units.py an results.json --keyframes keyframes.json` (background; `--only G1,G3` for subsets). It checks length, cut alignment, motion match, frozen tails, black frames, stray text, wrong transitions/camera moves (rn ≥0.7), and color grade (`rn look`), writing `an/remake/checks/G1.json` & `G1.jpg`.

- Fix a `far` color grade in the edit, not by regenerating: `rn grade result.mp4 --ref <source clip> -o G1.cube` and `"vf": "lut3d=file=G1.cube"` on that unit's clips.
- Inspect every `G*.jpg` sheet yourself for identity, product, and wardrobe. Batch-regenerate all failing units once (applying `fixes` from the report). If a unit fails twice, stop spending and show both attempts plus the report.

### Code Parts and Stills

- **Code parts (`C*`):** Build at source size, fps, and exact length (+ `tail_s` if a dissolve/wipe follows) per `director`'s `references/code-built-video.md` (`load_skill director references/code-built-video.md`), matching layout, timing, and colors from the contact sheet. User-owned screen recordings come from the user; otherwise rebuild in code.
- **Stills (`P*`):** Use the approved keyframe or user image; the edit applies the measured pan/zoom.

## Phase 4 — Assemble, Check, and Deliver

1. Add code parts and stills to `results.json` (`"C1": "code/C1.mp4"`, `"P1": "kf/kf_9.png"`). Kept shots need no entry; missing entries become placeholder cards for early preview.
2. Run `python3 <skill>/scripts/build_edit.py an results.json [--audio units|source|none] [--music bed.m4a] --render` (background). Output matches generated footage resolution in the source's aspect ratio (pass `--width N` only if requested). Writes `an/remake/edit.json` (frame-exact source timeline, snapped cuts, overlays as subtitles, short audio fades, -14 LUFS / -1 dBTP mix, rebuilt dissolves/wipes/fades, optional beat-sync up to `--beat-max 0.2s` / 6% slow-down or `--beat-sync off`), renders `an/remake/out/remake.mp4`, `compare.mp4`, `compare-p*.jpg`, and `qc.json` via `rn assemble`, `rn qa --edl`, and `rn compare`.
3. **Check before delivering:**
   - Inspect `compare-p*.jpg` (subjects, cross-unit identity, readable in-frame overlays).
   - Inspect `qc.json`: `placeholders` empty; `qa_status`/`qa_findings`; `cuts_only_in_remake`/`cuts_missing_in_remake`; `retimed`; `transitions`/`transitions_not_rebuilt`; `rhythm` (with `--music`); and (rn ≥0.7) `shots_begin_differently`, `transitions_differ`, `camera_differs`.
   - Batch-regenerate failing units once as in Phase 3; after two rounds, deliver and report remaining issues.
4. **Deliver:** `upload_files` the remake (and comparison if useful), `show_result` by material ID, and return task IDs, source/keyframe/slot mapping, parameters, and warnings. Keep `edit.json` so later text or single-shot tweaks need only an edit + `rn assemble`.

## Failure Rules

| Failure | Action |
|---|---|
| `analyze.py` fails on file | Re-encode with ffmpeg (`-c:v libx264 -pix_fmt yuv420p`) and retry once; then report. |
| Unit clip exceeds ref-video limit | Re-plan with lower `--max`; never trim silently. |
| `rn` missing or < 0.7 | Report in sandbox; install `renoise-kit` locally. |
| Unit fails or times out | Resume recorded task ID; retry only that unit after approval. |
| Unit fails check twice | Stop spending; show both attempts and report. |
| Content-review error (`INPUT_*` / `OUTPUT_*`) | Follow `SKILL.md` Failure Rules (auto-redo `OUTPUT_AUDIO_SENSITIVE` without song; stop on other errors without retrying). |
