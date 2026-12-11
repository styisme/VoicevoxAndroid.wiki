# 本地 API：把聲庫借給別的軟體

App 裡除了介面，還執行著一個**只監聽 `127.0.0.1`** 的 HTTP 服務（`LocalApiServer`），預設埠 `8765`。
它讓同一臺手機上的其他軟體可以直接用這套聲庫說話、唱歌——瀏覽器外掛、字幕工具、朗讀器、
UtauTTS，都能接。

> 只綁回環地址：**區域網裡別人連不上**，也不需要連。想在電腦上用，看下面「從電腦連本機」。

## 1. 開起來

設定 → 「本地 API → 向其他應用提供聲庫」：

| 項 | 說明 |
|---|---|
| 開關 | 開啟即啟動，關掉即釋放埠 |
| 埠 | 預設 `8765`，被佔用時改一個（改了客戶端也要跟著改） |
| 令牌 | 只對 `/v1/*` 生效；第三方客戶端不帶這個頭也行（官方端點不校驗） |
| 複製地址 | 得到 `http://127.0.0.1:8765` |
| 自檢 | 內部請求一次 `/version` 與 `/speakers`，通了才算好 |
| 狀態行 | `埠 · 聲庫數 · 請求數`，持續重新整理 |
| 開啟 UtauTTS | 裝了就直接跳過去登記外部聲庫 |

## 2. 一套埠，兩套協議

| 協議 | 字首 | 誰會用 |
|---|---|---|
| 官方 VOICEVOX ENGINE API | `/`（如 `/audio_query`） | VOICEVOX 生態客戶端、各種朗讀 / 字幕外掛 |
| UtauTTS 外部聲庫協議 | `/v1/` | UtauTTS-Android 的「設定 → 外部聲庫引擎」 |

兩套互不衝突：官方端點都在根下、不帶 `/v1`。

## 3. 官方端點速查

元資訊：

| 方法 | 路徑 | 返回 |
|---|---|---|
| GET | `/version` | core 版本，如 `0.17.1` |
| GET | `/supported_devices` | `{"cpu":true,"cuda":false,"dml":false}` |
| GET | `/engine_manifest` | 客戶端做相容性判斷用，`manifest_version: 2.0` |
| GET | `/speakers` | 角色與風格列表（含 `styleId` 與 `type`） |
| GET | `/speaker_info?speaker_uuid=` | 角色詳情（立繪/試聽留空） |
| GET | `/setting` | `{"use_gpu":false}` |

合成：

| 方法 | 路徑 | 說明 |
|---|---|---|
| POST | `/audio_query` | `text`、`speaker`，可加 `is_kana=true` → AudioQuery JSON |
| POST | `/accent_phrases` | 同上，返回重音短語結構 |
| POST | `/validate_kana` | 假名寫法合法性，合法 `true`，不合法 422 |
| POST | `/synthesis` | `speaker` + AudioQuery → `audio/wav` |
| POST | `/multi_synthesis` | AudioQuery 陣列 → zip（`000.wav`、`001.wav`…） |
| POST | `/cancellable_synthesis` | 同 `/synthesis`（本地推理瞬間完成，不支援中途取消） |
| POST | `/connect_waves` | base64 WAV 陣列 → 首尾拼接 |

一次完整流程：

```bash
# 1. 取 query
curl -s "http://127.0.0.1:8765/audio_query?text=こんにちは&speaker=2" -X POST > query.json

# 2. 改引數
jq '.speedScale = 1.2 | .pitchScale = 0.03' query.json > query2.json

# 3. 合成
curl -s "http://127.0.0.1:8765/synthesis?speaker=2" \
     -X POST -H 'Content-Type: application/json' --data-binary @query2.json \
     -o hello.wav
```

AudioQuery 欄位與官方一致：`accent_phrases[]`（`moras[]` / `accent` / `pause_mora` /
`is_interrogative`）、`speedScale`、`pitchScale`、`intonationScale`、`volumeScale`、
`prePhonemeLength`、`postPhonemeLength`、`outputSamplingRate`（固定 24000）、`outputStereo`（固定 false）、`kana`。

`is_kana=true` 時按 AquesTalk 風格解析，**必須帶重音位置**：`コン'ニチワ` 可以，`コンニチワ` 會 422
（`accent not found in accent phrase`）。

## 4. 歌唱端點

| 方法 | 路徑 | 請求體 |
|---|---|---|
| POST | `/sing_frame_audio_query?speaker=` | `Score` → `FrameAudioQuery` |
| POST | `/frame_synthesis?speaker=` | `FrameAudioQuery` → `audio/wav` |
| POST | `/sing_frame_f0?speaker=` | `{score, frame_audio_query}` → `[Hz…]` |
| POST | `/sing_frame_volume?speaker=` | 同上 → `[0..1…]` |

`Score` 的硬性要求（`Score.validate()`）：**首尾都必須是休止**（`key: null, lyric: ""`）、音符首尾相接、
`frame_length` 以幀為單位（1 幀 = 256 取樣 = 1/93.75 秒）。

```json
{
  "notes": [
    { "id": "pau", "key": null, "lyric": "", "frame_length": 47 },
    { "id": "n1",  "key": 60,  "lyric": "あ", "frame_length": 94 },
    { "id": "pau2","key": null, "lyric": "", "frame_length": 47 }
  ]
}
```

**教師**（規劃 f0 與音量）和**歌手**（`frame_synthesis` 的 `speaker`）可以是兩個不同的 styleId：
`s0.vvm` 裡教師用「波音リツ」(6000)，歌手用 `frame_decode` 系列。教師傳成 `frame_decode` 的 id 會 404
——這是 core 0.17.1 的真實行為，不是對映錯了。

## 5. UtauTTS 的 `/v1`

| 方法 | 路徑 | 說明 |
|---|---|---|
| GET | `/v1/health` | `{"ok":true,...}` |
| GET | `/v1/info` | 引擎資訊 |
| GET | `/v1/voicebanks` | 聲庫列表（style 級） |
| POST | `/v1/synthesize` | `{text, styleId, speed, pitch, intonation, volume}` → WAV |

設了令牌就要帶 `X-UtauTTS-Token: <token>` 或 `Authorization: Bearer <token>`。

## 6. 從電腦連本機

服務只綁 `127.0.0.1`，所以：

1. 手機與電腦同一熱點不是必須的；
2. 用 `adb reverse tcp:8765 tcp:8765` 把手機的埠對映到電腦本地，客戶端照舊填 `http://127.0.0.1:8765`；
3. 先請求 `/version` 與 `/speakers` 自檢，再合成。

## 7. 連不上怎麼辦

| 現象 | 原因 |
|---|---|
| 連線被拒 | API 開關沒開，或埠不一致 |
| `Cleartext HTTP traffic to 127.0.0.1 not permitted` | **客戶端**自己的網路安全策略問題。Android 9 起預設禁明文 HTTP，連 `127.0.0.1` 也禁。要讓客戶端在 `network_security_config.xml` 裡放行 `127.0.0.1` |
| 503 引擎未就緒 | 一個 `.vvm` 都沒載入，先去裝聲庫 |
| 422 `accent not found` | `is_kana=true` 但沒寫重音位置 |
| 404 style | `speaker` 傳的是不存在的 styleId，先 `/speakers` 取 |

## 8. 邊界

- 請求體上限 8 MB（`sing_frame_*` 的 f0 陣列能很長），併發連線上限 4。
- `/import_user_dict` 返回 501：不支援匯入使用者詞典。
- `/speaker_info` 的圖示與試聽音訊留空——本工程不帶立繪資源。
