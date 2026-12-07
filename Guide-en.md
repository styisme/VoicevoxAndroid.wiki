# Guide (in the app)

The app ships a nine-chapter guide, running from "make one sentence speak" all the way to
"lend the voicebanks to your computer". This page is its table of contents and entry points,
for anyone who wants to read it before installing.

## Six stops in one run (0.34.0)

The button on the home page no longer just walks the chat screen: it strings six feature screens into one route.

```
chat → voicebanks → singing → one-line synthesis → system read-aloud → settings and the API
```

Each segment's last step reads "Next: ..." and carries you over, and the next screen puts its own overlay on.
After the sixth stop it returns to chat and clears the tour screens so they do not linger. 18 steps in total.

Three entry points lead to the same content: the toolbar icon on the home page (the whole route), the first-run
prompt (accept and it starts), and the settings card (the written contents, from which any single chapter can run
its own page tour). The bubble is a Material 3 card, the highlight ring uses the theme primary, and both light
and dark follow the theme.

## How to open it

| Entry | What you land on |
|---|---|
| **First launch** | asks once "Walk through it with me?". Accepting **starts the tour right on the chat page**, no jump to another screen; skipping means never asked again |
| **Guide icon** in the chat toolbar | the whole route, six stops |
| Settings → the **Guide** card → Open the guide | Contents |

Skipping the first-run prompt never loses it: the guide has no "read" state, and all three entries stay.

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

## The page is dimmed, one spot is lit, your tap moves it

Since 0.33.0 the guide is not only text: on the real screen everything is dimmed except one hole where the tap
belongs, with a small bubble saying what this step is about.

- **The tap is forwarded to the real control**, not simulated on its behalf: the dropdown really opens, the button
  really spins, so what you see is your own tap.
- **Tapping elsewhere does not count**: touches outside the hole are swallowed so a stray finger cannot hit
  another button; miss it and the step stays put, without nagging.
- **The hole follows the layout**: when the keyboard pushes the screen up or a list scrolls, it is re-measured
  every 400 ms instead of staying where it was.
- **The last step may only explain**: the top-right menu opens a menu that would push the overlay away, so that
  step just highlights and continues from the bubble button.

Four steps on chat (pick a voice, type a line, tap synthesize, top-right menu) and four on singing (pick a singer,
add a track, tap the piano roll, export menu). Other screens have no on-screen tour yet and use the text version.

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
