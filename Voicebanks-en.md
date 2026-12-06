# Voicebanks

## 1. Characters and styles

Every voice is a **style** of a **character**: same character, different reading (normal / happy / whisper / …).
Each style is one `styleId` (`0` = ずんだもん / normal, `1` = ずんだもん / あまあま, …), and that number is what a
`.vvproj` / `.ustx` stores, what the talk screen's dropdown picks, what the sing screen's "Singer" names.

Bundled with the APK: the talking model `0.vvm` (~57 MB) **and** the singing model `s0.vvm` (~125 MB), so both
modes work right after installing. Additional characters are what the three routes below are for.

## 2. The singing model `s0.vvm`

Singing uses a model of its own (`s0.vvm`), also bundled: about 30 characters and 82 singing styles (only 波音リツ is `sing`, the rest are `frame_decode`),
plus the teacher 波音リツ (6000). No separate download.

## 3. Three ways to add voices

### A. Manage voicebanks → Download

Lists installable voicebanks with size and checksum. Downloads show progress and **resume**; the checksum is
verified before installing. No restart needed: the list updates, and the model is hot-loaded on first use.

### B. Manage voicebanks → "Install from GitHub…"

Reads the official VOICEVOX voicebank repository and lists what you don't have yet. Handy for grabbing a whole
set. It also works with a local `.vvm` you got from somewhere else.

### C. A local `.vvm` file

`.vvm` is just a zip (ONNX model + metadata). Pick one, confirm, and it's installed.

> Be careful which `.vvm`s you install: a malicious one can crash the app. Only take them from the official
> VOICEVOX source or people you trust.

## 4. Where they live, how much they cost

| Item | Rough size |
|---|---|
| Bundled model | included in the 216 MB APK |
| Each extra talking model | 20–80 MB |
| Singing model `s0.vvm` (bundled) | ~125 MB |

All in app-private storage, so uninstalling wipes them (re-download afterwards). Downloaded models can be cleared
in Voicebanks.

## 5. Why the name looks half-translated

Names are localised on the app side: Chinese UI shows the Chinese name plus the original, English/Japanese show
the original or romanised. It's always the same character — don't think a new voice appeared.

## 6. Voices in the system speech box

Once "System speech" is on in settings, other apps' TTS sees the same set. If a third-party app shows only one
voice, it fell back to the system engine — check the TTS engine in the system settings (see
[Settings](Settings-en)).
