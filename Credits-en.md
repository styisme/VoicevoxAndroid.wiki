# Licences and credits

## The short version

**The code is MIT. The voices are not.**

- This repo's own Kotlin code: MIT, see `LICENSE`.
- VOICEVOX Core, the voicebank models, the Open JTalk dictionary: VOICEVOX Project's terms, generally
  non-commercial, with a mandatory credit line.
- ONNX Runtime: MIT (Microsoft).
- The MP3 encoder (LAME 3.98.4 pure-Java port): LGPL-2.1, source in the repo.

## What to write when you publish

VOICEVOX asks for the character and the engine:

```
VOICEVOX:ずんだもん
```

Multiple characters: join with `/` (`VOICEVOX:ずんだもん/春日部つむぎ`). If the author published their own credit
format, follow it — check the "利用規約" of that character's voicebank.

## Four easy mistakes

1. **No credit**: technically a licence violation, and it gets reported.
2. **Wrong character name**: audio made with ずんだもん credited to 四国めたん is worse than no credit — check
   which voicebank was used.
3. **Commercial use without checking**: most VOICEVOX models forbid or restrict it (some are OK with a separate
   licence). Check before shipping a paid product.
4. **Using the character art**: the model's licence doesn't include the character illustration. Use VOICEVOX's
   official character art under its own terms, or none.

## Third-party components

| Component | Licence |
|---|---|
| VOICEVOX Core | LGPL-3.0 + its own model terms |
| ONNX Runtime (Android) | MIT |
| Open JTalk dictionary | Modified BSD |
| jump3r (pure-Java port) | LGPL-2.1 |
| LAME (Eclipse port) | LGPL-2.1 |

Full texts live in the repo's `licenses/` directory and in the app's "Licences" screen.

## Thanks

To VOICEVOX Project and the many voicebank authors, to the OpenUtau and UTAU world for the formats and the
`＋` hold convention, and to the people who reported bugs and sent logs.
