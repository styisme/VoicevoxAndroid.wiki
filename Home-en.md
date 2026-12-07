# VOICEVOX Mobile — User Guide

[![version](https://img.shields.io/badge/version-0.29.0-green.svg)](https://github.com/styisme/VoicevoxAndroid/releases)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/styisme/VoicevoxAndroid/blob/main/LICENSE)

**VOICEVOX's offline speech synthesis, running on Android**: talking (card-based reading), singing (a piano roll
in the spirit of OpenUtau), and a system TTS engine other apps can call. Everything runs on the device — no
network, no text leaves the phone.

🌐 [中文](Home) · **English** · [日本語](Home-ja)

---

## Three minutes to first sound

1. **Install the APK** from [Releases](https://github.com/styisme/VoicevoxAndroid/releases) — take the
   `arm64-v8a` one for almost every phone. You'll need to allow installing from unknown sources.
   Details: [Install](Install-en).
2. **Wait for the first launch** to unpack models and dictionaries (seconds to a minute, with a progress
   percentage).
3. **Say something**: open the talk screen, type, press send. No sound? See [FAQ](FAQ-en).

Want to sing? [Singing](Sing-en) → "Load demo" → "Sing". Then draw your own notes with
the [piano roll](Piano-Roll-en).

---

## What it actually does

| Capability | What it is | Where |
|---|---|---|
| **Talking** | Text is split into sentence cards, each synthesised and replayable on its own | Talk screen |
| **Singing** | Draw notes on a piano roll with kana lyrics; multi-track plus audio tracks; hold notes, vibrato, volume, pitch tuning | Sing screen |
| **Import other projects** | `.ustx` / `.ust` / `.vvproj` (both talk and song) / our own `.vvmproj` | "Open file…" menu |
| **Open from a file manager** | Tap the file → "open with" → this app; it picks the right screen | System file manager |
| **Import your own voicebank** | "Import voicebank…" and pick a `.vvm`, or tap one in a file manager; it is live without a restart | Manage voicebanks |
| **Export** | Talk: one WAV per sentence or all as a zip; Sing: WAV or MP3 | Menus |
| **Act as system TTS** | Other apps calling `TextToSpeech.speak()` use these voices | Settings → System speech |
| **Offline** | Engine, voicebanks, dictionary all local | — |

---

## Contents

| Page | What's inside |
|---|---|
| [Install](Install-en) | Which APK, what the first launch does, how to confirm it works |
| [Talk](Talk-en) | Sentence splitting, cards, replay, auto-follow, single-sentence synth, export |
| [Singing](Sing-en) | From an empty roll to a sung take; importing UST/USTX/VVPROJ |
| [Piano roll](Piano-Roll-en) | Tools, gestures, multi-select, copy/paste/transpose, snap, undo, loop |
| [Expression](Expression-en) | Pitch pencil, dynamics curve, the three vibrato knobs, `＋` hold notes |
| [Export](Export-en) | WAV/MP3 parameters, windowed rendering, cancelling, troubleshooting |
| [Projects & formats](Projects-en) | What each format can store, auto-detect, bindings and "Sync to" |
| [Voicebanks](Voicebanks-en) | Bundled / on-demand / from GitHub / local |
| [Guide (in the app)](Guide-en) | Six stops in one route (chat to settings), dimming the screen and walking you through the real controls |
| [Settings](Settings-en) | Language, GPU, cache, system speech parameters, diagnostics |
| [Local API](Local-API-en) | Lend the voicebank to other apps: ENGINE API and UtauTTS protocol |
| [FAQ](FAQ-en) | No sound, crashes, interrupted exports, singing in Chinese… |
| [Build](Build-en) | JDK 17 + SDK 34, command line and CI |
| [Credits](Credits-en) | Code is MIT, voices are not; what to write when publishing |

---

## Version and requirements

- Current version **0.29.0** (`versionCode 37`)
- **Android 8.0 (API 26)+**, arm64 device
- APK about 216 MB (57 MB talking + 125 MB singing model, both inside); the first launch unpacks about 184 MB more
- Signature is always `CN=styisme`, so upgrades install **over the top** and keep drafts and projects

## Downloads

- **GitHub Releases** (with SHA256): <https://github.com/styisme/VoicevoxAndroid/releases>
- **HiWear**: <https://bbs.hiwear.net/resources/3506>

## One thing worth saying up front

The **code** is MIT, but the **VOICEVOX voices, VOICEVOX Core and Open JTalk dictionary** shipped alongside it have
their own terms. Before publishing audio, read [Credits](Credits-en) — a wrong credit line is worse than none.
