# ローカル API:声庫を他のアプリに貸す

本アプリは UI のほかに、**`127.0.0.1` だけ**を待ち受ける HTTP サーバ(`LocalApiServer`)を動かします。
既定ポートは `8765`。同じ端末の他のソフトがこの声で喋り、歌えます — ブラウザ拡張、字幕ツール、
読み上げソフト、UtauTTS など。

> ループバックのみ。LAN 上の誰も繋げませんし、繋げる必要もありません。PC から使う方法は「PC から繋ぐ」。

## 1. 有効にする

設定 → 「ローカル API → 他のアプリに声庫を提供」:

| 項目 | 内容 |
|---|---|
| スイッチ | オンで起動、オフでポート解放 |
| ポート | 既定 `8765`。埋まっていれば変更(クライアント側も合わせる) |
| トークン | `/v1/*` にのみ有効。公式エンドポイントは検証しない(公式クライアントはこのヘッダを知らない) |
| アドレスをコピー | `http://127.0.0.1:8765` |
| セルフテスト | 内部で `/version` と `/speakers` を叩く。通れば正常 |
| 状態行 | `ポート · 声庫数 · リクエスト数` を継続更新 |
| UtauTTS を開く | 導入済みなら外部声庫エンジンとして登録しに行く |

## 2. 1 つのポート、2 つのプロトコル

| プロトコル | 前置き | 使う側 |
|---|---|---|
| 公式 VOICEVOX ENGINE API | `/`(`/audio_query` など) | VOICEVOX 系クライアント、読み上げ / 字幕プラグイン |
| UtauTTS 外部声庫プロトコル | `/v1/` | UtauTTS-Android → 設定 → 外部声庫エンジン |

衝突しません。公式はルート直下で `/v1` を付けません。

## 3. 公式エンドポイント

メタ情報:

| 方法 | パス | 返り値 |
|---|---|---|
| GET | `/version` | core のバージョン(例 `0.17.1`) |
| GET | `/supported_devices` | `{"cpu":true,"cuda":false,"dml":false}` |
| GET | `/engine_manifest` | 互換性判定用、`manifest_version: 2.0` |
| GET | `/speakers` | キャラクターとスタイル(`styleId`、`type` 込み) |
| GET | `/speaker_info?speaker_uuid=` | キャラクター詳細(アイコン/試聴は空) |
| GET | `/setting` | `{"use_gpu":false}` |

合成:

| 方法 | パス | 内容 |
|---|---|---|
| POST | `/audio_query` | `text`、`speaker`、任意で `is_kana=true` → AudioQuery JSON |
| POST | `/accent_phrases` | 同上、アクセント句構造 |
| POST | `/validate_kana` | かな表記が正しければ `true`、駄目なら 422 |
| POST | `/synthesis` | `speaker` + AudioQuery → `audio/wav` |
| POST | `/multi_synthesis` | AudioQuery 配列 → zip(`000.wav`、`001.wav`…) |
| POST | `/cancellable_synthesis` | `/synthesis` と同じ(ローカル推論は一瞬で、途中キャンセル不可) |
| POST | `/connect_waves` | base64 WAV 配列 → 連結 |

一連の流れ:

```bash
curl -s "http://127.0.0.1:8765/audio_query?text=こんにちは&speaker=2" -X POST > query.json
jq '.speedScale = 1.2 | .pitchScale = 0.03' query.json > query2.json
curl -s "http://127.0.0.1:8765/synthesis?speaker=2" \
     -X POST -H 'Content-Type: application/json' --data-binary @query2.json -o hello.wav
```

AudioQuery のフィールドは公式と同じ:`accent_phrases[]`(`moras[]`、`accent`、`pause_mora`、
`is_interrogative`)、`speedScale`、`pitchScale`、`intonationScale`、`volumeScale`、
`prePhonemeLength`、`postPhonemeLength`、`outputSamplingRate`(24000 固定)、`outputStereo`(false 固定)、`kana`。

`is_kana=true` は AquesTalk 風に解析され、**アクセント位置が必須**です。`コン'ニチワ` は通り、
`コンニチワ` は 422 `accent not found in accent phrase` になります。

## 4. 歌唱エンドポイント

| 方法 | パス | ボディ |
|---|---|---|
| POST | `/sing_frame_audio_query?speaker=` | `Score` → `FrameAudioQuery` |
| POST | `/frame_synthesis?speaker=` | `FrameAudioQuery` → `audio/wav` |
| POST | `/sing_frame_f0?speaker=` | `{score, frame_audio_query}` → `[Hz…]` |
| POST | `/sing_frame_volume?speaker=` | 同上 → `[0..1…]` |

`Score` の必須条件(`Score.validate()`):**両端が休符**(`key: null, lyric: ""`)、音符が隙間なく連続、
`frame_length` はフレーム単位(1 フレーム = 256 サンプル = 1/93.75 秒)。

```json
{ "notes": [
  { "id": "pau", "key": null, "lyric": "", "frame_length": 47 },
  { "id": "n1",  "key": 60,  "lyric": "あ", "frame_length": 94 },
  { "id": "pau2","key": null, "lyric": "", "frame_length": 47 } ] }
```

**教師**(f0 と音量を設計)と**歌手**(`frame_synthesis` の `speaker`)は別の styleId で構いません。
`s0.vvm` では教師が「波音リツ」(6000)、歌手が `frame_decode` 系です。教師に `frame_decode` の id を渡すと 404
— これは core 0.17.1 の実際の挙動で、マッピングの誤りではありません。

## 5. UtauTTS の `/v1`

| 方法 | パス | 内容 |
|---|---|---|
| GET | `/v1/health` | `{"ok":true,...}` |
| GET | `/v1/info` | エンジン情報 |
| GET | `/v1/voicebanks` | 声庫一覧(スタイル単位) |
| POST | `/v1/synthesize` | `{text, styleId, speed, pitch, intonation, volume}` → WAV |

トークンを設定した場合は `X-UtauTTS-Token: <token>` か `Authorization: Bearer <token>` を付けます。

## 6. PC から繋ぐ

ループバック限定なので:

1. 同一ホットスポットは不要;
2. `adb reverse tcp:8765 tcp:8765` で端末のポートを PC のループバックへ;
3. `/version` と `/speakers` で疎通確認してから合成。

## 7. 繋がらないとき

| 症状 | 原因 |
|---|---|
| 接続拒否 | API スイッチがオフ、またはポート不一致 |
| `Cleartext HTTP traffic to 127.0.0.1 not permitted` | **クライアント側**のネットワーク設定。Android 9 以降は平文 HTTP を既定で禁止し、ループバックも対象。クライアントの `network_security_config.xml` で `127.0.0.1` を許可する必要あり |
| 503 エンジン未準備 | `.vvm` を 1 つも読み込んでいない。先に声庫を導入 |
| 422 `accent not found` | `is_kana=true` でアクセント位置が無い |
| 404 style | 存在しない `speaker`。先に `/speakers` |

## 8. 制限

- リクエストボディ上限 8 MB(`sing_frame_*` の f0 配列は長くなる)、同時接続 4。
- `/import_user_dict` は 501(ユーザー辞書の読み込み非対応)。
- `/speaker_info` のアイコンと試聴は空 — 本プロジェクトはキャラクター画像を同梱していません。
