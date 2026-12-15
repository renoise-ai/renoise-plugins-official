# Measured Remake — Part 2: Build, Assemble, and Deliver

Continuation of `references/measured.md` once slots and keyframes are settled.

## Phase 3 — Generate Units, Code Parts, and Stills

- **Generation units:** Register each unit's source clip (`an/remake/units/G1_ref.mp4` or `G1_partN_ref.mp4`) via `upload_files`. Build each unit prompt from: source lock + shared `cast.style` + timestamped `prompt_lines` + exact `@material:{id}` tokens for slots and keyframes (ask for no added captions/titles; zero unresolved placeholders). Attach source clip as `reference_video`, first keyframe as `first_frame` if combinable (else `reference_image`), and slots as `reference_image` (if limited, prioritize source clip → keyframes → slots). Duration = `request_s` (or nearest supported length at/above); ratio = source's. Continuing units without a keyframe open on `rn frame prev.mp4 --last -o last.png`. **Person-swap units** (`"keyframe": false`) follow `references/person-swap.md` directly (edit form, user photos, no keyframe/continuity frame, no `request_s`).
- Submit all units in **one `create_tasks` batch**, download into `gen/`, and write `results.json` (`{"G1": "gen/G1.mp4", "G2": ["gen/G2_part1.mp4", "gen/G2_part2.mp4"]}`).
- **Automated + visual unit check:** Run `python3 <skill>/scripts/check_units.py an results.json --keyframes keyframes.json` (background; `--only G1,G3` for subsets) to produce `an/remake/checks/G*.json` & `G*.jpg`. Fix a `far` color grade on the file rather than regenerating: `rn grade gen/G1.mp4 --ref <source clip> -o G1.cube`, then bake it with `ffmpeg -i gen/G1.mp4 -vf lut3d=G1.cube -c:a copy gen/G1_graded.mp4` and point `results.json` at the graded file (MMK takes no LUT). Batch-regenerate all failing units once with the report's fixes; if a unit fails twice, stop spending and show both attempts plus the report.
- **Code parts (`C*`):** Build at source size, fps, and exact length (+ `tail_s` when a dissolve/wipe follows) per `director`'s `references/code-built-video.md` (`load_skill director references/code-built-video.md`).
- **Stills (`P*`):** Use the keyframe or user image; the edit applies measured pan/zoom.

## Phase 4 — Assemble, Check, and Deliver

1. Add code parts and stills to `results.json` (`"C1": "code/C1.mp4"`, `"P1": "kf/kf_9.png"`; kept shots need no entry).
2. Build the MMK project in the background: `python3 <skill>/scripts/build_edit.py an results.json [--audio units|source|none] [--music bed.m4a] --render` (keeps generated footage resolution unless `--width N` is requested). Writes `an/remake/remake.mmkproj` (with MMK transitions, text clips, and keyframed stills) and `an/remake/cut.md`; `--render` runs `mmk export --lufs -14` plus `rn qa` / `rn compare` to produce `out/remake.mp4`, `compare.mp4`, `compare-p*.jpg`, and `qc.json` (optional beat-sync `--beat-max 0.2s` / `--beat-sync off`).
3. Verify `compare-p*.jpg` and `qc.json` (empty `placeholders`, `qa_status`, cut/transition/camera diffs). Regenerate only failing units once; after two rounds, deliver and note any remaining discrepancy.
4. **Deliver:**
   - Where `edit_video` is available, deliver the cut as an edit project: `upload_files` every piece in `cut.md` and start `edit_video` with `cut.md` (using `@material:{id}` tokens), overlay lines, and the sound plan (do not upload/deliver the render; keep it as your check).
   - Otherwise `upload_files` the rendered remake and deliver via `show_result`.
   Keep `an/remake/remake.mmkproj` so later tweaks are an MMK edit (`mmk agent an/remake/remake.mmkproj --tool edit`) + `mmk export` (rerunning `build_edit.py` rebuilds it fresh).

## Shell-Specific Recovery

- `analyze.py` fails on input → re-encode once with ffmpeg (`-c:v libx264 -pix_fmt yuv420p`) and retry; then report.
- Unit clip exceeds model ref-video limit → re-plan with lower `--max` (never trim silently).
- `mmk` missing or `rn` < 0.7 → report in sandbox, or install Multimedia Kit / `renoise-kit` locally.
- Content-review errors (`INPUT_*` / `OUTPUT_*`) → follow `SKILL.md`.
