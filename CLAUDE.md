# CLAUDE.md — ur-update

공통 규칙은 상위 `devel/CLAUDE.md`를 따른다.

## 1. 한 줄 소개

ur 앱의 버전 파일(GitHub Pages)과 설치 파일(Releases)을 두는 **공개** 저장소.

- 저장소: https://github.com/urstory/ur-update (public)
- 버전 파일 주소: https://urstory.github.io/ur-update/v1/<앱>.json
- 코드는 없다. 업데이트 실행 파일의 소스는 이 저장소에 두지 않는다.

## 2. 이 저장소만의 규칙

- 공개 저장소다. 내부 문서, 실명, 키, 비공개 기획을 넣지 않는다. 설계는 `devel/docs/plans/2026-11-27-ur-update.md`에 있다.
- `v1/`의 파일 이름과 주소는 바꾸지 않는다. 이미 설치된 앱이 그 주소를 읽는다.
- `v1/*.json`은 서명된 파일이다. 손으로 고치지 않고 출시 도구로 만들어 서명과 함께 올린다. push하면 그때부터 사용자에게 업데이트가 나간다.
- 버전 파일은 설치 파일을 Release에 공개한 뒤에 push한다.
- `.github/workflows/`를 만들지 않는다.
