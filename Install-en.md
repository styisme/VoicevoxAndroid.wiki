# Install and first launch

## 1. Which package

Each release ships two APKs; pick by CPU architecture:

| File | Who it is for | Size (0.46.0) |
|---|---|---|
| `VoicevoxAndroid-<version>-arm64-v8a-release.apk` | **Nearly every phone** (recent Snapdragon / Dimensity / Kirin) | 226.7 MB |
| `VoicevoxAndroid-<version>-x86_64-release.apk` | Android emulators (x86_64 images), some Chromebooks | 227.3 MB |

If unsure, take `arm64-v8a`. A wrong pick cannot hurt the phone: the app fails to find its native libraries and says so,
and you just install the other package over it.

The release also carries `SHA256SUMS-<version>.txt`:

```bash
sha256sum -c SHA256SUMS-0.46.0.txt
# Windows PowerShell:
Get-FileHash .\VoicevoxAndroid-0.46.0-arm64-v8a-release.apk -Algorithm SHA256
```

## 2. Installing

1. Tap the APK and allow "install from unknown sources" for your file manager or browser.
2. If an older version is installed, **install straight over it**: the signature is unchanged, so drafts, projects and
   downloaded voicebanks survive.
3. Right after an upgrade you may see "restored from autosave" — that is your draft coming back, not an error.

> Why not a store: the app ships VOICEVOX models, 220+ MB, which neither review nor app-bundle splitting handles well.

## 3. What happens on the first launch

1. **Unpacking resources**: models and the dictionary are extracted into the private directory, with a percentage on
   screen. On a mid-range phone the first run takes 20–60 s; it never repeats.
2. **Loading the engine** (`Loading engine…`): ONNX Runtime and VOICEVOX Core start, a few seconds.
3. **Ready**: the status line reads `Ready — N characters / M styles`.

If it stops at `Initialization failed`, read the log at the bottom of the page and check [FAQ](FAQ-en).

## 4. First-run setup: nine pages

The first launch (with no configuration to inherit) walks nine pages. The order is fixed and survives being killed.

| # | Page | What you do here |
|---|---|---|
| 1 | Welcome | Reads what this is. Top-right switches UI language (system / 简体中文 / 日本語 / English) |
| 2 | Terms & licences | **You must scroll to the bottom** before "Agree and continue" lights up; declining exits |
| 3 | Move settings from an old phone | Import from a file or the clipboard. **A successful import jumps to page 9**, skipping everything |
| 4 | Theme and colour | System / light / dark, plus the dynamic-colour switch |
| 5 | Two default voicebanks | One for talking, a different one for singing; they are independent |
| 6 | System speech | Voicebank plus syllable length / pause between sentences / pitch strength, with "Preview one sentence"; the page also shows the engine status |
| 7 | Acceleration, reading, updates | CPU/GPU synthesis, Chinese reading (ZH→JA), daily update check |
| 8 | Walk through it now? | "Show me now" jumps into the talk screen and runs the on-screen tour, then comes back here |
| 9 | All set | Three "where to find it later" notes; "Enter the app" lands on the home screen |

Rules people misread:

- **The terms page does not judge by percentage**, only by "scrolled to the end". Terms length follows the system font
  size, and a percentage would unlock early on small screens.
- **Page 3 imports only, never exports**: this is the "restore on a new phone" moment, and exporting before you have
  chosen anything is pointless. Export still lives in Settings with all four buttons.
- **Switching language rebuilds the UI**, but the page index plus an intent extra keep you on the same page.
- **Existing users are not bothered**: an upgraded phone already has configuration, so the nine pages only appear on a
  genuinely fresh install.
- To run it again: "Re-run first-run setup" at the bottom of Settings. Voicebanks, appearance and projects are untouched.

## 5. Making it the system TTS engine

The app registers a TTS engine named `VOICEVOX Mobile`. To let other apps (readers, navigation, chat) use it:

1. Settings → "System speech" → "Open system speech settings";
2. In the system's text-to-speech screen pick `VOICEVOX Mobile`;
3. Huawei EMUI / HarmonyOS probes with `CHECK_TTS_DATA` before accepting an engine — this app answers it, so the choice
   no longer reverts by itself.

Afterwards the status line should say the engine is ready. For silence, see the TTS section of [FAQ](FAQ-en).

## 6. More voicebanks

Only some ship in the APK; see [Voicebanks](Voicebanks-en) for the three routes (on-demand download, GitHub install,
local `.vvm`). The singing model `s0.vvm` (~125 MB) **is bundled**, so singing works out of the box.

## 7. Verifying the install

Fastest: type `こんにちは、テストです` in the talk screen and send it; audio means success.
Singing: Sing screen → menu "Load sample" → "Sing"; a melody means the singing model, piano roll and renderer all work.
Chinese: type `今天天气很好`, then enable "Chinese tones (experimental)" in Settings and listen again — see
[Chinese reading](Chinese-en).

## 8. Storage and uninstalling

| Item | Approximate size |
|---|---|
| The APK | 226.7 MB |
| Private directory after unpacking | ~230 MB |
| Each extra voicebank | 20–80 MB |
| Synthesis cache | grows with use, clearable in Settings |

Uninstalling removes the private voicebanks and drafts. **Project files live where you saved them (SAF)** and survive —
export `.vvmproj` / `.vvproj` for anything you want to keep.
