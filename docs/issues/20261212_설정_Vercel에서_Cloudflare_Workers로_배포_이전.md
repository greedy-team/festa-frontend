## 제목

🔧 [설정][배포] Vercel에서 Cloudflare Workers로 배포 이전

## 본문

## 🔍 현재 문제점

- 프론트 배포가 Vercel에 묶여 있다 (main은 Production, develop은 Preview)
- 2026-12-12 확인: 운영 도메인(every-festa.com, www.every-festa.com)이 Vercel에서 DEPLOYMENT_NOT_FOUND 404를 응답한다. 사용 중인 Vercel 계정에서 festa 프로젝트도 조회되지 않는다. 사이트가 내려가 있다
- 도메인의 네임서버는 이미 Cloudflare다. 다른 프로젝트(은샘교회, 새누리교회)는 이미 Cloudflare Workers로 이전해 운영 중이다

## 💡 해결 방안 / 제안 기능

- 프론트 배포를 Cloudflare Workers로 옮긴다. Next.js는 OpenNext Cloudflare 어댑터로 빌드한다
- Vercel이 처리하던 페이지 캐시, 재검증, 이미지 최적화를 Cloudflare 자원(R2, Durable Objects, D1, Images)으로 대신 세운다
- main은 운영 Worker, develop은 미리보기 Worker로 배포한다. 미리보기는 개발 API(dev-api)에 붙이고 검색 노출을 막는다
- Vercel 배포 환경에 의존하던 값(운영 여부 판별)을 배포 환경 구분 값으로 바꾼다. 분석 도구가 운영에서만 켜지고 미리보기는 검색에 노출되지 않는 현재 동작은 그대로 유지한다
- 앱 환경변수는 Vercel에서 GitHub Variables로 옮긴다

## 🔧 작업 내용

- [ ] OpenNext Cloudflare 어댑터와 wrangler 개발 의존성 추가
- [ ] Worker 설정과 캐시 구성 파일 추가 (R2, D1, 재검증 큐, 이미지)
- [ ] Vercel 환경 판별 코드 3곳을 배포 환경 구분 값으로 교체 (분석 활성화, 미리보기 noindex, 테스트)
- [ ] 배포 워크플로우의 Vercel 단계를 OpenNext 빌드와 배포로 교체 (main 운영, develop 미리보기)
- [ ] GitHub Secrets/Variables 등록, Vercel 시크릿 정리
- [ ] workers.dev 시험 배포로 크기, 페이지, 이미지, API 연결 확인
- [ ] 운영 도메인을 Worker로 전환하고 응답 확인
- [ ] AGENTS.md, README, version.yml의 Vercel 설명 갱신

## 👤 담당자

- 담당: 이름
