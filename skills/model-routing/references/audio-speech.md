# Audio Routing — Speech, Sound Scenes, and SFX

Use the most specific row that fits.

## Decision Order

| Task | Prefer | Why |
|---|---|---|
| Voice-over, narration, read script, or two-person dialogue — speech only, exact lines | `gemini-3.8-flash-tts` | Reads exact text in one of 30 preset voices, or two speakers with a voice each; length and price follow text. |
| Acted delivery (whispering, laughing, crying, shouting), or voice cloned from 1–6 authorized clips — speech only | `seed-audio-1.5` | Speech-only scene: speaker voice, emotion, and pace with exact lines, no effects/music. Billed per started minute, so batch short lines into one task; use Gemini TTS when a plain preset voice suffices. |
| Complete sound scene with spoken lines (dialogue + SFX/ambience/music), >2 speakers, cloned voices (up to 6 clips), or long audio drama/podcast | `seed-audio-1.5` (live audio default) | Up to 6 min, strong multilingual speech, timing control over soundscape. Must contain exact spoken lines (mood/music-only prompts are rejected); billed per started minute. |
| Soundtrack for a silent video (dialogue, SFX, ambience, music timed to picture) | `seed-audio-1.5` with `reference_video` | Generates audio against the picture (plus optional voice clones) to lay under video in the edit; priced higher per minute. |
| Translated speech track only (for editing), a language ElevenLabs Dubbing lacks (`vi`, `th`, `es-MX`, `pt-PT`), or pinned terminology | `seed-audio-1.5` with `speech.mode: "dubbing"` | Re-voices dialogue keeping speaker timbre, emotion, and speaking intervals; `speech.glossaries` pins names/terms. Returns audio only (use `eleven-dubbing-v1` for a finished mp4). |
| Sound effects or ambience with no spoken lines (Foley, impact, whoosh, UI, ambience loop, stinger) | `eleven-sfx-v2` | Exact length 1–30s, billed per second; layer multiple effects in the edit. Seed Audio rejects prompts without speech. |

## Prompting Styles

### Gemini 3.8 Flash TTS — the exact lines, read

```text
prompt: Welcome back. Today we...
voice: Sulafat

prompt: Joe: We made it!
        Jane: Barely.
speakers: [{name: Joe, voice: Puck}, {name: Jane, voice: Kore}]
```

- **Prompt contains only the spoken words.** Never include delivery notes, stage directions, or parentheticals in any language—the model reads them aloud ("Say warmly: Hello" is spoken as "Say warmly, hello").
- Set tone via the chosen `voice` (style per voice in live guidance); shape pace and pauses with punctuation and line breaks.
- One speaker: pick `voice`. Two speakers: omit `voice`, give `speakers` two distinct names, and write one turn per line as `Name: line`.
- Speech only (no music/SFX/ambience). Write lines in the spoken language and split long scripts under the live prompt limit.

### Seed Audio 1.5 — sound-scene script

```text
Setting/acoustics: ...
Continuous sound bed: ...
Speaker A (age, accent, timbre, emotion, pace): "Exact line."
Action-tied SFX: ...
Speaker B (...): "Exact line."
Music cue and ending: ...
```

- Direct full scenes as scenes; for acted speech only, put delivery in the speaker description (`Speaker A (young woman, whispering, frightened, slow)`), never inside quoted lines, and omit effects/music. ElevenLabs TTS is no longer routed: acted single-speaker lines and cloned voices come here.
- Match prompt language to dialogue language. Every prompt must include verbatim spoken lines after a speaker (`A woman says: "Let's go."`); send speech-free SFX/ambience to `eleven-sfx-v2` and music to a music model.
- Clone only the user's own voice or a voice they are authorized to use, never a public figure or another person without consent; each reference clip should be one clean speaker with no music or overlapping voices.
- Coarse timestamps work across sound layers (`0:00–0:08 rain on a tin roof; 0:05 door slams`); split very dense multi-minute scripts. With `reference_video`, tie cues to on-screen events rather than rigid timestamps.
- Dubbing ignores the prompt: set `speech.targetLanguage` and optional `speech.glossaries`.

### ElevenLabs Sound Effects — one sound, described physically

Describe source, action, material/texture, and acoustic space ("heavy oak door slams shut in a stone hallway, short echo"). Set duration to the effect's real length; request one effect per task and layer in the edit.
