# Talking: make it read text aloud

The talk screen is one card per sentence: send a paragraph, it splits into sentences, each card is synthesised
and replayed on its own. Editing one sentence doesn't re-render the whole paragraph, and long text won't stall.

## 1. The screen

| Where | What |
|---|---|
| Top dropdown | Voicebank (character / style) for this message |
| Top hint | Auto-follow explanation |
| Middle | Cards, one per sentence |
| Bottom field | The text to speak |
| Send / Stop | Synthesise and read / stop now |

## 2. Send a sentence

1. Type. Japanese goes through as kana/kanji; pure Chinese is first mapped to Mandarin-approximate katakana (on by default) — see [Chinese reading](Chinese-en).
2. Press "Send". The card appears as `Waiting`, becomes `Synthesising…`, then `Speaking…`.
3. "Stop" halts playback; the sentence being synthesised is allowed to finish, the rest of the queue is dropped.

## 3. Splitting and line breaks

- **Auto sentence split** on sentence-final punctuation (。！？…), with a secondary split on commas for long ones.
- **Auto line break** keeps a long sentence from becoming one unreadable line.

Both can be turned off in [Settings](Settings-en). Whatever it produces becomes the cards; if the split is bad,
just edit that card's text and resend.

## 4. What a card can do

| Action | How | Result |
|---|---|---|
| Replay | Tap the card | Plays from cache, no re-synthesis |
| Edit text | Tap the text area | Resend; only that card is recomputed |
| Per-mora editing | Long-press the card | Opens the per-mora editor: pitch, length, per-syllable detail |
| Batch edit | Menu "Batch edit" | Multi-select cards: shift pitch, scale duration, swap voicebank, clear edits |
| Clear | Menu "Clear conversation" | Removes everything |

**Per-mora editing** changes what the engine analysed (pitch, length, consonant length). An edited card is
marked and synthesised as a whole sentence instead of from cache — slower the first time, cached afterwards.

**Batch edit** is for "the whole take is too fast": select all → duration ×1.2 → apply. It stacks, and
"Clear edits" undoes the stack.

## 5. Play all messages and auto-follow

- **Play all messages**: from the first card to the last without stopping (menu item of the same name).
- **Auto-follow**: the card being read scrolls into view and the current sentence is highlighted. Manual
  scrolling pauses follow for 2.5 seconds; turn it off entirely in settings.

## 6. Draft

Changes are written to a draft in app-private storage (immediately on leaving the app). Next launch shows
`Restored N items`. There is only one draft and a new conversation overwrites it — export if you want to keep it.

## 7. Single-sentence synthesis

Menu "Single sentence": a small panel with text, voicebank, speed, pitch, intonation, "Synthesise and play" and
"Export WAV". For grabbing one short audio clip without building a conversation.

## 8. Exporting audio

| Export | Result |
|---|---|
| Single sentence → Export WAV | One 24 kHz / 16-bit / stereo WAV |
| Menu → Export all audio | One WAV per sentence, packed in a zip |

Uses SAF: it writes exactly where you point, no storage permission needed.

## 9. Interop with the VOICEVOX editor (`.vvproj`)

- **Import**: reads `talk.audioItems` in `audioKeys` order, restores the styleId when that style exists locally,
  otherwise falls back to the current voicebank. Blank items are counted as skipped.
- **Export**: every card is analysed into a fresh `AudioQuery`, so the mora and pitch in the file are the
  engine's real output — the desktop editor opens it and can keep editing.

> The same `.vvproj` extension also holds **singing** projects. Since 0.29.0 the app tells them apart: open a
> singing project here and it offers to take you to the sing screen. See [Projects](Projects-en).

## 10. A typical workflow (voice-over for a short video)

1. Paste the whole script, send.
2. Listen; for sentences that rush, select those cards → batch edit → duration ×1.15.
3. For a badly split sentence, edit that card's text and resend.
4. Export all audio → drop the WAVs into your editor in order.
5. Keep a copy as `.vvproj` if you may want to revise later.
