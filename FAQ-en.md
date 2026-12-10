# FAQ

## No sound after installing / stuck on "synthesizing"

1. Does the status line read `Ready — N characters / M styles`? If it stopped at `Initialization failed`, check the log.
2. Is the media volume at zero? This app uses the media stream, not the ringtone stream.
3. Try a short line (`こんにちは`). Long text is split into sentences first, and the first one takes a few hundred
   milliseconds to two seconds.
4. Still silent: Settings → "Share diagnostics" and look for engine errors.

## System TTS: I selected the app but other apps stay silent
- If the system page still says "Default language status: Chinese (China) not supported" with the sample greyed out,
  that is the second handshake fixed in 0.42.1: the framework passes `zho-CHN` and requires `loadVoice` to succeed,
  while the old build could not resolve a placeholder voice before the engine had warmed up. After upgrading to
  0.42.1, switch the preferred engine away and back once so the system re-enumerates voices.

- Check the status line in Settings → "System speech" — it reports the system's current preferred engine.
- Huawei EMUI / HarmonyOS probes with `CHECK_TTS_DATA` before accepting an engine. Since 0.41.1 this app answers
  `CHECK_VOICE_DATA_PASS`, so "select it, leave, and it reverts" is fixed; upgrade if you are on an older build.
- "Language not supported (Chinese, China)" in the system screen was also an old bug: the old code returned
  `LANG_COUNTRY_AVAILABLE(2)`, which AOSP's `getDefaultVoiceNameFor()` rejects, leaving the default voice null. Since
  0.41.1 an exact language+country match returns 3, language-only or mismatched country returns 1.
- Each character now exposes `-ja`, `-zh` and `-en` voices (old `voicevox-<id>` names still work). For Chinese text pick
  the `-zh` one.

## Chinese still sounds like Japanese

That is the default: **"Chinese tones (experimental)" is off**, so only layer one (hanzi → katakana) is active. The tones
do not touch pitch and the sentence follows the engine's automatic prosody — a Japanese-style overall rise.

Enable Settings → "Chinese reading (ZH→JA)" → "Chinese tones (experimental)", keep strength at 1.0, and read the same
sentence again. See [Chinese reading](Chinese-en).

## With tones on, some characters lose their tone / the rhythm sounds like a telegraph

- **When syllable count and phrase count disagree, the phrase is skipped** (changing fewer sentences beats misaligning),
  so a few sentences end up with some characters toned and others not.
- The method requires one phrase per syllable, so the rhythm is inevitably choppier than automatic prosody. Lower the
  strength to 0.75 or turn it off.
- Strength 2.0 is deliberately exaggerated, for confirming that it moves — not for daily listening.

## I changed the tone strength and hear no difference

First check that "Read Chinese as approximate Mandarin" is on — the whole group is greyed out when it is off. Then check
that the sentence is **pure hanzi**: text containing kana is treated as Japanese and never converted or toned. Finally,
both switches are in the cache key so it should re-synthesize; if in doubt, clear the synthesis cache in Settings.

## Can Chinese be sung?

- **Read**: yes, as above.
- **Sing**: lyrics must end up as kana, but the lyric editor accepts hanzi alone and converts on save (`ZhJa.convert`).
  Pitch comes entirely from your notes; **the four tones do not participate in singing**.
- For exact control, write kana directly in the lyric box (`ま` `ま` `ま` `ま`).

## "No singing voicebank (s0.vvm missing)"

The official package bundles `s0.vvm`; a normal install never shows this. Two cases: someone's trimmed build with the model
removed, or resource unpacking was killed halfway — restart and let the progress finish.

The related "this model cannot parse a score" means the singing style must be of type `sing` (bundled: 波音リツ /
ノーマル); `frame_decode` styles produce that message.

## Notes on the sing screen but silence

- Every singing track needs a **singer**; importing `.ustx` fills a default, but if you cleared it manually the track is silent.
- Is another track soloed? One solo mutes the rest.
- Check the track's volume (dB).

## Export is 0 bytes / fails halfway

- Pick another save location ("Download" is safest) and check free space.
- The pre-0.27.0 "export crashes midway" bug is fixed; upgrade.
- "N windows failed to synthesize" means those segments are silent; the reason is in `export.log` inside the diagnostics.

## A very long note crashes or stalls the export

Long notes explode the engine's frame count. Since 0.27.0 a merged sustain is capped at 30 seconds and export renders in
512-frame windows, so the whole song is never aborted. If it still happens, split that note in two and join with `＋`.

## Opening a `.vvproj` says "audioItems is missing"

You opened a **singing** project. Since 0.29.0 the app detects this and forwards you to the sing screen; older builds
need "Import .vvproj" on the sing screen.

## The first-run setup keeps appearing / I want to see it again

- It only appears on a fresh install or when configuration is wiped; upgraded phones already have configuration and are
  not intercepted.
- To re-run it deliberately: "Re-run first-run setup" at the bottom of Settings. Language, acceleration, API port,
  voicebanks and projects are untouched.
- If it was killed, the next launch resumes on the same page, not back at the welcome page.

## Where is the guide?

One place only: the "Guide" card in Settings. The toolbar icon in the talk screen, the first-launch prompt and the text
index were all removed in 0.41.0. Page 8 of the first-run setup can also start it.

## Update check fails / two download sources

- It queries GitHub (`releases.atom`, avoiding the REST IP limit) and HiWear, and takes the higher version; the two can drift.
- Failures are usually network. Try "Check now" later; the launch check is silent and never interrupts.
- Both sources serve the same signed package. GitHub is the release source and recommended; HiWear is faster in mainland
  China but has limited capacity.

## Install-over fails / signature mismatch

Only install packages from this repository's Releases (signature `CN=styisme`). A package re-signed elsewhere must be
uninstalled first — which deletes the private voicebanks and drafts, so export important projects beforehand.

## Where did my draft go?

There is exactly one draft, in the private directory, and a new conversation overwrites it. For anything lasting, export
`.vvmproj` (singing) or `.vvproj` (talking).

## Reporting a problem

Open an issue at <https://github.com/styisme/VoicevoxAndroid/issues> with phone model, Android version, app version,
reproduction steps and the diagnostics log. A `.vvmproj` or sample project helps (redact what you must).
