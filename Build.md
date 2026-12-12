# 从源码构建

## 一、需要什么

| 依赖 | 版本 |
|---|---|
| JDK | **17**（Gradle 与 AGP 要求） |
| Android SDK | compileSdk / targetSdk **34**，build-tools **34.0.0** |
| Gradle | 用仓库自带 wrapper |
| 网络 | 首次同步依赖需要；依赖齐了可以 `--offline` |

`minSdk = 26`（Android 8.0）：底层 `voicevoxcore-android` 的 AAR 声明了 26（`OS.setenv` 需要）。

## 二、命令行

```bash
export JAVA_HOME=/path/to/jdk-17
export PATH=$JAVA_HOME/bin:$PATH

# 单元测试
./gradlew :app:testDebugUnitTest --offline

# 只编译
./gradlew :app:compileDebugKotlin --offline

# 打 release（需要签名配置，见下）
./gradlew :app:assembleRelease --offline
```

`assembleRelease` 要几分钟（要处理两百多兆的资源），前台跑容易被系统掐掉，
建议后台跑并读日志：

```bash
(./gradlew :app:assembleRelease --offline > /tmp/assemble.log 2>&1; echo "EXIT=$?" >> /tmp/assemble.log) &
tail -f /tmp/assemble.log
```

产物：`app/build/outputs/apk/release/app-<abi>-release.apk`。

## 三、签名

在仓库根建 `keystore.properties`：

```properties
storeFile=/absolute/path/release.jks
storePassword=******
keyAlias=voicevox
keyPassword=******
```

没这个文件时 release 会构建成未签名包（或按 gradle 配置失败），debug 不受影响。

## 四、跑测试

```bash
./gradlew :app:testDebugUnitTest --offline
```

当前 205 例：格式往返、延音合并、分段时间轴、导出参数、识别层、UST/USTX 解析、
初次设置页序与条款门禁、导览落点、设置导入导出、角色译名、中文读音与四声模板、
韵律模型（13 例）、歌唱音素倍率（8 例）、语言菜单（4 例）等。

> 一个坑：单元测试里 `jp.hiroshiba.voicevoxcore.Note` 是 native 类，构造会 `UnsatisfiedLinkError`；
> 所以涉及引擎对象的测试只能到「数据层」为止。

另一个坑：`android.jar` 里的 `org.json` 被 mock 过（`put`/`opt` 抛 not mocked），
所以 `app/testlibs/` 里放了一份真实 `org.json`，只在测试 classpath 用，不进 APK。

## 五、目录结构

```
app/src/main/java/com/styisme/voicevoxport/
├── ChatActivity.kt        说话页
├── SongActivity.kt        唱歌页
├── PianoRollView.kt       钢琴帘绘制与手势
├── SongProject/SongScore  工程与谱面数据（含延音合并、切段）
├── SongRenderer.kt        引擎渲染
├── SongExporter.kt        WAV/MP3 分窗导出
├── Mp3Writer.kt           LAME 纯 Java 移植封装
├── ProjectFile.kt         .vvmproj 读写
├── ProjectBinder.kt       三种格式的自动识别与分派
├── VvProj/VvProjSong      .vvproj 说话/唱歌段
├── UstFile/UstxFile       .ust/.ustx
├── VoicebankStore/…       声库与模型
└── VoicevoxEngine.kt      引擎封装（GPU/CPU、说话/歌唱、缓存）
```

## 六、CI

`.github/workflows/android.yml`：push/PR 触发，跑测试并构建；徽章在 README 顶部。
