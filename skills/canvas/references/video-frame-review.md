# Video-frame review and source-video edit default (hard rule)

An extracted frame with `sourceVideoAssetId`, `sourceVideoSha256`, and `sourceTimeMs` is a time-localized edit of that source video by default—never animate the screenshot as a new clip.

## Authoritative Source and Temporal Semantics

- The source video is authoritative for duration, audio, timing, camera, composition, and all unannotated portions; annotated frame PNGs explain what to change. Confirm the intent preserves video asset ID, SHA-256, and `sourceTimeMs`, and prepare both source video and annotated frames via `interpretation.preparableAssetIds`.
- Never route same-video timestamp frames as standalone image-to-video, first/last-frame interpolation, or a new short clip merely because two screenshots exist—that requires an explicit user request ("生成新片段", "首尾帧插值", etc.).
- `videoEditContexts[].annotatedTimeMs` and `candidateBoundsMs` are anchors, not a confirmed interval (`annotationBoundsMs` stays null until intent analysis resolves semantics):
  - **One continuous action/transformation** linked across frames → may promote `candidateBoundsMs` to the bounded edit interval.
  - **Independent changes** → keep as separate local anchors; do not rewrite unmentioned time between them.
  - **Tracking one subject / "replace all appearances"** → analyze the source video first and bind regions to the subject over time; if bounded interval vs tracking samples materially changes output, model, or price, ask one focused question before estimating.
- **Single annotated timestamp:** still source-video editing. Use an explicit textual range if supplied; otherwise ask only for the missing temporal boundary when it materially affects routing, cost, or output. Do not generalize a single frame to the whole clip or fall back to frame animation.

## Upload, Task Contract, and Seedance Time Adapter

- Choose a live model and role accepting the authoritative source video; if none exists, stop and explain—never silently replace with endpoint-frame generation.
- Upload the authoritative source video as `reference_video` (`scope: "user"`) and each rendered annotation guide as `reference_image` (`scope: "mask"`). Pass guides only when the routed model accepts extra reference images, and state that visible rectangles/arrows/text are location instructions that must not appear in the output. Preserve reference order.
- Use the precomputed `videoEditContexts[].taskDefaults` (`duration: -1`, `ratio: "adaptive"`), the resolution, and `references` `[{ source: reference_video }, { annotated frame: reference_image }]`. Estimate by passing that exact task in `estimate_cost` `tasks` (the attached source video's length sets the price), then create with `create_tasks` using the task `estimate_cost` returned.
- **Seedance edit trigger:** append `videoEditContexts[].seedanceEdit.editTrigger` (`[Edit the video as instructed above]`) at the end of the final prompt unless already present. This is the explicit source-video edit trigger paired with `duration: -1`; do not append it to forward/backward extension or ordinary reference generation prompts.
- **Seedance 2.5-only time adapter:** after routing specifically to `seedance-2.5-byteplus` / `sd-2.5`, use the precomputed `annotationBindings[].seedanceTimeToken` (integer-second `floor(sourceTimeMs / 1000)`, e.g. `@material:42 [4s]`) and `videoEditContexts[].seedanceEdit.candidateRangeToken` (e.g. `[0s-4s]`) for a confirmed continuous interval—never calculate timestamps by hand or send `00:04.195`. Keep the transformation idempotent, and do not apply this normalization to any other image or video model.
