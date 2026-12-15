# Measured Remake — Part 1: Measure and Plan

Shell route of `video-remake` for multi-scene/long sources, rebuilt text/UI, multi-subject continuity, or beat/frame-exact timing. Follow `SKILL.md` for source lock, language, soundtrack, and moderation; after keyframes are settled, continue in `references/measured-build.md`.

Each shot gets one route: `generate` (video units with their own source clip), `code` (titles/UI/charts/cards—never redrawn by a video model), `still` (static image moved with measured zoom/pan), or `keep` (user-owned unchanged footage).

## Environment

- **Renoise sandbox (`sandbox` tool, requires `commerce.sandbox: true`):** Linux with `mmk` (Multimedia Kit), ffmpeg, `rn` (≥0.7 for measurement/QA gaps), Python, numpy, OpenCV, Pillow. Read `~/TOOLBOX.md`, work in `~/projects/<yyyy-mm-dd>-remake-<slug>/`, and run jobs >45s (`analyze.py`, `check_units.py`, `build_edit.py --render`) in the background (`--jobs N` caps CPUs). When the host pushes background completions, continue parallel work or wait for the event; otherwise poll `.exit` every 2s (up to ~100s) and read the log tail.
- **Local shell:** run `python3 <skill>/scripts/doctor.py` first. Without a shell/sandbox, use `SKILL.md`'s single-generation route.
- Batch all keyframes in one call, all units in one call, and combine sequential shell steps to minimize round-trip wait.

## Phase 1 — Measure and Look

1. Download the source into the project folder via `download_results`; run `python3 <skill>/scripts/doctor.py` once per sandbox.
2. Measure in the background: `python3 <skill>/scripts/analyze.py src.mp4 -o an` (add `--text` when titles/captions exist for `an/overlays_draft.json`). Outputs `an/analysis.json` (shots, routes, transitions, speed, beat alignment, `open_frame`), `an/storyboard.jpg`, `an/shots/`, and `an/review.json`.
3. Run `analyze_media` in template/video mode for content, subjects, dialogue, music, and mood.
4. Reconcile by looking at `storyboard.jpg` and contact sheets for borderline (`?`) shots: `analysis.json` wins on cut points, durations, and transitions; `code` is only for text/UI/charts/screens (3D/animated scenes with motion are `generate`); `still` has zero internal motion.
5. Fill `an/review.json`: per-shot overrides (`route`, `description`, per-shot English `prompt` with no shared style, `image_prompt`, `supply`), plus top-level `cast` (shared style + recurring elements) and `overlays` (`{"t0","t1","text","x","y","size","color","outline","box"}` in frame fractions/hex; keep in-scene text like signs/packaging inside shot prompts).

## Phase 2 — Plan, Slots, and Keyframes

1. Pick the video model (via `model-routing` + `list_models`, checking min/max duration, multi-shot hard-cut support, and first-frame + `reference_video` compatibility) and an image editing model for slots/keyframes.
2. Group units: `python3 <skill>/scripts/plan_units.py an --max <longest s> --min <shortest s> [--multi-shot] --cut`. Writes `an/remake/units/`, `an/remake/keyframes/`, `an/remake/plan.json`, and `plan.md` (rerun after any `review.json` edit). If `single_generation: true`, one unit covers the whole source.
3. Map `cast` to slots (user material → confirmed library → generated slot image; reuse the same slot material across units) and settle the audio plan (for multi-unit music-driven films, mute units and lay one continuous bed so music does not restart at boundaries; `build_edit.py --music` snaps beat cuts to the new bed).
4. Generate missing slot images in one batch, then generate all opening keyframes in one batch (edit each `plan.json` `source_frame` with the slotted elements, keeping framing/pose/camera/light/set and removing overlaid text; record in `keyframes.json` as `{"7": "kf/kf_7.png"}`).
   - Mark `"keyframe": false` in `review.json` for unchanged shots and for **person-swap units** (real person from user photos—edited directly from the source clip in Part 2 without image-model redraw).
   - Run `python3 <skill>/scripts/keyframes.py an keyframes.json` to build source|keyframe pairs (`an/remake/keyframes/sheet*.jpg`) and settle the look before spending on video.

Continue in `references/measured-build.md` for Phases 3–4.
