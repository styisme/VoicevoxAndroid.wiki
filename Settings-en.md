# Settings

## 1. Language

**Interface language**: follows the system by default; Chinese / English / Japanese can be forced. Titles inside
the project data are never translated.

## 2. Synthesis acceleration: GPU / CPU

- **GPU**: ONNX Runtime's Android GPU path (OpenCL / NNAPI per device support). Much faster on long singing
  passages.
- **CPU**: always available, the fallback.
- **Not auto-detected.** Some drivers claim OpenCL and then fail; the app won't silently flip you to CPU. When
  "Use GPU" is on and the device can't, the synthesis error tells you to switch back — the first paragraph of
  [FAQ](FAQ-en) says the same.
- Switching rebuilds the engine (cache is kept, so no re-rendering).

## 3. Synthesis cache

Rendered sentences / sung windows are cached on disk. "Clear synthesis cache" in settings (and the sing screen
menu) wipes it. It's automatically trimmed when it grows.

## 4. System speech

Makes the app a system TTS engine:

| Option | Meaning |
|---|---|
| Enable system speech | On = other apps can call it |
| Voicebank | Default voice for system calls |
| Start / end padding | Silence around each call, milliseconds |

**To actually use it**, set VOICEVOX as the default TTS engine in *system settings → Language & input → Text-to-speech*.
Otherwise other apps keep using the system voice.

## 5. Diagnostics

"Share diagnostic log" / "Copy diagnostic log": recent actions, engine state, export trace. Both are plain text —
send this (not a screenshot) when reporting an issue.

There is also "Report an issue" (opens GitHub Issues) and the crash file in the app's `crash/` directory, kept
across restarts so the next launch can show "last crash".

## 6. Version and updates

At the bottom: version, engine version, voicebank count. The app doesn't auto-update — check Releases or HiWear
from time to time.
