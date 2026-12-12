# Settings

Entry: the gear at the top right of the talk screen. The page is a row of shortcuts plus ten cards; everything applies
immediately, nothing needs a restart.

## 0. The four shortcuts at the top

| Button | Goes to |
|---|---|
| Voicebanks | Installed banks, downloads, GitHub install, `.vvm` import |
| Sing screen | Straight into the piano roll |
| System speech | The TTS parameter page (syllables, pauses, pitch, waveform) |
| Single sentence | A small panel to synthesize one line |

## 1. Appearance and language

- **Language**: system / 简体中文 / 繁體中文 / 日本語 / 한국어 / English (five since 0.45.0; the Settings menu listed them all from 0.45.1).
  Switching rebuilds the UI — **drafts and projects survive** — and character and style names switch with it; Traditional Chinese
  reuses the Simplified translations with character conversion, Korean uses the English character names.
- **Theme**: system (default) / light / dark. Status and navigation bars flip too, so no "dark page, light status bar" seam.
- **Dynamic colour**: re-colours the app from the wallpaper, **off by default**, Android 12 (API 31)+ only; on older
  versions the switch is disabled with the reason shown. It rebuilds the UI once, because the theme overlay must be re-applied.

## 2. Synthesis acceleration

- **GPU**: ONNX Runtime's hardware backend (NNAPI / GPU). Most Android devices expose no usable backend; unsupported
  phones **fall back to CPU** instead of crashing.
- **CPU**: safe, most compatible.
- Switching rebuilds the engine (a few seconds); **the sentence cache is kept**.
- The status line reports the backend actually used and why it fell back — not what you asked for.

Rule of thumb: CPU takes a few hundred milliseconds to a second per long sentence; a working GPU is clearly faster. If
switching made it slower, you are on the CPU path.

## 3. Chinese reading (ZH→JA)

Two related switches, described in [Chinese reading](Chinese-en).

| Item | Default | Effect |
|---|---|---|
| Read Chinese as approximate Mandarin | **On** | Maps hanzi to katakana that approximates Mandarin before synthesis |
| Chinese tones (experimental) | **Off** | Writes the four tones into each syllable's pitch target; the rhythm gets choppier |
| Tone strength slider | 1.0× (0–2, step 0.25) | Amplitude of the tone contours; 1.0 is the measured baseline, 2.0 is deliberately exaggerated, 0 means no contour |

With the master switch off the whole group is greyed out, and the slider also needs the tone switch on. Both apply to
**reading only**; singing is unaffected.

## 4. App updates

- Shows the current version; "Check automatically at launch (once a day)" can be turned off.
- "Check now" queries GitHub and HiWear and takes the higher version; the two can drift.
- When found, a dialog offers two sources: **Download from GitHub (recommended)** and Download from HiWear (faster in
  mainland China, limited capacity).
- The APK downloads into the private directory with a percentage and a cancel button, then goes to the system installer
  (jumping to the "install unknown apps" permission first when needed).
- Latest version only, no deltas: every package is a full 220+ MB.

## 5. Synthesis cache

- When text, voicebank and parameters are unchanged, results are reused from disk.
- Both Chinese reading switches are part of the cache key, so changing them re-synthesizes instead of replaying old audio.
- The cache never takes part in export; clearing it only costs time, never quality.

## 6. Local API

Switch, port, token, self-test and status live here; protocols and endpoints are in [Local API](Local-API-en). Off by
default and bound to `127.0.0.1` only.

## 7. In-app guide

This card is the only permanent entry: "Show me now" dims the real UI and walks six screens in 21 steps, about a minute,
stoppable at any point. See [In-app guide](Guide-en).

## 8. First-run setup

"Re-run first-run setup" walks the nine pages again. Language, acceleration, API port, downloaded voicebanks and projects
are not touched.

## 9. Import / export settings

A small JSON (`voicevox-settings.json`) holding appearance, default voicebanks (talk / sing / TTS), reading parameters,
acceleration, Chinese reading (including the tone switch and strength), auto-update, plus the local API switch and port.

| Button | What it does |
|---|---|
| Import from file | System file picker, choose a JSON |
| Import from clipboard | Paste text |
| Export to file | Save as JSON |
| Copy to clipboard | Put the text on the clipboard |

Rules: **the local API token is never exported**; unknown fields are ignored, missing fields default, out-of-range values
are clamped; a foreign JSON or one with a newer schema is rejected rather than half-applied.

## 10. Licence and credits

Terms, third-party licences and every character's 利用規約 entry point. Read [Credits](Credits-en) before publishing audio.

## 11. Log and diagnostics

- A copyable run log at the bottom of the page.
- **Share diagnostics** / **Copy diagnostics**: recent actions, engine info and the export trace (last 80 lines). With no
  share target (emulators, stripped ROMs) it degrades to copying to the clipboard.
- Paste this in a bug report; "it crashed" helps nobody. The log contains no text of yours, only lengths, times and parameters.
