# Audio Routing — Music

Use the most specific row that fits.

## Decision Order

| Task | Prefer | Why |
|---|---|---|
| Any music: vocal song (from theme or exact lyrics, optional male/female lead), instrumental, score cue, jingle, or music bed | `suno-v6` | Top blind vocal & instrumental music preference; returns two takes per task. Custom mode accepts exact lyrics and approximate length (10–360s); `song.instrumental` drops vocals. |
| Music guided by an image (mood/look of a picture or frame), or when the user names Lyria | `lyria-pro` | Composes up to ~3 min with an optional guide image. |
| Sung-lyrics song when Suno's two takes both miss and another voice is wanted | `mureka-song-9` | Dedicated sung-lyrics model (~2.5–3 min): lyrics in `lyrics` with section tags, style in `prompt`. |
| Re-sing/re-arrange a user-supplied track in a new style, keeping melody | `suno-v6-cover` | Takes the track as its one reference audio; two takes per task. |
| Continue a user-supplied track from a given second | `suno-v6-extend` | Delivers the whole song (source up to `continueAtSec` + continuation); two takes per task. |
| Add a backing arrangement to a user vocal or solo instrument recording | `suno-v6-accompaniment` | Keeps the recording and builds the band around it; two takes per task. |
| Rewrite one part of a user-supplied track between two timestamps | `suno-v6-replace-section` | Regenerates only `song.startSec`–`song.endSec`; returns just the new section (around that range, usually somewhat longer), not the whole song, two takes per task. Say so before submitting. |

## Prompting Styles

### Suno V6 — pick the mode, get two takes

```text
song: {mode: inspiration}
prompt: an upbeat summer indie-pop song about a road trip with friends, bright female vocals

song: {mode: custom, title: Paper Planes, durationSec: 150}
lyrics:
[Verse]
...
[Chorus]
...
prompt: genre, mood, tempo, instruments, vocal character
```

- Set `song.mode` every time (Extend and Replace Section have none). `inspiration`: prompt describes the song and the model writes words; lyrics/title/length are refused. `custom`: full lyrics in `lyrics` with section tags, style only in `prompt` (lyrics required unless `song.instrumental: true`).
- Each task returns two different songs (output 0 and output 1) for the price of one: show both instead of running a second task for choice.
- Length is approximate and settable only in custom mode and Extend (`song.durationSec`); inspiration runs ~2–4 min. For a video bed/cue, use custom mode with `song.instrumental: true` and `song.durationSec` near the edit's length, then fit in the edit.
- Cover, Extend, Accompaniment, and Replace Section take one authorized source track (<8 min) as reference audio—never a released commercial song. Extend needs `song.continueAtSec`, style in `prompt`, and only the new words in `lyrics`. Replace Section needs `song.startSec` and `song.endSec` (convert "0:30–0:45" to 30 and 45), no `song.mode` or `gender`, style in `prompt`, and only the replaced section's words in `lyrics`; tell the user it returns a clip to swap in, not a full song.
- Set `gender` only when asked; keep `song.version: "v6"` unless named otherwise. Describe genre, era, instruments, and vocal character—never "in the style of" a named artist.

### Lyria 3 Pro — composer brief

```text
Genre/style: ...
Mood: ...
Instrumentation: ...
Tempo/rhythm: ... BPM
Vocals: instrumental OR voice type, delivery, and language
Lyrics/theme: exact lyrics or subject
Target length: ~N seconds (approximate)
Structure: [Intro] → [Verse] → [Chorus] → [Bridge] → [Outro]
Production: mix character, era, space, dynamics
```

- Explicitly say **instrumental** when vocals are unwanted. No duration parameter: state approximate target length in the prompt and size lyrics to match.
- Label sections with `[Intro]`–`[Outro]` and place exact lyrics beneath them. Describe genre, era, instrumentation, and production rather than named-artist imitation. Use a guide image only when live roles expose it.

### Mureka Song 9 — lyrics plus a style line

```text
lyrics:
[Verse]
...
[Chorus]
...
prompt: genre, mood, tempo, instruments, vocal character
```

Put full lyrics with section tags in `lyrics` (never in `prompt`), sized to ~2.5–3 min (fixed length). Set lead gender only when it matters.
