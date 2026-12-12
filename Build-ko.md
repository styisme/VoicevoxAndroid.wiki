# 소스에서 빌드

## 1. 필요한 것

| 의존성 | 버전 |
|---|---|
| JDK | **17**(Gradle·AGP 요구) |
| Android SDK | compileSdk / targetSdk **34**, build-tools **34.0.0** |
| Gradle | 저장소의 wrapper 사용 |
| 네트워크 | 첫 의존성 동기화에 필요, 갖춰지면 `--offline` 가능 |

`minSdk = 26`(Android 8.0)은 하위 `voicevoxcore-android` AAR이 26을 선언하기 때문입니다(`OS.setenv` 필요).

## 2. 명령줄

```bash
export JAVA_HOME=/path/to/jdk-17
export PATH=$JAVA_HOME/bin:$PATH

./gradlew :app:testDebugUnitTest --offline   # 단위 테스트
./gradlew :app:compileDebugKotlin --offline  # 컴파일만
./gradlew :app:assembleRelease --offline     # 릴리스(서명 설정 필요)
```

`assembleRelease`는 200 MB대 자산을 처리해 몇 분 걸리고 포그라운드에서 돌리면 시스템에 정리되기 쉽습니다.
백그라운드로 돌리고 로그를 읽으세요.

```bash
(./gradlew :app:assembleRelease --offline > /tmp/assemble.log 2>&1; echo "EXIT=$?" >> /tmp/assemble.log) &
tail -f /tmp/assemble.log
```

산출물: `app/build/outputs/apk/release/app-<abi>-release.apk`.

## 3. 서명

저장소 루트에 `keystore.properties`를 만듭니다.

```properties
storeFile=/absolute/path/release.jks
storePassword=******
keyAlias=voicevox
keyPassword=******
```

이 파일이 없으면 릴리스가 서명되지 않거나 Gradle 설정에 따라 실패하며 debug 빌드는 영향이 없습니다.

## 4. 테스트 실행

```bash
./gradlew :app:testDebugUnitTest --offline
```

0.46.0 기준 **210건**입니다. 형식 왕복, 지속음 병합, 구간 타임라인, 내보내기 파라미터, 판정 계층, UST/USTX 파싱,
첫 설정 페이지 순서와 약관 관문, 안내 착지점, 설정 가져오기·내보내기, 캐릭터 역명, 중국어 읽기와 사성 템플릿,
운율 모델(13건), 노래 음소 배율(8건)을 포함합니다.

> 함정 하나: 단위 테스트에서 `jp.hiroshiba.voicevoxcore.Note`는 네이티브 클래스라 생성 시 `UnsatisfiedLinkError`가 납니다.
> 그래서 엔진 객체를 만지는 테스트는 "데이터 계층"까지만 가능합니다.

또 하나: `android.jar`의 `org.json`은 mock이라 `put`/`opt`가 not mocked를 던집니다. `app/testlibs/`에 실제 `org.json`을 두어
테스트 classpath에서만 쓰고 APK에는 넣지 않습니다.

## 5. 디렉터리 구조

```
app/src/main/java/com/styisme/voicevoxport/
├── ChatActivity.kt        읽기 화면
├── SongActivity.kt        노래 화면
├── PianoRollView.kt       피아노 롤 그리기와 제스처
├── SongProject/SongScore  프로젝트와 악보 데이터(지속음 병합, 구간 분할)
├── SongRenderer.kt        엔진 렌더링
├── SongExporter.kt        WAV/MP3 창 단위 내보내기
├── Prosody.kt             운율 모델(구 경계, 악센트 핵, 모라 길이)
├── SongPhonemes.kt         노래 음소 배율과 프레임 리샘플링
├── MoraEditorActivity.kt  운율 편집 화면
├── ProjectFile.kt         .vvmproj 읽기·쓰기
├── ProjectBinder.kt       네 형식의 자동 판정과 분배
├── VvProj/VvProjSong      .vvproj 읽기/노래 구간
├── UstFile/UstxFile       .ust/.ustx
├── VoicebankStore/…       음성 엔진과 모델
└── VoicevoxEngine.kt      엔진 래퍼(GPU/CPU, 읽기/노래, 캐시)
```

## 6. CI

`.github/workflows/android.yml`이 push/PR에 반응해 테스트와 빌드를 돌립니다. 배지는 README 상단에 있습니다.
