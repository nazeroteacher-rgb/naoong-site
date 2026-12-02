# 나옹쌤 개인 웹사이트

## 파일
- index.html : 메인 페이지 (맨 아래 CONFIG만 고치면 됨)
- 404.html   : 없는 주소로 들어왔을 때 보이는 페이지
- robots.txt : 검색엔진 수집 허용

## 수정하는 법
GitHub 저장소에서 index.html 열기 → 연필(Edit) → CONFIG 수정 → Commit changes
→ 1~2분 뒤 Cloudflare가 자동으로 다시 배포함
→ 5분이 지나도 사이트가 안 바뀌면: Cloudflare 대시보드 > Workers & Pages > naoong-site > Deployments에서 빌드 기록 확인

## Cloudflare Pages 설정값
- Framework preset: None
- Build command: (비워 둠)
- Build output directory: /
