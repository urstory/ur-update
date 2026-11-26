# ur-update

ur 앱의 업데이트 정보와 설치 파일을 두는 저장소입니다.

지금은 준비 중이라 버전 파일과 설치 파일이 아직 없습니다. 아래는 앞으로 이렇게 작동한다는 설명입니다.

ur 앱은 시작할 때 이 저장소의 버전 파일을 읽어 새 버전이 있는지 확인합니다. 새 버전이 있으면 앱 안에서 알려 주고, 사용자가 [업데이트]를 눌렀을 때만 설치 파일을 받아 설치합니다.

## 들어 있는 것

| 위치 | 내용 |
|---|---|
| `v1/<앱>.json` | 앱별 버전 파일. 최신 버전 번호, 설치 파일 주소, 파일 크기, sha256 |
| `v1/<앱>.json.sig` | 버전 파일의 서명. 앱은 서명이 맞을 때만 업데이트합니다 |
| [Releases](https://github.com/urstory/ur-update/releases) | 설치 파일. 태그는 `<앱>-v<버전>` |

버전 파일은 `https://urstory.github.io/ur-update/v1/<앱>.json` 주소로 읽습니다.

## 직접 내려받기

[Releases](https://github.com/urstory/ur-update/releases)에서 앱 이름이 붙은 최신 태그를 고릅니다.

| 운영체제 | 파일 |
|---|---|
| Windows 설치형 | `<앱>-<버전>-win-x64-setup.exe` |
| Windows 무설치 | `<앱>-<버전>-win-x64-portable.zip` |
| macOS | `<앱>-<버전>-mac-universal.dmg` |

아직 코드 서명 전이라 처음 실행할 때 경고가 나옵니다. Windows는 "Windows의 PC 보호" 창에서 `추가 정보` → `실행`을 누릅니다. macOS는 앱을 우클릭해 `열기`를 누릅니다.

## 업데이트 확인 끄기

각 앱의 설정에서 "새 버전 확인"을 끄면 앱이 이 저장소를 읽지 않습니다.

© 2026 Carami, ToTo, Esther
