# 로컬 API: 음성 엔진을 다른 소프트웨어에 빌려주기

앱에는 UI 외에 **`127.0.0.1`만 수신**하는 HTTP 서비스(`LocalApiServer`)가 있고 기본 포트는 `8765`입니다.
같은 기기의 다른 소프트웨어가 이 음성 엔진으로 읽고 노래할 수 있습니다. 브라우저 확장, 자막 도구, 리더, UtauTTS 모두 연결됩니다.

> 루프백에만 바인딩하므로 **LAN의 다른 기기는 접속할 수 없고**, 접속할 필요도 없습니다. PC에서 쓰려면 아래 "PC에서 이 기기에 연결"을 보세요.

## 1. 켜기

설정 → "로컬 API → 다른 앱에 음성 엔진 제공":

| 항목 | 설명 |
|---|---|
| 스위치 | 켜면 시작, 끄면 포트 해제 |
| 포트 | 기본 `8765`, 사용 중이면 변경(클라이언트도 함께 변경) |
| 토큰 | `/v1/*`에만 적용, 서드파티 클라이언트가 헤더를 안 붙여도 됨(공식 엔드포인트는 검사하지 않음) |
| 주소 복사 | `http://127.0.0.1:8765` |
| 자체 점검 | 내부에서 `/version`과 `/speakers`를 한 번 호출해 통과 확인 |
| 상태 줄 | `포트 · 음성 엔진 수 · 요청 수`를 계속 갱신 |
| UtauTTS 열기 | 설치돼 있으면 외부 음성 엔진 등록 화면으로 이동 |

## 2. 한 포트, 두 프로토콜

| 프로토콜 | 접두사 | 사용자 |
|---|---|---|
| 공식 VOICEVOX ENGINE API | `/`(예: `/audio_query`) | VOICEVOX 생태계 클라이언트, 각종 읽기·자막 플러그인 |
| UtauTTS 외부 음성 엔진 프로토콜 | `/v1/` | UtauTTS-Android "설정 → 외부 음성 엔진" |

겹치지 않습니다. 공식 엔드포인트는 모두 루트 아래이며 `/v1`이 없습니다.

## 3. 공식 엔드포인트 요약

| 메서드 | 경로 | 반환 |
|---|---|---|
| GET | `/version` | core 버전(예: `0.17.1`) |
| GET | `/supported_devices` | `{"cpu":true,"cuda":false,"dml":false}` |
| GET | `/engine_manifest` | 클라이언트 호환성 판단용, `manifest_version: 2.0` |
| GET | `/speakers` | 캐릭터·스타일 목록(`styleId`, `type`) |
| GET | `/speaker_info?speaker_uuid=` | 캐릭터 상세(일러스트·미리듣기는 비어 있음) |
| POST | `/audio_query` | `text`, `speaker`, 선택 `is_kana=true` → AudioQuery JSON |
| POST | `/accent_phrases` | 위와 같음, 악센트 구 구조 반환 |
| POST | `/validate_kana` | 가나 표기 검증, 통과하면 `true`, 아니면 422 |
| POST | `/synthesis` | `speaker` + AudioQuery → `audio/wav` |
| POST | `/multi_synthesis` | AudioQuery 배열 → zip(`000.wav`, `001.wav`…) |
| POST | `/sing_frame_audio_query?speaker=` | `Score` → `FrameAudioQuery` |
| POST | `/frame_synthesis?speaker=` | `FrameAudioQuery` → `audio/wav` |

전체 흐름:

```bash
curl -s "http://127.0.0.1:8765/audio_query?text=こんにちは&speaker=2" -X POST > query.json
jq '.speedScale = 1.2' query.json > query2.json
curl -s "http://127.0.0.1:8765/synthesis?speaker=2" -X POST \
     -H 'Content-Type: application/json' --data-binary @query2.json -o hello.wav
```

AudioQuery 필드는 공식과 같습니다: `accent_phrases[]`(`moras[]` / `accent` / `pause_mora` / `is_interrogative`),
`speedScale`, `pitchScale`, `intonationScale`, `volumeScale`, `prePhonemeLength`, `postPhonemeLength`,
`outputSamplingRate`(24000 고정), `outputStereo`(false 고정), `kana`.

`is_kana=true`는 AquesTalk식 파싱이며 **악센트 위치가 필수**입니다. `コン'ニチワ`는 되고 `コンニチワ`는 422(`accent not found in accent phrase`)입니다.
`Score`는 **앞뒤가 모두 쉼**(`key: null, lyric: ""`), 음표 연속, `frame_length`는 프레임 단위(1프레임 = 256샘플 = 1/93.75초)여야 합니다.
교사(f0·볼륨 계획)와 가수(`frame_synthesis`)는 다른 styleId여도 되며, `s0.vvm`에서 교사는 波音リツ(6000), 가수는 `frame_decode` 계열입니다.

## 4. UtauTTS의 `/v1`

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/v1/health` | `{"ok":true,...}` |
| GET | `/v1/info` | 엔진 정보 |
| GET | `/v1/voicebanks` | 음성 엔진 목록(스타일 단위) |
| POST | `/v1/synthesize` | `{text, styleId, speed, pitch, intonation, volume}` → WAV |

토큰을 설정했다면 `X-UtauTTS-Token: <token>` 또는 `Authorization: Bearer <token>`이 필요합니다.

## 5. PC에서 이 기기에 연결

1. 같은 핫스폿에 있을 필요는 없습니다.
2. `adb reverse tcp:8765 tcp:8765`로 기기 포트를 PC 로컬로 매핑하고 클라이언트는 그대로 `http://127.0.0.1:8765`를 씁니다.
3. `/version`과 `/speakers`로 먼저 점검한 뒤 합성합니다.

## 6. 연결이 안 될 때

| 증상 | 원인 |
|---|---|
| 연결 거부 | API 스위치가 꺼졌거나 포트가 다름 |
| `Cleartext HTTP traffic to 127.0.0.1 not permitted` | **클라이언트**의 네트워크 보안 설정 문제. Android 9부터 평문 HTTP는 `127.0.0.1`도 기본 금지이므로 클라이언트의 `network_security_config.xml`에서 허용해야 함 |
| 503 엔진 준비 안 됨 | `.vvm`이 하나도 로드되지 않음, 먼저 음성 엔진 설치 |
| 422 `accent not found` | `is_kana=true`인데 악센트 위치가 없음 |
| 404 style | 없는 styleId, `/speakers`로 먼저 확인 |

## 7. 경계

- 요청 본문 상한 8 MB(`sing_frame_*`의 f0 배열이 길어질 수 있음), 동시 연결 4개.
- 운율 편집과 모라별 길이는 HTTP 엔드포인트가 **없습니다**. 클라이언트가 `AudioQuery`의 `accent_phrases`를 직접 고쳐야 합니다.
- `/speaker_info`의 아이콘과 미리듣기는 비어 있습니다. 이 프로젝트에 일러스트 자산이 없습니다.
