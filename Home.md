# VOICEVOX Mobile 使用手册

[![version](https://img.shields.io/badge/version-0.29.0-green.svg)](https://github.com/styisme/VoicevoxAndroid/releases)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/styisme/VoicevoxAndroid/blob/main/LICENSE)

**把 VOICEVOX 的离线语音合成搬到安卓上**：说话（A.I.VOICE 式的卡片朗读）、唱歌（OpenUtau 式的钢琴帘），
以及一个能被别的应用调用的系统 TTS 引擎。全部在本机跑，不联网、不上传文本。

🌐 **中文** · [English](Home-en) · [日本語](Home-ja)

---

## 三分钟上手

1. **装 APK**：到 [Releases](https://github.com/styisme/VoicevoxAndroid/releases) 下 `arm64-v8a` 那个（绝大多数手机），
   装之前要允许「安装未知来源应用」。详见 [安装与首次启动](Install)。
2. **等它展开资源**：首次启动要解压模型和词典，几秒到几十秒，屏幕上有进度。
3. **说一句**：进说话页输入文字 → 发送。没声音先看 [常见问题](FAQ)。

想做歌：[唱歌页](Sing) → 「载入示例」听一段，再照 [钢琴帘](Piano-Roll) 自己画。

---

## 它到底能做什么

| 能力 | 说明 | 入口 |
|---|---|---|
| **说话** | 输入文本，按句拆成卡片，逐句合成朗读；可逐句重播、编辑音节、批量改音色 | 说话页 |
| **唱歌** | 钢琴帘画音符、写假名歌词，多轨 + 音频轨，支持延音、颤音、力度、调音 | 唱歌页 |
| **导入别人家的工程** | `.ustx` / `.ust` / `.vvproj`（说话与唱歌都认）/ 自家 `.vvmproj` | 唱歌页「打开文件…」 |
| **在文件管理器里直接开** | 点文件 → 「用其他应用打开」→ 本 App，自动进对的页面 | 系统文件管理器 |
| **导入自己的声库** | 「导入声库…」选一个 `.vvm`，或在文件管理器里点它；不用重启就生效 | 声库管理 |
| **导出** | 说话：单句 WAV、全部 WAV 打包 zip；唱歌：WAV、MP3 | 各自菜单 |
| **当系统 TTS 用** | 别的 App 调 `TextToSpeech.speak()` 时用这里的音色读 | 设置 → 系统朗读 |
| **离线** | 引擎、声库、词典全在本机，断网可用 | — |

---

## 手册目录

| 页面 | 讲什么 |
|---|---|
| [安装与首次启动](Install) | 选哪个 APK、装完第一次要等什么、怎么确认装好了 |
| [说话页](Talk) | 断句、卡片、逐句朗读、自动追踪、单句合成、导出 |
| [唱歌页](Sing) | 从零画一段旋律到唱出来，导入 UST/USTX/VVPROJ |
| [钢琴帘](Piano-Roll) | 工具、手势、多选、复制粘贴移调、吸附、撤销、循环 |
| [表情：颤音与力度](Expression) | 调音铅笔、力度曲线、颤音三参数、`＋` 延音的规则与坑 |
| [导出音频](Export) | WAV / MP3 参数、分段渲染、取消、失败怎么排查 |
| [工程与格式](Projects) | 三种格式谁存什么、自动识别、绑定与「同步到」 |
| [声库管理](Voicebanks) | 内置 / 按需下载 / 从 GitHub 装 / 本地导入 |
| [操作指南（应用内）](Guide) | 六站一条路线：对话→声库→唱歌→单句合成→朗读→设置，遮罩盖住界面点着走 |
| [设置](Settings) | 语言、GPU、缓存、系统朗读参数、诊断日志 |
| [本地 API](Local-API) | 把声库借给别的软件：官方 ENGINE API 与 UtauTTS 协议 |
| [常见问题](FAQ) | 没声音、闪退、导出中断、中文能唱吗…… |
| [从源码构建](Build) | JDK 17 + SDK 34，命令行与 CI |
| [许可与署名](Credits) | 代码 MIT，音源另有条款；发布音频该写什么 |

---

## 版本与要求

- 当前版本 **0.29.0**（`versionCode 37`）
- 系统要求 **Android 8.0（API 26）及以上**，arm64 设备
- 安装包约 216 MB（说话 57 MB + 歌唱 125 MB 都打在包里），首次启动解包后再占约 184 MB
- 签名固定为 `CN=styisme`，所以后续版本可以**直接覆盖安装**，草稿与工程都保留

## 下载渠道

- **GitHub Releases**（推荐，带 SHA256）：<https://github.com/styisme/VoicevoxAndroid/releases>
- **HiWear 资源页**：<https://bbs.hiwear.net/resources/3506>

## 一个必须说清的事

这个 App 的**代码**是 MIT，但随包分发的 **VOICEVOX 音源、VOICEVOX Core、Open JTalk 词典**各有各的条款。
拿它做视频、发音频之前，请先读 [许可与署名](Credits)——署名串写错比不写更麻烦。
