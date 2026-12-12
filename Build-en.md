# Building from source

## 1. Requirements

| Item | Version |
|---|---|
| JDK | **17** (for Gradle and Kotlin) |
| Android SDK | **platform 34**, build-tools 34.0.0 |
| Gradle | via wrapper |

Why 17: AGP 8.x requires it. `minSdk 26` because ONNX Runtime's Android AAR doesn't provide a lower API level.

## 2. Commands

```bash
cd VoicevoxAndroid
export JAVA_HOME=/path/to/jdk-17
export PATH="$JAVA_HOME/bin:$PATH"
echo "sdk.dir=/path/to/android-sdk" > local.properties

./gradlew --offline testDebugUnitTest    # all tests (205 at 0.46.0)
./gradlew --offline compileDebugKotlin   # compile only
./gradlew --offline assembleRelease      # the APK
```

`assembleRelease` needs `keystore.properties` (see below); without it the release variant fails.

Building takes a while (the native libs get packed): run it in the background and tail the log rather than
waiting in the foreground.

## 3. Signing

`keystore.properties` in the repo root:

```properties
storeFile=/absolute/path/release.jks
storePassword=...
keyAlias=voicevox
keyPassword=...
```

Keep it out of version control (`keystore.properties`, `*.jks` in `.gitignore`).

## 4. What the tests cover

210 cases: project serialisation (talk and song, full round-trip), format detection (YAML / INI / JSON, `.vvproj`
talk vs song), hold merging, the exporter's frame arithmetic, the prosody model (13), singing phoneme scales (8),
and the language menu (4). Run the tests before publishing: they catch
most "I broke the format" mistakes.

## 5. Two traps

- **`Note` is a native class**: don't instantiate it in unit tests (no native library in the JVM).
- **`org.json` must be mocked in unit tests**: the stubs in the Android SDK throw at runtime. `app/testlibs/json-20240303.jar`
  is on the **test** classpath only.

## 6. Layout

```
app/src/main/java/com/styisme/voicevoxport/
├── MainActivity.kt        entry, engine
├── ChatActivity.kt        talk screen
├── SongActivity.kt        sing screen
├── PianoRollView.kt       the roll
├── SongExporter.kt        rendering / export
├── ProjectFile.kt         .vvmproj
├── ProjectBinder.kt       format detection
└── ...
```

## 7. CI

GitHub Actions builds debug and release and attaches the APK to a release. Secrets hold the keystore; forks
build unsigned.
