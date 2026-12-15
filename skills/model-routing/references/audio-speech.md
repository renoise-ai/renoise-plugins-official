# Audio Routing — Speech, Sound Scenes, and SFX

| Task | Prefer | Why |
|---|---|---|
| Voice-over, narration, read script, or two-person dialogue (speech only, exact lines) | `gemini-3.8-flash-tts` | Reads exact text in 30 preset voices, or 2 speakers with a voice each; priced by text length. |
| Acted delivery (whispering, laughing, crying, shouting) or voice cloned from 1–6 authorized clips (speech only) | `seed-audio-1.5` | Put emotion/delivery in speaker description, omit SFX/music. Billed per started minute—batch short lines into one task. |
| Complete sound scene with spoken lines (dialogue + SFX/ambience/music), >2 speakers, cloned voices (≤6 clips), or long audio drama/podcast | `seed-audio-1.5` (live default) | Up to 6 min, multilingual, timed soundscape. **Requires verbatim spoken lines** (mood/music-only prompts are rejected); billed per started minute. |
| Soundtrack for a silent video timed to picture | `seed-audio-1.5` with `reference_video` | Generates audio against the picture (+ optional voice clones) to mix in edit; higher per-minute rate. |
| Translated speech track only (for editing), a language ElevenLabs Dubbing lacks (`vi`, `th`, `es-MX`, `pt-PT`), or pinned terminology | `seed-audio-1.5` with `speech.mode: "dubbing"` | Preserves timbre/emotion/intervals; `speech.glossaries` pins terms. Returns audio only (use `eleven-dubbing-v1` for dubbed mp4). |
| Sound effects or ambience with no speech (Foley, impact, whoosh, UI, ambience loop) | `eleven-sfx-v2` | Exact 1–30s, billed per second; layer multiple effects in the edit. |

## Provider Quirks

- **Gemini 3.8 Flash TTS:** **Prompt holds only the words to be spoken.** Any delivery direction, stage note, or parenthetical in any language is read aloud ("Say warmly: Hello" → spoken as "Say warmly, hello"). Set tone via `voice` (live guidance lists style per voice) and pacing via punctuation/line breaks. Two speakers: omit `voice`, pass two distinct names in `speakers`, and format turns as `Name: line`. Speech only; split long scripts under the live prompt limit.
- **Seed Audio 1.5:** ElevenLabs TTS is no longer routed—acted speech and cloned voices come here. Put acting direction in the speaker tag (`Speaker A (young woman, whispering, slow): "Exact line."`), never inside quotes. Every prompt must contain verbatim spoken lines; send speech-free SFX to `eleven-sfx-v2` and music to a music model. Clone only the user's own voice or a voice they are authorized to use (clean single-speaker clips, no music/overlap). Coarse timestamps work across layers; with `reference_video`, tie cues to on-screen events. Dubbing ignores prompt—use `speech.targetLanguage` and optional `speech.glossaries`.
- **ElevenLabs SFX (`eleven-sfx-v2`):** Describe source, action, material, and space; set duration to the real length; one effect per task.
