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

## 3. Three ways to add voices (the third one actually works since 0.31.0)

### A. Manage voicebanks → Download

Lists installable voicebanks with size and checksum. Downloads show progress and **resume**; the checksum is
verified before installing. No restart needed: the list updates, and the model is hot-loaded on first use.

### B. Manage voicebanks → "Install from GitHub…"

Reads the official VOICEVOX voicebank repository and lists what you don't have yet. Handy for grabbing a whole
set. It also works with a local `.vvm` you got from somewhere else.

### C. Manage voicebanks → "Import voicebank…" (0.31.0)

Your own model, or one somebody sent you, now has a proper route: tap **"Import voicebank…"** in the
top-right → pick the file in the system picker → it is copied into `filesDir/voicevox/models/` →
validated → hot-loaded, **no restart**. The new characters appear immediately in the talk screen, the sing
screen and the system TTS voice list.

**The other way: tap the `.vvm` in a file manager** → "open with" → VOICEVOX Mobile. It lands on the
voicebank screen and starts importing. Still one launcher icon, and the project entries are unaffected.

These cases are refused, each with its own message:

| Situation | Result |
|---|---|
| Name collides with a bundled pack (`0.vvm` / `s0.vvm`) | Refused — overwriting it would clash with the loaded model id |
| A file with that name already exists | Refused — rename it, or delete the old one first |
| The same voicebank imported again under a new name | Caught by model id: "already loaded" |
| Not a `.vvm` at all (zip / image / text) | Fails the CORE parse before it lands; the copy is deleted |
| Built for a different CORE version (not 0.17) | Same — "not a usable voicebank" |

**Replacing a character's model**: CORE can load models but cannot unload one. Delete the old entry under
"My voicebanks", restart, then import the new one.

> A `.vvm` is a model file the engine executes. Only install models from the official release or authors
> you trust — a bad one will not steal data, but it can crash the app.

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
