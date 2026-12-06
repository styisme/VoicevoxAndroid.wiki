# 本地 API：把声库借给别的软件

App 里除了界面，还运行着一个**只监听 `127.0.0.1`** 的 HTTP 服务（`LocalApiServer`），默认端口 `8765`。
它让同一台手机上的其他软件可以直接用这套声库说话、唱歌——浏览器插件、字幕工具、朗读器、
UtauTTS，都能接。

> 只绑回环地址：**局域网里别人连不上**，也不需要连。想在电脑上用，看下面「从电脑连本机」。

## 1. 开起来

设置 → 「本地 API → 向其他应用提供声库」：

| 项 | 说明 |
|---|---|
| 开关 | 打开即启动，关掉即释放端口 |
| 端口 | 默认 `8765`，被占用时改一个（改了客户端也要跟着改） |
| 令牌 | 只对 `/v1/*` 生效；第三方客户端不带这个头也行（官方端点不校验） |
| 复制地址 | 得到 `http://127.0.0.1:8765` |
| 自检 | 内部请求一次 `/version` 与 `/speakers`，通了才算好 |
| 状态行 | `端口 · 声库数 · 请求数`，持续刷新 |
| 打开 UtauTTS | 装了就直接跳过去登记外部声库 |

## 2. 一套端口，两套协议

| 协议 | 前缀 | 谁会用 |
|---|---|---|
| 官方 VOICEVOX ENGINE API | `/`（如 `/audio_query`） | VOICEVOX 生态客户端、各种朗读 / 字幕插件 |
| UtauTTS 外部声库协议 | `/v1/` | UtauTTS-Android 的「设置 → 外部声库引擎」 |

两套互不冲突：官方端点都在根下、不带 `/v1`。

## 3. 官方端点速查

元信息：

| 方法 | 路径 | 返回 |
|---|---|---|
| GET | `/version` | core 版本，如 `0.17.1` |
| GET | `/supported_devices` | `{"cpu":true,"cuda":false,"dml":false}` |
| GET | `/engine_manifest` | 客户端做兼容性判断用，`manifest_version: 2.0` |
| GET | `/speakers` | 角色与风格列表（含 `styleId` 与 `type`） |
| GET | `/speaker_info?speaker_uuid=` | 角色详情（立绘/试听留空） |
| GET | `/setting` | `{"use_gpu":false}` |

合成：

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/audio_query` | `text`、`speaker`，可加 `is_kana=true` → AudioQuery JSON |
| POST | `/accent_phrases` | 同上，返回重音短语结构 |
| POST | `/validate_kana` | 假名写法合法性，合法 `true`，不合法 422 |
| POST | `/synthesis` | `speaker` + AudioQuery → `audio/wav` |
| POST | `/multi_synthesis` | AudioQuery 数组 → zip（`000.wav`、`001.wav`…） |
| POST | `/cancellable_synthesis` | 同 `/synthesis`（本地推理瞬间完成，不支持中途取消） |
| POST | `/connect_waves` | base64 WAV 数组 → 首尾拼接 |

一次完整流程：

```bash
# 1. 取 query
curl -s "http://127.0.0.1:8765/audio_query?text=こんにちは&speaker=2" -X POST > query.json

# 2. 改参数
jq '.speedScale = 1.2 | .pitchScale = 0.03' query.json > query2.json

# 3. 合成
curl -s "http://127.0.0.1:8765/synthesis?speaker=2" \
     -X POST -H 'Content-Type: application/json' --data-binary @query2.json \
     -o hello.wav
```

AudioQuery 字段与官方一致：`accent_phrases[]`（`moras[]` / `accent` / `pause_mora` /
`is_interrogative`）、`speedScale`、`pitchScale`、`intonationScale`、`volumeScale`、
`prePhonemeLength`、`postPhonemeLength`、`outputSamplingRate`（固定 24000）、`outputStereo`（固定 false）、`kana`。

`is_kana=true` 时按 AquesTalk 风格解析，**必须带重音位置**：`コン'ニチワ` 可以，`コンニチワ` 会 422
（`accent not found in accent phrase`）。

## 4. 歌唱端点

| 方法 | 路径 | 请求体 |
|---|---|---|
| POST | `/sing_frame_audio_query?speaker=` | `Score` → `FrameAudioQuery` |
| POST | `/frame_synthesis?speaker=` | `FrameAudioQuery` → `audio/wav` |
| POST | `/sing_frame_f0?speaker=` | `{score, frame_audio_query}` → `[Hz…]` |
| POST | `/sing_frame_volume?speaker=` | 同上 → `[0..1…]` |

`Score` 的硬性要求（`Score.validate()`）：**首尾都必须是休止**（`key: null, lyric: ""`）、音符首尾相接、
`frame_length` 以帧为单位（1 帧 = 256 采样 = 1/93.75 秒）。

```json
{
  "notes": [
    { "id": "pau", "key": null, "lyric": "", "frame_length": 47 },
    { "id": "n1",  "key": 60,  "lyric": "あ", "frame_length": 94 },
    { "id": "pau2","key": null, "lyric": "", "frame_length": 47 }
  ]
}
```

**教师**（规划 f0 与音量）和**歌手**（`frame_synthesis` 的 `speaker`）可以是两个不同的 styleId：
`s0.vvm` 里教师用「波音リツ」(6000)，歌手用 `frame_decode` 系列。教师传成 `frame_decode` 的 id 会 404
——这是 core 0.17.1 的真实行为，不是映射错了。

## 5. UtauTTS 的 `/v1`

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/v1/health` | `{"ok":true,...}` |
| GET | `/v1/info` | 引擎信息 |
| GET | `/v1/voicebanks` | 声库列表（style 级） |
| POST | `/v1/synthesize` | `{text, styleId, speed, pitch, intonation, volume}` → WAV |

设了令牌就要带 `X-UtauTTS-Token: <token>` 或 `Authorization: Bearer <token>`。

## 6. 从电脑连本机

服务只绑 `127.0.0.1`，所以：

1. 手机与电脑同一热点不是必须的；
2. 用 `adb reverse tcp:8765 tcp:8765` 把手机的端口映射到电脑本地，客户端照旧填 `http://127.0.0.1:8765`；
3. 先请求 `/version` 与 `/speakers` 自检，再合成。

## 7. 连不上怎么办

| 现象 | 原因 |
|---|---|
| 连接被拒 | API 开关没开，或端口不一致 |
| `Cleartext HTTP traffic to 127.0.0.1 not permitted` | **客户端**自己的网络安全策略问题。Android 9 起默认禁明文 HTTP，连 `127.0.0.1` 也禁。要让客户端在 `network_security_config.xml` 里放行 `127.0.0.1` |
| 503 引擎未就绪 | 一个 `.vvm` 都没加载，先去装声库 |
| 422 `accent not found` | `is_kana=true` 但没写重音位置 |
| 404 style | `speaker` 传的是不存在的 styleId，先 `/speakers` 取 |

## 8. 边界

- 请求体上限 8 MB（`sing_frame_*` 的 f0 数组能很长），并发连接上限 4。
- `/import_user_dict` 返回 501：不支持导入用户词典。
- `/speaker_info` 的图标与试听音频留空——本工程不带立绘资源。
