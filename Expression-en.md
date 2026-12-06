# Expression: pitch, volume, vibrato, holds

"Why does theirs sound human and mine sound like a machine?" It's almost always these four. They live **only in
this app's own project data** (draft and `.vvmproj`) — exporting `.ustx` / `.vvproj` warns that they'll be lost.

## 1. Pitch pencil

- Pick the "Pitch" tool, then **drag horizontally on a note** to draw an offset curve, ±12 semitones.
- Stored as points (`position` in ticks + `semitone`), linearly interpolated, ends held.
- Menu "Clear pitch" wipes the track's curve.

Typical uses: a long note falling 0.3 semitones at the tail; or lifting one note 0.2 semitones to fix a flat.

## 2. Dynamics curve (力度)

- Pick the "Dynamics" tool and drag horizontally: **the middle line is the original volume**, up is louder
  (up to 4×), down is softer (down to silence).
- Linearly interpolated between points; an empty curve means 1.0 everywhere.
- Menu "Clear dynamics" resets it.

This is a per-point multiplier, not the track fader — the latter is the dB field in the track bar.
Typical uses: first note of a phrase at 0.85, phrase ending fading to 0.6. Immediately less machine-like.

## 3. Vibrato (three knobs)

Select notes → menu "Vibrato…":

| Knob | Range | Meaning |
|---|---|---|
| Depth | semitones (0 = none) | 0.2–0.4 is natural J-pop; above 0.8 sounds operatic |
| Rate | Hz, usually 5–6 | Higher = faster wobble |
| Delay | 0–0.9 | How long after onset the vibrato starts, as a fraction of the note. 0.2 = first 20% straight |

Same semantics as OpenUtau: computed per frame, sinusoidal, starting at note start + delay. Selecting several
notes applies it to each. Menu "Clear vibrato" removes it.

> Delay matters: without it a long note wobbles from the very first sample — like a worn tape. 0.2 makes it
> sound sung.

## 4. Hold notes `＋` (the OpenUtau way)

To hold one syllable for two and a half beats, the old UST trick is another note with lyric `+`: it **does not
re-articulate**, it just extends the previous note. OpenUtau draws it as a pale block with a `+`; so does this app.

- Select notes → menu "Hold (＋)" → lyric becomes `＋`, drawn as a dashed pale block on the previous note's row.
- Again → back to `ー` (cancel the hold).
- Both full-width `＋` and ASCII `+` are accepted.

Merge rules (all in `SongScore.effectiveNotes()`, which chunking, windowing, export and the engine all use):

1. **By end difference, ignoring the hold's own pitch**: `max(prev.end, hold.end) - prev.start`. The hold isn't
   synthesised, so its own pitch would only lie.
2. **Several consecutive `＋` merge in order** into one long note.
3. **A `＋` with no previous note** degrades to `ー` (actually sung, never silent).
4. **30-second cap per merged note**: stops a slip of the finger from creating a minutes-long note, which would
   blow up the engine's O(n²) attention.
5. A merged note **is never split at a chunk boundary** — splitting would re-articulate the second half and
   sound like a click.

Gotchas:

- Vibrato or pitch drawn on a hold does **nothing** — it isn't sung; put them on the preceding note.
- A hold that doesn't touch the previous note's end is **normalised** on save/import (snapped to the previous
  end, pitch follows the previous note).
- Orphan `＋` notes arriving via paste become `ー`.

## 5. Where each expression can be stored

| Target | Pitch | Volume | Vibrato | Hold `＋` |
|---|---|---|---|---|
| Draft (autosave) | ✅ | ✅ | ✅ | ✅ |
| `.vvmproj` | ✅ | ✅ | ✅ | ✅ (stored as-is, not pre-merged) |
| `.ustx` | ✅ (OpenUtau's own pitch semantics) | ❌ | ⚠️ field exists, different meaning | ✅ |
| `.vvproj` (song) | ✅ (per-frame Hz) | ❌ | ❌ | ⚠️ as a plain note |
| WAV / MP3 | ✅ | ✅ | ✅ | ✅ (obviously, it's audio) |

So: **after tuning, save a `.vvmproj` first**. When exporting `.ustx` / `.vvproj` with vibrato or volume present,
the app warns instead of silently dropping your work.
