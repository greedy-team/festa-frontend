## 제목

❗ [버그][배포] 릴리스 PR에서 RELEASE CHANGELOG가 시작되지 않음

## 본문

## 🔍 현재 문제점

- 2026-12-13부터 develop→main 릴리스 PR(#275, #276, #281)을 열면 RELEASE CHANGELOG 실행이 startup_failure로 끝난다. job이 하나도 돌지 않아 버전·CHANGELOG·README 준비 PR이 만들어지지 않고 PR 제목도 바뀌지 않는다. 마지막 성공은 2026-09-20
- 그 결과 릴리스 머지 push에 version.yml 변경이 없어서, 안전망인 PROJECT-VERSION-CONTROL이 main에 버전 커밋을 직접 push하려다 보호 규칙(GH013)에 막혀 실패한다
- 워크플로우는 pull_request_target 트리거를 쓴다. 같은 워크플로우를 쓰는 교회 레포는 "공개 저장소의 pull_request_target 기본 차단(2026-12-02~)" 때문에 pull_request로 바꿔 두었다. festa-frontend도 공개 저장소이고 실패 시작 시점이 맞는다

## 💡 해결 방안 / 제안 기능

- RELEASE CHANGELOG의 트리거를 pull_request로 바꾼다. 같은 저장소의 develop 브랜치에서 온 PR만 처리하도록 job 조건에 head 저장소 검사를 더한다
- 수정 후 릴리스 PR을 열어 준비 PR 생성·병합과 릴리스 자동 머지까지 실제로 도는지 확인한다

## 🔧 작업 내용

- [ ] RELEASE CHANGELOG 트리거를 pull_request로 변경
- [ ] 포크 PR이 실행하지 못하도록 job 조건 보강
- [ ] AGENTS.md의 pull_request_target 설명 갱신
- [ ] 릴리스 PR로 동작 확인

## 👤 담당자

- 담당: 이름
