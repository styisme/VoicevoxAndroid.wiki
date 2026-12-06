# Install and first launch

## 1. Which file

Two APKs per release, pick by CPU architecture:

| File | For |
|---|---|
| `VoicevoxAndroid-<version>-arm64-v8a-release.apk` | **Almost every phone** |
| `VoicevoxAndroid-<version>-x86_64-release.apk` | Android emulators (x86_64 images), some Chromebooks |

When in doubt take `arm64-v8a`. Installing the wrong one is harmless: it fails at startup with a missing
native library and you reinstall the other.

Releases also carry `SHA256SUMS-<version>.txt`:

```bash
sha256sum -c SHA256SUMS-0.29.0.txt
```

## 2. Install

1. Tap the APK, allow "install from unknown sources" for the file manager or browser.
2. Upgrading? Install **over the top**. The signature is unchanged, and drafts, projects and downloaded
   voicebanks survive.
3. After the first upgrade you may see "Restored from autosave" — that is the draft coming back, not an error.

> Why not a store: the app ships hundreds of megabytes of VOICEVOX models, which doesn't fit store review and
> split-delivery constraints. So: plain APK.

## 3. What the first launch does

1. **Unpack resources**: models and dictionary are extracted into app-private storage, with a percentage.
   On a mid-range phone 20–60 seconds; never again after that.
2. **Load the engine** (`Loading engine…`): ONNX Runtime + VOICEVOX Core init, a few seconds.
3. **Ready**: the status line reads `Ready — N characters / M styles`.

Stuck at `Initialisation failed`? Read the log at the bottom, then check [FAQ](FAQ-en).

## 4. Get more voices

See [Voicebanks](Voicebanks-en). Three routes:

- **Manage voicebanks → Download** (checksum + resume, hot-loaded)
- **Manage voicebanks → Install from GitHub…** (reads the official VOICEVOX voicebank repository)
- A local **`.vvm`** model file

Singing is covered too: **`s0.vvm`** (the singing model, ~125 MB, ~30 characters) ships inside the APK, so there's nothing
extra to download. (A trimmed build without `assets/models/s0.vvm` is the only case where the sing screen
says "no singing voicebank".)

## 5. Confirm it works

Fastest check: Talk screen → type `こんにちは、テストです` → send. Sound means success.

For singing: Sing screen → menu "Load demo" → "Sing". If you hear a melody, the singing model, piano roll and
renderer are all fine.

## 6. Space and uninstalling

| Item | Rough size |
|---|---|
| APK | 216 MB (talking `0.vvm` 57 MB + singing `s0.vvm` 125 MB + dictionary) |
| Unpacked private storage | comparable to the APK |
| Each extra voicebank | 20–80 MB |
| Synthesis cache | grows with use; clearable in settings |

Uninstalling removes voicebanks and drafts in private storage. **Project files live where you saved them
(SAF) and are untouched** — so export important work as `.vvmproj` into Documents or a cloud folder.
