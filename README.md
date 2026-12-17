# JellyTube

**음원을 모아 가사와 함께 듣는 음악 앱.**

Android 와 iOS 에서 같은 화면으로 동작하고, PC 의 음악 파일은 함께 들어 있는 데스크톱 앱으로 폰에 보낼 수 있습니다.

이 저장소는 설치 파일을 내려받는 곳입니다. 소스 코드는 담지 않습니다.

## 주요 기능

- **어디서든 모으기** — 링크, 폰에 있는 파일, 다른 앱의 공유, PC 에서 보내기로 곡을 모읍니다.
- **가사와 함께** — 가사를 자동으로 찾아 재생에 맞춰 보여 주고, 외국어 가사는 번역과 읽는 법을 함께 보여 줍니다.
- **듣는 방식 그대로** — 플레이리스트, 구간 반복, 속도·키 조절, 잠들기 타이머.
- **기기가 바뀌어도** — 매일 자동 백업하고, Android 와 iPhone 사이에서 데이터를 통째로 옮기거나 플레이리스트·곡만 골라 보냅니다.
- **나만 보는 공간** — 숨은 입구로만 들어가는 비밀 플레이리스트.

## 설치

| 플랫폼 | 받는 곳 | 방법 |
|---|---|---|
| Android | [최신 모바일 릴리스](https://github.com/kintmin/jellytube-releases/releases/latest) | APK 를 받아 설치합니다. 앱이 새 버전을 알려 줍니다. |
| iOS | [최신 모바일 릴리스](https://github.com/kintmin/jellytube-releases/releases/latest) | [SideStore](https://sidestore.io/) 로 IPA 를 설치합니다. 아래 소스를 추가하면 새 버전이 SideStore 에 뜹니다. 무료 Apple ID 로 서명하므로 7일마다 SideStore 에서 갱신해야 합니다. |
| Windows | [릴리스 목록](https://github.com/kintmin/jellytube-releases/releases?q=desktop&expanded=true) | `desktop/v…` 릴리스 중 가장 위의 MSI 나 EXE 로 설치합니다. |
| macOS | [릴리스 목록](https://github.com/kintmin/jellytube-releases/releases?q=desktop&expanded=true) | `desktop/v…` 릴리스 중 가장 위의 DMG 로 설치합니다. Apple Silicon 전용입니다. 서명하지 않아 처음 열 때 막히면 시스템 설정 > 개인정보 보호 및 보안에서 "그래도 열기" 를 누릅니다. |

SideStore 소스: `https://github.com/kintmin/jellytube-releases/releases/latest/download/source.json`

새 버전에서 바뀐 점은 릴리스 페이지 맨 위에 있습니다.
모바일은 고정 주소로도 볼 수 있습니다: `https://github.com/kintmin/jellytube-releases/releases/latest/download/whatsnew-mobile.txt`

앱 스토어에는 배포하지 않습니다.

`ort`·`bergamot`·`ipadic` 릴리스는 앱이 기능을 처음 쓸 때 스스로 받는 엔진과 사전입니다. 직접 받을 필요는 없습니다.

## 업데이트 소식 받기

새 버전이 나오면 메일로 알려 드립니다. **kintmin.ci@gmail.com** 으로 받고 싶은 쪽을 적어 보내 주세요.

- **모바일** — Android·iOS 앱
- **PC** — Windows·macOS 데스크톱 앱
- 둘 다 받으셔도 됩니다

그만 받으려면 같은 주소로 "해지" 라고 보내 주세요.

## 함께 싣는 제3자 구성요소

- 일본어 가사 읽는 법에 쓰는 형태소 사전은 IPADIC 에서 만들었습니다. 라이선스 전문 `ipadic-COPYING.txt` 를
  `ipadic` 릴리스에 함께 싣습니다.
- Android 의 가사 번역 엔진은 Mozilla 의 Firefox 번역 엔진([mozilla/translations](https://github.com/mozilla/translations),
  MPL 2.0)의 `inference` 를 커밋 `69c16b73f5e907466799d79e14b8df2241479c41` 에서 받아 빌드한 것입니다. MPL 2.0 인
  파일은 고치지 않았습니다. 번역 모델(MPL 2.0)은 Firefox 와 같은 Mozilla 서버에서 받습니다.
- 노래방 음정 엔진은 [ONNX Runtime](https://github.com/microsoft/onnxruntime)(MIT)을 축소 빌드한 것입니다.
