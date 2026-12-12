# VOICEVOX Mobile — user manual

[![version](https://img.shields.io/badge/version-0.46.0-green.svg)](https://github.com/styisme/VoicevoxAndroid/releases)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/styisme/VoicevoxAndroid/blob/main/LICENSE)

**VOICEVOX's offline speech synthesis, on Android**: talking (one card per sentence), singing (piano roll), and a
system TTS engine other apps can call. Engine, voicebanks and dictionary all ship in the APK — it works offline and
never uploads your text.

🌐 [中文](Home) · [繁體中文](Home-zh-TW) · **English** · [日本語](Home-ja) · [한국어](Home-ko)

---

## Three minutes to first sound

1. **Install the APK**: grab the `arm64-v8a` build from [Releases](https://github.com/styisme/VoicevoxAndroid/releases)
   and allow "install from unknown sources". Choosing a package is covered in [Install](Install-en).
2. **Finish the first-run setup**: nine pages; the terms page only unlocks after you scroll to the end, and page 3 can
   import settings from your old phone (importing jumps straight to the last page).
3. **Say something**: type in the talk screen and press send. No sound? Start with [FAQ](FAQ-en).
4. **Want Chinese to sound Chinese**: two switches under Settings → "Chinese reading (ZH→JA)".
   See [Chinese reading](Chinese-en).

For songs: [Singing](Sing-en) → menu "Load sample", then draw your own in the [piano roll](Piano-Roll-en).

---

## What it actually does

| Capability | What you get | Where |
|---|---|---|
| **Talking** | Text split into sentence cards, synthesized one by one; replay, edit text, edit mora, batch-adjust | Talk screen |
| **Singing** | Piano roll, kana lyrics, multiple tracks + audio track, sustain, vibrato, dynamics, tuning | Sing screen |
| **Reading Chinese** | Mandarin text is mapped to katakana first; optionally the four tones are written into pitch targets | Settings → Chinese reading |
| **System TTS engine** | Other apps call `TextToSpeech` and get these voices; every character exposes ja / zh / en voices | Settings → System speech |
| **Importing other projects** | `.ustx` / `.ust` / `.vvproj` (both talking and singing) / native `.vvmproj` | "Open file…" on each screen |
| **Opening from a file manager** | Tap a project → "Open with" → this app lands on the right screen | System file manager |
| **Importing voicebanks** | "Import voicebank…" with a `.vvm`, or tap one in a file manager | Voicebanks |
| **Exporting** | Talk: single WAV, all WAVs in a zip. Sing: WAV, MP3 | Menus |
| **Moving settings** | Appearance, default voicebanks, reading params, acceleration, reading options and updates as one JSON | Settings → Import / export |
| **In-app updates** | Checks GitHub and HiWear, GitHub first, then hands the APK to the system installer | Settings → App updates |
| **Offline** | Engine, voicebanks, dictionary in the APK | — |

---

## Manual index

| Page | Covers |
|---|---|
| [Install](Install-en) | Which APK, the nine first-run pages, how to verify it works |
| [In-app guide](Guide-en) | Six screens, 21 steps: the real UI dimmed except the one spot to tap |
| [Talk](Talk-en) | Sentence splitting, cards, sequential playback, auto-follow, single-shot synthesis |
| [Singing](Sing-en) | From an empty melody to a rendered song; UST/USTX/VVPROJ import |
| [Piano roll](Piano-Roll-en) | Tools, gestures, multi-select, copy/transpose, snapping, undo, loop |
| [Expression](Expression-en) | Tune pencil, dynamics curve, three vibrato params, the `＋` sustain rules |
| [Export](Export-en) | WAV / MP3 settings, windowed rendering, cancel, troubleshooting |
| [Projects & formats](Projects-en) | Four formats, auto-detection, binding, "sync to" |
| [Voicebanks](Voicebanks-en) | Bundled / on-demand / from GitHub / local import |
| [Chinese reading](Chinese-en) | Kana approximation of Mandarin, the experimental tone switch, limits |
| [Settings](Settings-en) | Ten cards: appearance, acceleration, Chinese, updates, cache, API, guide… |
| [Local API](Local-API-en) | Lending the engine to other software: official ENGINE API + UtauTTS |
| [FAQ](FAQ-en) | Silence, crashes, broken exports, can Chinese be sung… |
| [Build](Build-en) | JDK 17 + SDK 34, command line and CI |
| [Credits](Credits-en) | Code is MIT, voices are not; what to credit |

---

## Version and requirements

- Current version **0.46.0** (`versionCode 66`)
- Requires **Android 8.0 (API 26)** or newer; the main package targets arm64, and an x86_64 package exists for emulators
- Download is 226.6 MB (talk `0.vvm` ≈ 57 MB + singing `s0.vvm` ≈ 125 MB + dictionary). After first launch the private
  directory takes roughly another 230 MB
- Signature is fixed (`CN=styisme`), so later versions **install over the old one** and keep drafts and projects

## Download channels

- **GitHub Releases** (recommended, ships `SHA256SUMS`): <https://github.com/styisme/VoicevoxAndroid/releases>
- **HiWear** (faster in mainland China, limited server capacity): <https://bbs.hiwear.net/resources/3506>

Both serve the same signed package; version numbers can lag a day or two behind each other, and the in-app updater
checks both and takes the higher one.

## One thing that must be said

The **code** is MIT, but the bundled **VOICEVOX voices, VOICEVOX CORE and the Open JTalk dictionary** each carry their
own terms. Before publishing audio or video, read [Credits](Credits-en) — a wrong credit string is worse than none.
Chinese character names in the UI are community translations (following Moegirlpedia article names); they are display
names only and do not change any character's terms or credit requirements.
