# 工程与格式

## 一、三种格式，各管一段

| | `.ustx` | `.vvproj` | `.vvmproj`（本 App 自创） |
|---|---|---|---|
| 归属 | OpenUtau / UTAU 系 | VOICEVOX 编辑器 | 本 App |
| 内容 | 歌唱轨（音符/歌词/调音/多轨） | 说话（`talk`）或唱歌（`song`） | 全部：多轨、音频轨、调音、**力度**、**颤音**、绑定 |
| 力度曲线 | ❌ | ❌ | ✅ |
| 颤音（深度/速率/延迟） | ⚠️ 语义不同 | ❌ | ✅ |
| 音频轨 | ❌ | ❌ | ✅（只存元数据） |
| 能给别人用 | ✅ OpenUtau | ✅ VOICEVOX 编辑器 | ❌ 只有本 App 能开 |

结论：**干活存 `.vvmproj`，交付存 `.ustx` / `.vvproj`**，导出时如果表情会丢，App 会提醒。

## 二、一个入口，自动识别

唱歌页菜单第一项「打开文件…（自动识别）」接受 `.ustx` / `.ust` / `.vvproj` / `.vvmproj`。

判定**只看内容**（扩展名只在内容判不出来时兜底，因为扩展名可以随手改）：

| 判据 | 结果 |
|---|---|
| `format: "voicevox-mobile-project"` | `.vvmproj` |
| 以 `ustxVersion:` 开头（YAML） | `.ustx` |
| 含 `[#VERSION]` / `[#SETTING]` | `.ust` |
| JSON 里有 `talk` / `song` / `audioItems` | `.vvproj`，再判说话还是唱歌 |

## 三、`.vvproj` 自己说清是说话还是唱歌

VOICEVOX 编辑器**同一个扩展名装两种工程**，差别只是顶层有 `talk` 还是 `song`。本 App 这样判：

1. 数 `talk.audioItems` 里**能念的文本条数**（全空白不算，和导入时的跳过规则一致）；
2. 数 `song.tracks` 里所有轨的音符总数；
3. 哪边有内容算哪边；**两边都有内容就取多的一边**，并在界面上如实说
   「两种都有（talk N 条 / song M 音）」；
4. 两边都空（编辑器刚新建就存盘）：有 `song` 段按唱歌，否则按说话。

判错也不会出错：唱歌页收到说话工程，会把文件交给说话页；说话页收到唱歌工程，交回唱歌页。
两边都是「先把文件带到目标页面，等歌手/声库列表就绪再导入」——早一秒导入，整轨就没有歌手，
导出来是静音。

## 四、绑定：`.vvmproj` 记住它丢出去的外壳

工程里有一个 `links` 段：

```json
"links": {
  "ustx":   { "name": "song.ustx",   "uri": "content://..." },
  "vvproj": { "name": "song.vvproj", "uri": "content://..." }
}
```

- 你导出 `.ustx` / `.vvproj` 成功后，这个文件就被记下来了（名字 + URI，并申请长期写权限）。
- 菜单里随即出现 **「同步到 song.ustx」**：点一下直接写回原文件，不再弹选择器，
  也不会堆出一地 `song-20261206-2311.ustx`、`song-20261206-2345.ustx`。
- 文件被删了、或长期权限被系统收回：不会假装成功，会清掉绑定并提示「重新选一个路径」。
- 绑定只活在 `.vvmproj` 里。**写进 `.ustx` / `.vvproj` 的字节与不带绑定完全一样**，
  别人的编辑器看不到、也不受影响。

## 五、`.vvmproj` 长什么样

纯 JSON 文本，能进 git、能手改：

```json
{
  "format": "voicevox-mobile-project",
  "version": 1,
  "generator": "VOICEVOX Mobile 0.29.0",
  "savedAt": "2026-12-06T23:50:00+08:00",
  "title": "夜に駆ける",
  "tempo": 132.0, "tpq": 480, "activeTrack": 0,
  "tracks": [
    {
      "name": "ミク", "kind": "sing", "singer": 6000,
      "mute": false, "solo": false, "gainDb": 0.0, "pan": 0.0,
      "notes": [
        { "position": 0, "duration": 480, "tone": 60, "lyric": "ら" },
        { "position": 480, "duration": 960, "tone": 62, "lyric": "ー",
          "vibrato": { "depth": 0.4, "rate": 5.8, "delay": 0.25 } }
      ],
      "pitch":  [ { "position": 0, "semitone": 0.0 } ],
      "volume": [ { "position": 480, "gain": 1.35 } ]
    },
    { "name": "伴奏", "kind": "audio",
      "audio": { "file": "voice.wav", "path": "...", "seconds": 12.3, "peaks": [0.1, 0.5] } }
  ]
}
```

三条设计约束：

1. **未知字段一律忽略、缺失字段一律给默认值**——老版本打开新文件不崩，新版本读老文件能读。
2. **不写派生数据**：延音就存 `lyric: "＋"`，不预先合并（合并是渲染时的事）。
3. **音频轨只存元数据**：文件名、时长、峰值、路径。不内嵌音频本体，否则几百 KB 变几十 MB，还不能 diff。

## 六、跨设备要注意

- 音频轨指向**本机缓存文件**。换台手机打开 `.vvmproj` 时，音频文件不存在，
  那条轨会被跳过并提示「有 N 条音频轨找不到音频文件」——歌唱轨照常打开，不会整份失败。
- 绑定里的 `uri` 是 SAF 授权，换设备/换文件位置后失效，会提示重新选路径。
- 想跨设备带走伴奏，就自己把音频文件一起传过去再重新导入音频轨。
