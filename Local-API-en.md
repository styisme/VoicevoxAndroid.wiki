# Local API: lend the voicebank to other apps

Besides the UI, the app runs an HTTP server (`LocalApiServer`) bound to **`127.0.0.1` only**, default port
`8765`. That lets other software on the same phone speak and sing with these voices — browser extensions,
subtitle tools, screen readers, UtauTTS.

> Loopback only: nobody on the LAN can reach it, and doesn't need to. For desktop use, see "From a computer".

## 1. Turning it on

Settings → "Local API → provide the voicebank to other apps":

| Item | Meaning |
|---|---|
| Switch | On starts it, off releases the port |
| Port | `8765` by default; change it if taken (the client must match) |
| Token | Applies to `/v1/*` only; official endpoints don't check it (official clients don't know the header) |
| Copy address | Gives you `http://127.0.0.1:8765` |
| Self-test | Internally requests `/version` and `/speakers`; green means it works |
| Status line | `port · voicebanks · requests`, refreshed continuously |
| Open UtauTTS | Jumps to UtauTTS to register this as an external voicebank engine |

## 2. One port, two protocols

| Protocol | Prefix | Who uses it |
|---|---|---|
| Official VOICEVOX ENGINE API | `/` (e.g. `/audio_query`) | VOICEVOX clients, reading/subtitle plugins |
| UtauTTS external voicebank protocol | `/v1/` | UtauTTS-Android → Settings → External voicebank engines |

They don't collide: official endpoints sit at the root with no `/v1` prefix.

## 3. Official endpoints

Metadata:

| Method | Path | Returns |
|---|---|---|
| GET | `/version` | core version, e.g. `0.17.1` |
| GET | `/supported_devices` | `{"cpu":true,"cuda":false,"dml":false}` |
| GET | `/engine_manifest` | for client compatibility checks, `manifest_version: 2.0` |
| GET | `/speakers` | characters and styles with `styleId` and `type` |
| GET | `/speaker_info?speaker_uuid=` | character detail (icons/previews blank) |
| GET | `/setting` | `{"use_gpu":false}` |

Synthesis:

| Method | Path | Notes |
|---|---|---|
| POST | `/audio_query` | `text`, `speaker`, optional `is_kana=true` → AudioQuery JSON |
| POST | `/accent_phrases` | same input, accent phrase structure |
| POST | `/validate_kana` | `true` if valid, 422 otherwise |
| POST | `/synthesis` | `speaker` + AudioQuery → `audio/wav` |
| POST | `/multi_synthesis` | AudioQuery array → zip (`000.wav`, `001.wav`, …) |
| POST | `/cancellable_synthesis` | same as `/synthesis` (local inference is instant; no mid-way cancel) |
| POST | `/connect_waves` | base64 WAV array → concatenated |

A full round trip:

```bash
curl -s "http://127.0.0.1:8765/audio_query?text=こんにちは&speaker=2" -X POST > query.json
jq '.speedScale = 1.2 | .pitchScale = 0.03' query.json > query2.json
curl -s "http://127.0.0.1:8765/synthesis?speaker=2" \
     -X POST -H 'Content-Type: application/json' --data-binary @query2.json -o hello.wav
```

AudioQuery fields match the official spec: `accent_phrases[]` (`moras[]`, `accent`, `pause_mora`,
`is_interrogative`), `speedScale`, `pitchScale`, `intonationScale`, `volumeScale`, `prePhonemeLength`,
`postPhonemeLength`, `outputSamplingRate` (fixed 24000), `outputStereo` (fixed false), `kana`.

With `is_kana=true` the text is parsed AquesTalk-style and **must carry the accent mark**: `コン'ニチワ` works,
`コンニチワ` returns 422 `accent not found in accent phrase`.

## 4. Singing endpoints

| Method | Path | Body |
|---|---|---|
| POST | `/sing_frame_audio_query?speaker=` | `Score` → `FrameAudioQuery` |
| POST | `/frame_synthesis?speaker=` | `FrameAudioQuery` → `audio/wav` |
| POST | `/sing_frame_f0?speaker=` | `{score, frame_audio_query}` → `[Hz…]` |
| POST | `/sing_frame_volume?speaker=` | same → `[0..1…]` |

`Score` requirements (`Score.validate()`): **a rest at both ends** (`key: null, lyric: ""`), notes contiguous,
`frame_length` in frames (1 frame = 256 samples = 1/93.75 s).

```json
{ "notes": [
  { "id": "pau", "key": null, "lyric": "", "frame_length": 47 },
  { "id": "n1",  "key": 60,  "lyric": "あ", "frame_length": 94 },
  { "id": "pau2","key": null, "lyric": "", "frame_length": 47 } ] }
```

The **teacher** (plans f0/volume) and the **singer** (`frame_synthesis` `speaker`) can be different styleIds:
in `s0.vvm` the teacher is 波音リツ (6000) and the singer is a `frame_decode` style. Passing a `frame_decode` id
as teacher returns 404 — that's core 0.17.1 behaviour, not a mapping bug.

## 5. UtauTTS `/v1`

| Method | Path | Notes |
|---|---|---|
| GET | `/v1/health` | `{"ok":true,...}` |
| GET | `/v1/info` | engine info |
| GET | `/v1/voicebanks` | voicebanks at style level |
| POST | `/v1/synthesize` | `{text, styleId, speed, pitch, intonation, volume}` → WAV |

With a token set, send `X-UtauTTS-Token: <token>` or `Authorization: Bearer <token>`.

## 6. From a computer

The server is loopback-bound, so:

1. Same hotspot isn't needed;
2. `adb reverse tcp:8765 tcp:8765` maps the phone's port onto the computer's loopback;
3. Check `/version` and `/speakers` first, then synthesise.

## 7. When it won't connect

| Symptom | Cause |
|---|---|
| Connection refused | API switch off, or port mismatch |
| `Cleartext HTTP traffic to 127.0.0.1 not permitted` | The **client's** network security config. Android 9+ blocks cleartext HTTP, loopback included; the client must allow `127.0.0.1` in `network_security_config.xml` |
| 503 engine not ready | No `.vvm` loaded yet — install a voicebank |
| 422 `accent not found` | `is_kana=true` without an accent mark |
| 404 style | Unknown `speaker` id — read `/speakers` first |

## 8. Limits

- 8 MB request body cap (`sing_frame_*` f0 arrays get long), 4 concurrent connections.
- `/import_user_dict` returns 501 (user dictionaries aren't supported).
- `/speaker_info` leaves icons and preview audio empty — this project ships no character art.
