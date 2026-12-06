# Exporting audio

## 1. Talk screen

| Route | Output |
|---|---|
| Single sentence → "Export WAV" | One WAV (24 kHz / 16-bit / stereo) |
| Menu "Export all audio" | One WAV per sentence, packed in a zip (names from the sentence, illegal characters replaced) |

Both use SAF: the app writes only where you point, with no storage permission.

## 2. Sing screen

| Menu | Output | Parameters |
|---|---|---|
| Export WAV | Lossless WAV | 24 kHz / 16 bit / stereo |
| Export MP3 | Lossy MP3 | 24 kHz / stereo / 128 kbps CBR (LAME 3.98.4, pure Java port) |
| Export project (.vvmproj) | Project file | No audio payload, metadata only |

Why 24 kHz: the VOICEVOX singing model outputs at 24 kHz; upsampling only makes the file bigger.

## 3. Why rendering is windowed

Feeding a whole song to the engine hits the O(n²) attention in `frameSynthesis`: a section with few notes but
several minutes of score (long intro, interlude) becomes tens of thousands of frames once rests are filled in,
and the native layer aborts — an abort Java can't catch and no crash log records.

So export now renders in **512-frame (~5.5 s) windows**, writing each as it finishes:

- constant memory;
- pure-rest windows (long silence) are written as 16-bit silence, never entering the engine;
- silence lengths are aligned to absolute time, so rounding per window can't shorten the song (it used to lose
  13 frames ≈ 0.14 s over 11 chunks);
- one failing window doesn't ruin the take: it's logged, silenced, and reported as "N windows failed".

The UI shows "Rendering window i/N…", and "Cancel export" stops after the current window, keeping what's written.

## 4. When something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Export stalls | Engine chewing a very long section | Already windowed; if it persists, read the diagnostic log |
| 0-byte file | No write permission at the target / disk full | Save into "Download", free some space |
| "N windows failed" | A note with absurd pitch/volume after clamping still failing | Check `diag/export.log` |
| Audio shorter than expected | Pre-0.27.0 rounding loss | Upgrade |
| Plays fine, export crashes | Pre-0.27.0 bug | Upgrade |

Logs: Settings → "Share diagnostic log" / "Copy diagnostic log"; they include recent actions and the export trace.

## 5. Before publishing

A successful export doesn't mean you may publish freely — the voices have their own terms and a fixed credit
format. See [Credits](Credits-en).
