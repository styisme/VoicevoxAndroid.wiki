# The piano roll

The roll fills the middle of the sing screen. **Time runs left to right (in ticks), pitch bottom to top.**
A block is a note; the kana at its top-left is the lyric; the diagonal line below is pitch tuning; the polyline
across is volume.

## 1. Five tools

The toolbar decides what pressing on empty space does:

| Tool | On empty space | On a note |
|---|---|---|
| **Select** | Drag = pan the view | Tap = select; drag = move; right edge = resize; long-press = edit |
| **Box** | Drag a rectangle to select (additive) | Same as select |
| **Note** | Tap = new note (snapped duration) | Drag = move |
| **Erase** | Swipe to delete | Swipe to delete |
| **Dynamics** | Drag horizontally to draw the dynamics curve | Drag to set the dynamics at that point |

Scrolling/zooming: scroll vertically for range, horizontally for time. Three vertical zoom levels in the menu:
"Taller rows", "More notes on screen", "Fit all notes".

## 2. Note gestures

| Goal | Gesture |
|---|---|
| Create | Note tool, tap empty space |
| Change pitch | Drag up/down |
| Change position | Drag left/right |
| Change length | Drag the **right edge** |
| Edit lyric / exact pitch and length | Long-press → dialog |
| Multi-select | Box tool rectangle, or tap several with Select |
| Deselect | Tap empty space (Select tool) |

In the dialog: lyric in kana; pitch as a MIDI number (24–108, 60 = C4); duration in ticks (480 ticks = one beat at
the default tpq of 480).

## 3. Snap

"Snap" on the toolbar sets the grid for creating and moving: off / 1/1 / 1/2 / 1/4 / 1/8 and so on.
Use 1/4 or 1/8 for regular rhythms; turn it off for free placement.

## 4. Undo / redo

Menu "Undo" / "Redo". **One gesture is one step**: dragging a note, painting a volume stroke, deleting a
selection are each one undo — never "one undo per pixel". The stack holds whole-project snapshots, so adding a
track or pasting is undoable too.

## 5. Copy, paste, transpose, delete

| Menu | Effect |
|---|---|
| Copy selection | Copies notes to the clipboard as offsets from the first note |
| Paste | Pastes at the playhead; orphan holds (`＋` with no previous note) degrade to `ー` |
| Transpose… | Moves selected notes by N semitones (negative = down) |
| Delete selection | Removes them |

Paste keeps relative timing, so copying a bar and pasting at the next bar line stays in rhythm.

## 6. Loop

Menu "Loop": the **selected notes' range** becomes the loop; "Sing" then jumps back at the end. Tap again to
disable. For grinding one bar.

## 7. Follow playback

Menu "Follow playback: on/off". Scrolls to keep the playhead visible — essential on long songs.

## 8. Vertical zoom

- **Taller rows**: notes are tall, lyrics readable, good for detail work
- **More notes**: about three octaves on screen, good for writing across a range
- **Fit all notes**: whole song at a glance, good for spotting a stray high note

## 9. Menu reference

| Item | What it does |
|---|---|
| Open file… (auto-detect) | Any supported project, detected and imported |
| Import .ustx / .ust (multi) / .vvproj / project (.vvmproj) | Per-format entries |
| Export .ustx / .vvproj / project / WAV / MP3 | See [Export](Export-en) |
| Sync to xxx | Appears after exporting `.ustx` / `.vvproj`; writes straight back |
| Import audio track… | Backing or reference audio |
| Load demo / Clear | Demo melody / clear the current track |
| Clear tuning / Clear dynamics | Wipe a curve |
| Vibrato… | Add vibrato to selected notes |
| Hold (＋) | Mark selected notes as holds / unmark |
| Auto-split syllables | Split lyric-with-spaces notes into syllables |
| Transpose… / Copy / Paste / Delete selection | Batch editing |
| Loop / Follow playback / three zoom levels | View |
| Play from the beginning / Clear synth cache | Playback and cache |
| Cancel export | Only while exporting |
