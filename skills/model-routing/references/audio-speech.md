# Audio Routing — Speech, Sound Scenes, and SFX

| Task | Prefer | Why |
|---|---|---|
| Play a supplied recording as given | Use the source in the edit | Keep its requested ranges. Clone only for authorized new speech. |
| Narration or two-speaker dialogue with fixed lines | `gemini-3.8-flash-tts` | Speech only, 30 preset voices. Check names, numbers and turn order. |
| One authorized voice sample, natural narration or a series of short lines in the same voice | `fish-s3-pro` | Tied for first in independent speech votes, 68 languages. Attach one clean 10–30s clip for instant cloning. Reuse its material ID across tasks. |
| Expressive single-speaker performance, with a preset or one authorized sample | `fish-drama-3` | Acting over polish (ranks below S3 Pro on audio quality). Put acting cues directly before the affected words. |
| Multiple authorized voice samples, or single-speaker acting or cloning when Fish is unavailable | `seed-audio-1.5` | Put delivery in the speaker description and omit SFX/music for speech alone. Batch short lines for per-minute billing. |
| Complete sound scene with spoken lines (dialogue + SFX/ambience/music), >2 speakers, cloned voices (≤6 clips), or long audio drama/podcast | `seed-audio-1.5` (live default) | Up to 6 min, multilingual (dubbing and video-timed voice strongest in Chinese and English), timed soundscape. **Requires verbatim spoken lines** (mood/music-only prompts are rejected); billed per started minute. |
| Soundtrack for a silent video timed to picture | `seed-audio-1.5` with `reference_video` | Generates audio against the picture (+ optional voice clones) to mix in edit; higher per-minute rate. |
| Translated speech track only (for editing), a language ElevenLabs Dubbing lacks (`vi`, `th`, `es-MX`, `pt-PT`), or pinned terminology | `seed-audio-1.5` with `speech.mode: "dubbing"` | Preserves timbre/emotion/intervals; `speech.glossaries` pins terms. Returns audio only (use `eleven-dubbing-v1` for dubbed mp4). |
| Sound effects or ambience with no speech (Foley, impact, whoosh, UI, ambience loop) | `eleven-sfx-v2` | Exact 1–30s, billed per second; layer multiple effects in the edit. |

## Provider Quirks

- **Gemini 3.8 Flash TTS.** One speaker: only spoken words in `prompt`. Use `voice` for tone and punctuation for pace. Two speakers: omit `voice`, set two distinct `speakers`, one `Name: line` per turn. If labels are spoken or lines skipped, split the affected turns into single-speaker takes with the same voices. Respect the live text limit.
- **Fish Audio:** Check `list_models` first. Clone only the user's own voice or a voice they are authorized to use. Attach one `reference_audio` (ideally 10–30 seconds of clean solo speech, up to 30 seconds and 10 MiB) and omit `voice`. Transcription is automatic and the task creates no saved voice. For a preset, omit the reference and pick `Adrian` (default), `Delia`, or `Sheila`. Send the exact new lines as `prompt`, for example `[whispers] I found the key.` Keep file names, speaker labels, sample transcripts and production notes out of the script. Omit `speakers`, `speech`, and duration. Estimate with the final text because billing uses UTF-8 bytes. If the selected model is unavailable, use the Seed format below.
- **Seed Audio 1.5.** Put directions outside quoted lines (`A (whispering): "Hello"`). Use clean, authorized solo references. Split dense dialogue at turns. Check words and speaker order before mixing. Use coarse timestamps or tie cues to `reference_video`. Dubbing ignores the prompt and uses `speech.targetLanguage` and optional `speech.glossaries`.
- **ElevenLabs SFX (`eleven-sfx-v2`):** Describe source, action, material, and space; set duration to the real length; one effect per task.
