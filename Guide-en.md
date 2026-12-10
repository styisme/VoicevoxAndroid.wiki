# The in-app guide

The guide is not a document. It is a **layer on top of the real screen**: everything is dimmed except one hole where you
should tap, with a small card explaining the step. You tap the actual control, so finishing the tour means you have
already used the app once.

## 1. The only entry point

Settings, the "Guide" card, button **Show me now**.

> Since 0.41.0 the old text guide (index page, chapter pages, 62 strings) is gone, and so are the compass icon in the
> talk screen toolbar and the first-launch "want to see the guide?" prompt. The same feature used to have four entries;
> skip once and you could never find it again. Now only this one card remains.

Page 8 of the first-run setup also starts it: "Show me now" jumps into the talk screen and, when the tour ends (or is
skipped), **lands on page 9 directly** instead of dropping you somewhere in Settings.

## 2. The route: six screens, 21 steps

| Stop | Screen | Steps | What it teaches |
|---|---|---|---|
| 1 | Talk | 4 | Pick a voice → write a line → press synthesize → everything else is in the top-right menu |
| 2 | Voicebanks | 2 | Tap a character to use it → for new voices, the top-right menu |
| 3 | Sing | 4 | Choose who sings → add a track → tap once on the piano roll → import/export in the top right |
| 4 | Single sentence | 4 | The panel has its own voice picker → three sliders → write the line here → loop and export in the top right |
| 5 | System speech | 3 | Pick the TTS voice → enable it in the system → length and pauses |
| 6 | Settings | 4 | This row leads to voicebanks / lending the engine to a computer / detailed speech settings / the rest of the switches |

Screens hand over automatically: the last step of one page jumps to the first target of the next.

## 3. Two kinds of step: TAP and SHOW

- **TAP**: the hole is a real hit area and only a tap completes it. Talk, voicebanks, sing, single sentence and speech use this.
- **SHOW**: explained, not tapped. **All four Settings steps are SHOW** — every row on that page takes you somewhere else
  (voicebanks, speech settings, starting the server), so a tap would end the tour early. Only the bubble's "next" advances.

## 4. Leaving early

- The bubble's "skip": normally you stay on the current page (you are looking at it, no need to drag you away); in the
  first-run setup skipping returns to the last page.
- **Finishing the tour**: normally back to the talk screen, with every Activity the tour opened cleared off the stack;
  in the first-run setup back to page 9.

## 5. Small details that matter

- The bubble prefers below the hole, then above, then pinned to the bottom, and is finally **clamped inside the container**
  so the button is never off-screen.
- When the target is outside the viewport it is scrolled into view first (long pages like Settings depend on this), with
  96 dp of headroom above and below for the bubble; steps already visible do not scroll, so the page does not jump.
- The bubble is a Material 3 card and follows the theme, including dark mode and dynamic colour.
