# Singing: draw a melody from scratch

The sing screen is a piano roll: time on the horizontal axis, pitch on the vertical, each block a note, each
block's kana the lyric. It follows OpenUtau's mobile approach while keeping only what's pleasant to edit on a
phone.

## 1. The screen

| Where | What |
|---|---|
| Top "Singer" | Which singing style: the bundled `s0.vvm`, 82 singing styles; the score-reading teacher is 波音リツ / normal (6000) |
| Top "Tempo (BPM)" | Tempo for the whole song |
| Middle | The roll: notes, tuning curve, dynamics curve |
| Bottom toolbar | Select / box / note / erase / dynamics, snap, undo-redo |
| Bottom buttons | Sing / Stop |
| Track bar | Multi-track: add, switch, mute, solo, gain, pan |

## 2. Three steps to hearing something

1. Menu → "Load demo": lays down a demo melody (notes and lyrics).
2. "Sing": renders while playing, so the first window sounds immediately.
3. Edit: with the Select tool tap a note, drag to move, drag the right edge to resize, long-press to edit.

## 3. Drawing your own

1. Switch the toolbar to "Note".
2. Tap an empty spot → a note is created with the snap duration.
3. Drag it: left/right to move, up/down for pitch, right edge for length.
4. Long-press → edit dialog: lyric (kana), pitch (MIDI 24–108), duration.
5. Lyric is kana, e.g. `ら`. **One note, several syllables**: separate with spaces (`ら ー め ん`); on save
   "auto split" turns it into several notes with the duration divided evenly and the remainder on the last.

> Anything that isn't kana is rejected: the engine sings kana, it can't guess a kanji's reading.
> To sing in Chinese you must convert to kana readings yourself — see [FAQ](FAQ-en).

## 4. Importing an existing score

Menu "Open file… (auto-detect)" opens:

| Format | Notes |
|---|---|
| `.ustx` | OpenUtau project, multi-track, pitch and lyrics included |
| `.ust` | UTAU single-track text project, **multi-select**: pick several and they become tracks by filename |
| `.vvproj` (song) | VOICEVOX editor singing project |
| `.vvproj` (talk) | Recognised as a talk project and handed to the talk screen |
| `.vvmproj` | This app's full project, vibrato and volume included |

Every import fills in a default singer when the score has none — otherwise the track is silent.

## 5. Tracks and audio tracks

- **Track lanes (0.46.0)**: one row per track above the roll, on a shared timeline — singing tracks draw note
  bars, audio tracks draw a waveform block. Tap a row to make it active, long-press to open that track's
  settings; up to 4 rows are shown, more tracks are reached from the top track bar. The menu can hide
  the lane strip; the roll then takes the whole area.
- **Add track** with "+" in the track bar. Each track has its own singer, notes, pitch, volume.
- **Audio track**: menu "Import audio track…", pick an audio file; it is decoded to a 24 kHz mono cache and
  placed in **its own waveform lane**. Drag the middle to move it, the left edge to trim the head (the right
  end stays put) and the right edge to trim the tail; the block shows its start and end time. Playback and
  export read PCM from start + trim with the block length, padding silence before the start and cutting at
  the tail. Handy for a backing track or a reference vocal.
- **Mix**: per-track `Gain (dB, 0 = as-is)`, `Pan (-100 left .. 100 right)`, `Mute`, `Solo`. If any track is
  soloed, only soloed tracks sound.

Audio tracks are **not** written into `.ustx` / `.vvproj` (those formats have no concept of one); they only
live in `.vvmproj`.

## 6. Listening

"Sing" renders 512-frame windows and plays as it goes, so you hear the start quickly; the scrollbar shows the
window. "Stop" halts immediately.

Rendered windows are cached (same notes/pitch/volume → read from disk), so the second listen starts instantly.

## 7. Saving

- **Autosave**: a draft every 1.5 s and immediately on leaving; next launch says "Restored from autosave".
- **Export project (`.vvmproj`)**: the one that keeps vibrato and volume. See [Projects](Projects-en).
- `.ustx` / `.vvproj` work too, but **cannot store vibrato or volume** — the app warns you when exporting.

## 8. A typical workflow (a short cover)

1. Import the original `.ustx` (or multi-select `.ust` files).
2. Pick a singer per track, press "Sing" and listen.
3. Off-pitch spots: use the Tune tool and drag the curve back.
4. Long notes need vibrato: select them → "Vibrato…" → depth 0.3, rate 5.5, delay 0.2.
5. "One syllable held two and a half beats": stretch the note, or add a note with lyric `＋`
   (see [Expression](Expression-en)).
6. Export MP3, or save `.vvmproj` first.

## Per-phoneme lengths (0.45.0)

Select a note and choose "Phoneme lengths" from the menu.

| Parameter | Range | Effect |
|---|---|---|
| Consonant scale | 0.2–4.0 | Stretches the k / s / t onset, making articulation heavier or crisper |
| Vowel scale | 0.2–4.0 | Stretches the voiced part itself; this is not the same as dragging the note's right edge |

"Reset to 1.0" returns both scales to the engine default. Scales live on the note and survive in both `.vvmproj` and `.vvproj`.
They are applied after the frame query is created and before pitch edits are written, so tuning points stay on the right frames.
Limitation: the scale only reaches a phoneme if core fills `FramePhoneme.noteId` from the score; when it does not, synthesis still runs but the scale has no effect. Only the arithmetic is covered by unit tests so far.
