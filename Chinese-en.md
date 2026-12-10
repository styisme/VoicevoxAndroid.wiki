# Chinese reading (ZH→JA)

The app only has Japanese voicebanks, so "reading Chinese aloud" is two things stacked:

1. **Segments**: hanzi are mapped to katakana that approximate Mandarin pronunciation (since 0.36.0, on by default).
2. **Pitch**: the four tones are written into each syllable's pitch targets (since 0.42.0, experimental, off by default).

Both are **approximations**, not a Mandarin synthesizer. Here is exactly how far they go.

## 1. Layer one: hanzi to kana

- The bundled table comes from pypinyin: **26,704** single characters and **3,365** multi-reading words (`银行 yin hang`,
  `重庆 chong qing`).
- Matching goes **longest four-character word → three → two → single character**, so `银行` is not read as `yin xing`.
- Syllables become katakana through a 418-syllable table (a port of cn2kana): `ma`→`マ`, `hao`→`ハオ`, `tian`→`ティェン`.
- The approximation is deliberate and blunt: short vowels only; `-n` and `-ng` both end in `ン`; `e` joins the `オ` column;
  no erhua, no neutral-tone reduction.
- Chinese punctuation becomes Japanese punctuation (`。` `，` `？`).
- Latin letters, digits and emoji pass through untouched.

**Language is detected from the text**: any kana at all means "Japanese, do not convert". Japanese text and lyrics with
kana are therefore never disturbed. Only text that is purely hanzi (plus Chinese punctuation) is converted.

## 2. Three places use it

| Place | Behaviour |
|---|---|
| Talk screen / single sentence | Each sentence is converted before synthesis; the card keeps your original text |
| System TTS (other apps) | Converted inside `onSynthesizeText` too; long text is chunked at 60 characters |
| Singing | Lyrics are converted in `SongScore.toEngineScore()`; the lyric editor accepts hanzi alone and converts on save |

Turning off "Read Chinese as approximate Mandarin" restores the old path: Chinese is read with Japanese on-yomi, which
sounds like Chinese spoken by a Japanese voice.

## 3. Layer two: the four tones as pitch (experimental)

Settings → "Chinese reading (ZH→JA)" → **Chinese tones (experimental)**, off by default, with a 0–2 strength slider at 1.0.

### Why every syllable becomes its own phrase

Measured on the desktop (Linux core 0.17.1 + `0.vvm`), median F0 of 「妈麻马骂」 relative to the first syllable:

| Approach | Relative pitch of the four syllables (semitones) | Result |
|---|---|---|
| No tones (automatic prosody) | 0 / +4.1 / +5.5 / +5.3 | Japanese-style overall rise, tones indistinguishable |
| Tones written, one phrase for the whole sentence | 0 / −5.3 / −8.1 / −2.4 | In-phrase interpolation flattens all four into one slope |
| Tones written, **each syllable its own phrase** | 0 / −3.5 / −5.9 / +4.3 | All four land where they should |

The conclusion is hard: **phrases must break between syllables**, otherwise neighbouring syllables interpolate over the
values you wrote. So the plan inserts a `、` between syllables and sets each phrase's `accent` to its syllable count, so
the engine does not add its own Japanese accent.

The price is a choppier rhythm — which is why this is off by default and labelled experimental.

### Tone templates (semitones)

| Tone | Start | End | Shape |
|---|---|---|---|
| 1 (level) | +2.5 | +2.5 | high and flat |
| 2 (rising) | −1.6 | +2.0 | low, then up |
| 3 (dipping) | −2.6 | +0.6 | low first, then lifts (not the full low-flat-then-rise) |
| 4 (falling) | +2.6 | −2.2 | high, then falls |
| neutral | −1.2 | −1.2 | slightly low, flat |

Three global rules on top:

- **Declination**: each following syllable sits 0.35 semitones lower, capped at 3 semitones — real sentences drift downwards.
- **Sentence end**: statements fall 1.4; questions (`？`) rise 3.4.
- **Clamping**: final pitch stays between `base − 0.69` and `base + 0.55`, so the engine is never pushed out of range.

One syllable may become several morae inside the engine (`ティェン` splits into `ティ / エ / ン`). The start value goes to
the first mora and the rest spread along the start→end line; a single-mora syllable takes the start value only, because
the midpoint would make tone 2 and tone 4 identical.

### Pauses and caching

- The `、` we insert is squeezed to a **60 ms** pause; punctuation pauses keep the engine's own value. Without this every
  character drags and it sounds like a telegraph.
- Both switches take part in the cache key, so changing strength re-synthesizes rather than replaying old audio.
- Both travel with "Import / export settings", so a new phone does not need re-tuning.

## 4. How to try it

1. Type 「妈麻马骂」 in the talk screen and listen (tones off by default: a flat, Japanese-ish line).
2. Settings → Chinese reading → enable "Chinese tones (experimental)", leave strength at 1.0, re-send the same line.
   You should now hear high-flat / rising / low-then-lift / falling.
3. Push strength to 2.0 and listen again: obviously exaggerated, useful only to confirm it is moving.
4. For daily use 1.0–1.25 is reasonable; if the rhythm feels too chopped, drop to 0.75 or turn it off.

## 5. Limits, stated plainly

- **Reading only**. Singing still uses plain kana conversion: lyrics are not split and carry no tones — pitch comes from
  the notes you draw.
- Constrained by the Japanese kana inventory and mora granularity: `zh / ch / sh` can only approximate to `ジ / チ / シ`,
  `r` to the `ラ` row, and the tones are pitch changes on the same vowels. This **improves distinguishability and
  intelligibility**; it is not standard Mandarin.
- When the syllable count and the engine's phrase count disagree, the phrase is **skipped rather than forced** (changing
  one sentence less beats misaligning a whole sentence), so a few sentences may have some characters without tones.
- Digits and Latin words are not read with Chinese pronunciation; they go to the engine as-is.
