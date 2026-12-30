---
name: annotation-board
description: Mark up an image or video frame on the Renoise annotation board (标注板) and submit structured revision requests. Use only when the user asks to annotate or open the annotation board, accepts an offer to annotate, or submits an existing Renoise revisionIntentId. Never for opening a canvas or project (打开画布 / 打开项目).
---

# Renoise annotation board

Use the annotation board as an optional visual-intent surface, not as a node graph, timeline, creation workspace, or automatic step in generation.

## Decide whether to open

- This board is not the Renoise canvas. A request to open a canvas or a project (打开画布 / 打开项目) is not a request for this board; never open it for that.
- Do not call `render_renoise_whiteboard_widget` merely because visual annotation could help. Proceed directly through Renoise when the request is already clear.
- If visual ambiguity is material, offer the board in plain text and wait for acceptance (explicit requests like "打开标注板" or "我想圈出要改的位置" count as acceptance).
- Reuse the existing `canvasSessionId` within a task. To bring the board back into view, call `render_renoise_whiteboard_widget` with that `canvasSessionId` (remounts UI and requests fullscreen). Never tell the user to click an earlier tool result, and never use a read/prepare tool as a launcher.

## Open a board

1. Resolve the project directory already in scope; never guess a broader directory.
2. Call `render_renoise_whiteboard_widget` with that absolute `projectDir` for a new session, or only `canvasSessionId` to reopen an active one.
3. A new session opens only after the user clicks the launcher and approves the exact path; reopening an authorized session requests fullscreen immediately.
4. Keep the returned `canvasSessionId`. If a restart expires it, open and authorize the exact same project again, then call `get_renoise_whiteboard_revision_intent` with the new `canvasSessionId` and known `revisionIntentId` (or omit `revisionIntentId` to recover the page's latest persisted annotation). Never ask the user to redraw solely because a session expired.

## Handle an annotation submission

Uploads, estimates, and generation go through the Renoise MCP tools (`upload_files`, `estimate_cost`, `create_tasks`, `wait_tasks`); the board's tools only read annotations and prepare local files.

Read only the reference needed for the submitted media:
- Video-frame edit (hard rules & Seedance contract): [video-frame-review.md](references/video-frame-review.md)
- Image revision: [image-generation.md](references/image-generation.md)
- Mark interpretation & snapshots: [annotation-review.md](references/annotation-review.md)

1. Call `get_renoise_whiteboard_revision_intent` with `canvasSessionId` and `revisionIntentId`.
2. Use only the returned `revisionIntent`, `interpretation`, objects, and `AnnotationRecord` relationships—prefer `interpretation.annotationBindings`. Never infer that nearby objects are references.
3. If `interpretation.defaultOperation` is `source-video-segment-edit`, read and apply `references/video-frame-review.md` before model routing or duration selection.
4. Call `prepare_renoise_whiteboard_references` with `preparableAssetIds` when generation needs annotation guides and authoritative sources. Match prepared paths to `interpretation.uploadPlan` by `assetId` and `purpose`, and upload in one `upload_files` call: `annotation_guide` gets `scope: "mask"` (hides the intermediate from the user library; does **not** make visible marks a provider mask) and `authoritative_source` gets the default `scope` (`user`). Never expose an annotation guide as a reusable user-library material.
5. Treat only `materialReferences` / `materialIds` / `materialTokens` returned by this exact revision intent as existing Renoise materials (do not prepare/upload them or pull other page-pool materials). Add them to `estimate_cost` and `create_tasks` `references` (`reference_image` / `reference_video`, adjusted only when user semantics require another compatible role).
6. Complete model routing and every deterministic prompt transformation first (material tokens, Seedance-only time suffixes, preservation constraints, edit trigger) so the preview shows the exact `create_tasks` prompt. Do not rewrite prompt text after approval.
7. Run `estimate_cost`, then follow the Renoise tools' approval rule for paid work: show the complete final prompt (including automatic time tokens and edit triggers) in a fenced block with model, type, resolution, duration/ratio, ordered material IDs and roles, estimated credits, and balance; end your turn and wait for explicit approval. Do not call `create_tasks` in the same turn that first presents the proposal.
8. Pressing **Send annotation** approves only the structured annotation intent, never an unseen prompt or price—neither does an earlier "直接生成", "生成最终结果", or "按标注生成".
9. After approval, call `create_tasks` once with the exact approved prompt and arguments. Any prompt, model, parameter, material, or price change invalidates the approval and requires a new proposal. Reuse the returned task ID with `wait_tasks`; never recreate merely because a wait returned early.
10. Return the final generated result directly in the current conversation. The board is an input surface only—never use it for result backfill, revision approval, or generated-result comparison.

## Safety rules

- Never pass an arbitrary local path to an insert tool, and never substitute the project root or home directory for the user-approved directory.
- Treat prepared material paths as short-lived, read-only inputs.
- Preserve source media and return generated results directly in the conversation.
- Do not introduce HTML, Slides, tldraw, Excalidraw, React Flow, or a second canvas runtime.
