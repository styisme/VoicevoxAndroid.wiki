# ソースからビルド

## 1. 必要なもの

| 項目 | バージョン |
|---|---|
| JDK | **17**(Gradle と Kotlin 用) |
| Android SDK | **platform 34**、build-tools 34.0.0 |
| Gradle | wrapper 経由 |

17 の理由:AGP 8.x が要求します。`minSdk 26` は ONNX Runtime の Android AAR がそれ未満を提供しないため。

## 2. コマンド

```bash
cd VoicevoxAndroid
export JAVA_HOME=/path/to/jdk-17
export PATH="$JAVA_HOME/bin:$PATH"
echo "sdk.dir=/path/to/android-sdk" > local.properties

./gradlew --offline testDebugUnitTest    # 全テスト(0.45.1 で 205 件)
./gradlew --offline compileDebugKotlin   # コンパイルのみ
./gradlew --offline assembleRelease      # APK
```

`assembleRelease` には `keystore.properties` が必要です(下記)。無いと release ビルドが失敗します。

ビルドは時間がかかります(ネイティブライブラリの梱包)。前景で待たず、バックグラウンドで走らせて
ログを追うのが現実的です。

## 3. 署名

リポジトリ直下の `keystore.properties`:

```properties
storeFile=/absolute/path/release.jks
storePassword=...
keyAlias=voicevox
keyPassword=...
```

バージョン管理には入れないでください(`.gitignore` に `keystore.properties`、`*.jks`)。

## 4. テストが見ているもの

205 件:プロジェクトのシリアライズ(トークと歌唱の往復)、形式判別(YAML / INI / JSON、`.vvproj` の
トーク vs 歌唱)、延音の結合、書き出しのフレーム計算、韻律モデル(13 件)、歌唱の音素倍率(8 件)、
言語メニュー(4 件)。公開前に流してください。
「形式を壊した」類のミスの大半はここで止まります。

## 5. つまずきやすい 2 点

- **`Note` はネイティブクラス**:ユニットテストで生成しないでください(JVM にネイティブライブラリが無い)。
- **`org.json` はユニットテストでモック必須**:Android SDK のスタブは実行時に例外を投げます。
  `app/testlibs/json-20240303.jar` は**テスト**のクラスパスにのみ置きます。

## 6. 構成

```
app/src/main/java/com/styisme/voicevoxport/
├── MainActivity.kt        エントリ、エンジン
├── ChatActivity.kt        読み上げ画面
├── SongActivity.kt        歌唱画面
├── PianoRollView.kt       ピアノロール
├── SongExporter.kt        レンダリング / 書き出し
├── ProjectFile.kt         .vvmproj
├── ProjectBinder.kt       形式判別
└── ...
```

## 7. CI

GitHub Actions が debug と release をビルドし、APK をリリースに添付します。署名鍵は Secrets。
フォークでは未署名ビルドになります。
