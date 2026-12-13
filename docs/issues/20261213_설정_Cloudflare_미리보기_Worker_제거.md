## 제목

🔧 [설정][배포] Cloudflare 미리보기 Worker 제거

## 본문

## 🔍 현재 문제점

- Vercel 때의 미리보기 배포를 Cloudflare로 옮기면서(#271) develop 푸시마다 미리보기 Worker(festa-frontend-preview)를 배포하고 있다
- 개발 API는 프론트를 로컬에서 테스트할 때 쓰는 서버이고, 미리보기 주소를 CORS에서 허용하지 않아 미리보기에서는 데이터가 뜨지 않는다. 쓰는 사람이 없다
- 미리보기를 위해 Worker, R2, D1, wrangler의 env.preview, GitHub preview 환경, develop 배포 경로를 유지해야 한다

## 💡 해결 방안 / 제안 기능

- 미리보기 배포를 없애고 main 푸시 때 운영 Worker만 배포한다
- wrangler 설정의 env.preview와 배포 워크플로우의 미리보기 분기를 제거한다
- Cloudflare의 미리보기 Worker·R2·D1과 GitHub preview 환경을 삭제한다
- 관련 문서(AGENTS.md, TEAM-CONVENTIONS.md)를 갱신한다

## 🔧 작업 내용

- [ ] wrangler.jsonc에서 env.preview 제거
- [ ] 배포 워크플로우를 main 푸시 때 운영 배포만 하도록 단순화
- [ ] 문서의 미리보기 설명 정리
- [ ] 머지 후 Cloudflare 미리보기 리소스와 GitHub preview 환경 삭제

## 👤 담당자

- 담당: 이름
