# Guide (in the app)

The app ships a nine-chapter guide, running from "make one sentence speak" all the way to
"lend the voicebanks to your computer". This page is its table of contents and entry points,
for anyone who wants to read it before installing.

## How to open it

| Entry | What you land on |
|---|---|
| **First launch** | Asks once: "Want the guided tour?" Start goes straight into chapter 1; Skip means it never asks again |
| Chat overflow menu → **Guide** | Contents |
| Settings → the **Guide** card → Open the guide | Contents |

Skipping the first-run prompt never loses it: the guide has no "read" state, and both entries stay.

## The nine chapters

1. **Make one sentence speak** — the smallest loop on the chat screen: pick a voice, type, synthesize.
2. **Cards, continuous play, export** — everything on that one screen.
3. **Voicebanks: bundled, downloaded, your own** — read this when you want more characters.
4. **Single-sentence synth and three sliders** — for one line, or when you only want to tweak parameters.
5. **The singing screen and piano roll** — notes, dynamics, vibrato, sustain.
6. **Three project formats** — talk, sing, and opening a file from a file manager.
7. **System TTS** — let other apps read text with your voices.
8. **Local API** — lend the voicebanks to software on your computer.
9. **Settings, language, logs** — every remaining switch lives here.

## Inside a chapter it is one step at a time

A chapter is not an essay, it is a sequence of actions. The screen only ever shows **the current step**:

- The card first says **what to tap now** (for example, "open the menu at the top right of the chat page"), then
  **what should appear** (for example, "the menu opens downward, first item is the guide"). The second half is a
  check the user can perform, instead of tapping and hoping.
- Tap **"Done, next step"** to advance. Finished steps collapse into checked lines above, so scrolling never loses
  the count.
- Rotating the screen restores the current step, not step 1.
- The last step of the last chapter becomes **"That is this chapter"**: a wrap-up, a button into the real screen,
  and "Read this chapter again".

42 steps across nine chapters: 5 for making a sentence sound, 5 for cards and continuous play, 5 for voicebanks,
5 for single-sentence synthesis, 6 for singing, 4 for project files, 4 for system read-aloud, 4 for the local API,
4 for settings and logs.

## When a step does not work

- If the "you should see" line does not appear, the previous step probably did not land. Go back one step and
  re-check, or use "Read this chapter again" and start the chapter over.
- To skip a chapter, open the contents from the top-right and pick another; your progress is kept.

## Start anywhere

All nine rows in the contents are tappable, so you enter whichever chapter you need. "Back / Next" only moves
inside that sequence, and the last chapter turns into "Done".

Most chapters end with a button that takes you to the screen it just described: finish chapter 3 and jump into
the voicebank manager, finish chapter 5 and open the singing screen. Reading is rarely the problem; not finding
that entry afterwards is.
