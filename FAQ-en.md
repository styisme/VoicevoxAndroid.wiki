# FAQ

## No sound at all

In order:

1. Is the phone on **silent**? Voice is media volume — check media volume, not ringtone.
2. Is the status line "Ready"? "Loading engine" means it isn't up yet.
3. Did a "Load failed" dialog appear? That's the engine refusing (usually GPU). Go to Settings → **use CPU** and
   try again — this is the single most common cause.
4. Are you on the right voicebank? A voicebank whose model isn't installed is listed but silent — check
   [Voicebanks](Voicebanks-en).
5. Still nothing: Settings → Share diagnostics and open an issue.

## Singing is silent

- Is the top "Singer" empty / "no singing voicebank"? The official APK bundles `s0.vvm`, so this means a
trimmed build, or the first-launch unpacking was killed — restart and let it finish.
- "This model can't parse a score" means the singing teacher isn't a `sing`-type style (the bundled
  波音リツ / normal, 6000); `frame_decode` styles are singers only.
- Do the notes have lyrics? A blank lyric isn't sung.
- Is some track **soloed** while you're editing another? Solo mutes everything else.
- Is the track muted, or "Gain" pushed to a very negative dB?

## Export produces a 0-byte file

Almost always the destination. Pick "Download" or a folder you own; check free space. If the path is fine, look at
Settings → diagnostics for the actual error.

## Can it sing in Chinese?

Not directly. The engine sings **kana**; kanji must be converted to kana by you, and Chinese syllables need to be
written as the nearest kana. Some people do this by converting pinyin to kana readings; results vary. Singing in
Chinese really needs a Chinese-capable singing model, which VOICEVOX doesn't provide — this app can't fix that.

## Can it read Chinese aloud?

Talking is the same engine, so Japanese kana/kanji only. A Chinese paragraph will be read with Japanese readings —
usually nonsense, though "kanji-only sentences" sometimes come out oddly readable. For Chinese TTS, use a Chinese
engine.

## Why only kana as lyrics?

Because that's what the engine takes: it wants a syllable to sing (a mora), not a word. That's an engine limit,
not a UI shortcut.

## A long song swallows the app or restarts

Big songs used to exhaust memory. Since 0.27.0 export renders in 512-frame windows with bounded memory, so this
should be gone. If it still happens, note the length and open an issue.

## Importing a `.vvproj` says `audioItems is missing`

That file is a **singing** project (VOICEVOX editor's song projects have no `talk`), or it's a broken export. Since
0.29.0 the app detects this: on the sing screen it imports directly; on the talk screen it offers to take you to
the sing screen. Upgrading solves it.

## "Signature mismatch" / can't install over the old one

APKs must come from the same signer. Every official build is `CN=styisme`. If you're upgrading from a build
someone else compiled, uninstall first — that wipes drafts and voicebanks, so export projects first.

## Drafts overwritten

There's one draft per screen (talk / sing). Opening another project replaces it. Keep important work as
`.vvmproj`.

## Where do I report problems?

[Issues](https://github.com/styisme/VoicevoxAndroid/issues) — with the version, Android version, phone model, and
**the diagnostics text** (a screenshot of the screen usually doesn't help).
