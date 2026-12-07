# VOICEVOX Mobile 使用ガイド

[![version](https://img.shields.io/badge/version-0.29.0-green.svg)](https://github.com/styisme/VoicevoxAndroid/releases)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/styisme/VoicevoxAndroid/blob/main/LICENSE)

**VOICEVOX のオフライン音声合成をそのまま Android に**:読み上げ(カード式)、歌唱(OpenUtau 風のピアノロール)、
そして他のアプリから呼べるシステム TTS エンジン。すべて端末内で完結し、通信もテキスト送信もありません。

🌐 [中文](Home) · [English](Home-en) · **日本語**

---

## 3 分で最初の音

1. [Releases](https://github.com/styisme/VoicevoxAndroid/releases) から APK を入れます。ほとんどの端末は
   `arm64-v8a`。提供元不明アプリのインストール許可が必要です。詳細は [インストール](Install-ja)。
2. **初回起動の展開**を待ちます(モデルと辞書の解凍。数十秒〜1 分、進捗 % 表示あり)。
3. **話させる**:読み上げ画面でテキストを入力して送信。音が出ないときは [FAQ](FAQ-ja)。

歌わせたいときは [歌唱](Sing-ja) → 「デモを読み込む」→「歌う」。そのあと
[ピアノロール](Piano-Roll-ja) で自分で音符を描けます。

---

## できること

| 機能 | 内容 | 場所 |
|---|---|---|
| **読み上げ** | 文章を文ごとのカードに分割し、1 枚ずつ合成・再生 | 読み上げ画面 |
| **歌唱** | ピアノロールにかな歌詞付きの音符を描く。マルチトラック + 音声トラック、延音、ビブラート、音量、ピッチ | 歌唱画面 |
| **他形式の読み込み** | `.ustx` / `.ust` / `.vvproj`(トーク・歌唱の両方) / 独自 `.vvmproj` | 「ファイルを開く…」 |
| **ファイルマネージャから直接** | ファイルをタップ → 「他のアプリで開く」→ 本アプリが正しい画面へ | システムのファイルマネージャ |
| **自分の音声モデルを取り込む** | 「音声モデルを取り込む…」で `.vvm` を選ぶ、またはファイルマネージャでタップ。再起動なしで使える | 音声モデル管理 |
| **書き出し** | 読み上げ:文ごとの WAV または zip。歌唱:WAV / MP3 | 各メニュー |
| **システム TTS** | 他アプリの `TextToSpeech.speak()` がこの声を使う | 設定 → システム読み上げ |
| **オフライン** | エンジン・声庫・辞書すべてローカル | — |

---

## 目次

| ページ | 内容 |
|---|---|
| [インストール](Install-ja) | どの APK、初回起動で何が起きるか、動作確認 |
| [読み上げ](Talk-ja) | 自動断句、カード操作、連続再生、単文合成、書き出し |
| [歌唱](Sing-ja) | 空のロールから歌まで、UST/USTX/VVPROJ の読み込み |
| [ピアノロール](Piano-Roll-ja) | ツール、ジェスチャ、複数選択、コピー/貼り付け/移調、スナップ、取り消し、ループ |
| [表情](Expression-ja) | ピッチペン、音量カーブ、ビブラート 3 つ、延音「＋」 |
| [書き出し](Export-ja) | WAV/MP3 のパラメータ、分割レンダリング、中止、トラブル |
| [プロジェクトと形式](Projects-ja) | 各形式で何が残るか、自動判別、同期 |
| [声庫](Voicebanks-ja) | 同梱 / 追加DL / GitHub / ローカル |
| [操作ガイド(アプリ内)](Guide-ja) | 9 章 42 ステップ、1 ステップ 1 カード、初回に一度だけ確認、どの章からでも |
| [設定](Settings-ja) | 表示言語、GPU、キャッシュ、システム読み上げ、診断ログ |
| [ローカル API](Local-API-ja) | 他アプリに声庫を提供(公式 ENGINE API と UtauTTS) |
| [FAQ](FAQ-ja) | 無音、落ちる、書き出し失敗、中国語で歌える? |
| [ビルド](Build-ja) | JDK 17 + SDK 34、コマンドと CI |
| [ライセンス](Credits-ja) | コードは MIT、声はそうではない |

---

## バージョンと動作環境

- 現行 **0.29.0**(`versionCode 37`)
- **Android 8.0(API 26)以上**、arm64 端末
- APK 約 216 MB(読み上げ 57 MB + 歌唱 125 MB を同梱)。初回展開でさらに約 184 MB
- 署名は常に `CN=styisme`。上書きインストールで下書きとプロジェクトは残ります

## ダウンロード

- **GitHub Releases**(SHA256 付き): <https://github.com/styisme/VoicevoxAndroid/releases>
- **HiWear**: <https://bbs.hiwear.net/resources/3506>

## 先にひとつだけ

**コード**は MIT ですが、同梱・配布される **VOICEVOX の声・VOICEVOX Core・Open JTalk 辞書**には
それぞれの規約があります。音声を公開する前に [ライセンス](Credits-ja) を読んでください。
クレジットの書き間違いは、書かないより悪い結果になります。
