# 從原始碼建置

## 一、需要什麼

| 依賴 | 版本 |
|---|---|
| JDK | **17**（Gradle 與 AGP 要求） |
| Android SDK | compileSdk / targetSdk **34**，build-tools **34.0.0** |
| Gradle | 用倉庫自帶 wrapper |
| 網路 | 首次同步依賴需要；依賴齊了可以 `--offline` |

`minSdk = 26`（Android 8.0）：底層 `voicevoxcore-android` 的 AAR 宣告瞭 26（`OS.setenv` 需要）。

## 二、命令列

```bash
export JAVA_HOME=/path/to/jdk-17
export PATH=$JAVA_HOME/bin:$PATH

# 單元測試
./gradlew :app:testDebugUnitTest --offline

# 只編譯
./gradlew :app:compileDebugKotlin --offline

# 打 release（需要簽章配置，見下）
./gradlew :app:assembleRelease --offline
```

`assembleRelease` 要幾分鐘（要處理兩百多兆的資源），前臺跑容易被系統掐掉，
建議後台跑並讀日誌：

```bash
(./gradlew :app:assembleRelease --offline > /tmp/assemble.log 2>&1; echo "EXIT=$?" >> /tmp/assemble.log) &
tail -f /tmp/assemble.log
```

產物：`app/build/outputs/apk/release/app-<abi>-release.apk`。

## 三、簽章

在倉庫根建 `keystore.properties`：

```properties
storeFile=/absolute/path/release.jks
storePassword=******
keyAlias=voicevox
keyPassword=******
```

沒這個檔案時 release 會建置成未簽章包（或按 gradle 配置失敗），debug 不受影響。

## 四、跑測試

```bash
./gradlew :app:testDebugUnitTest --offline
```

當前 212 例：格式往返、延音合併、分段時間軸、匯出引數、識別層、UST/USTX 解析、
初次設定頁序與條款門禁、導覽落點、設定匯入匯出、角色譯名、中文讀音與四聲模板、
韻律模型（13 例）、歌唱音素倍率（8 例）、語言選單（4 例）等。

> 一個坑：單元測試裡 `jp.hiroshiba.voicevoxcore.Note` 是 native 類，構造會 `UnsatisfiedLinkError`；
> 所以涉及引擎物件的測試只能到「資料層」為止。

另一個坑：`android.jar` 裡的 `org.json` 被 mock 過（`put`/`opt` 拋 not mocked），
所以 `app/testlibs/` 裡放了一份真實 `org.json`，只在測試 classpath 用，不進 APK。

## 五、目錄結構

```
app/src/main/java/com/styisme/voicevoxport/
├── ChatActivity.kt        說話頁
├── SongActivity.kt        唱歌頁
├── PianoRollView.kt       鋼琴簾繪製與手勢
├── SongProject/SongScore  工程與譜面資料（含延音合併、切段）
├── SongRenderer.kt        引擎渲染
├── SongExporter.kt        WAV/MP3 分窗匯出
├── Mp3Writer.kt           LAME 純 Java 移植封裝
├── ProjectFile.kt         .vvmproj 讀寫
├── ProjectBinder.kt       三種格式的自動識別與分派
├── VvProj/VvProjSong      .vvproj 說話/唱歌段
├── UstFile/UstxFile       .ust/.ustx
├── VoicebankStore/…       聲庫與模型
└── VoicevoxEngine.kt      引擎封裝（GPU/CPU、說話/歌唱、快取）
```

## 六、CI

`.github/workflows/android.yml`：push/PR 觸發，跑測試並建置；徽章在 README 頂部。
