# Bugisa (부기사) AI 플러그인 — Claude · ChatGPT

부기사 부동산 솔루션을 쓰는 중개사무소의 관리자와 직원이 Claude·ChatGPT에서 우리 사무소의 매물, 고객(손님·물건지), 일정, 문의, 계약 만료 예정 매물을 대화로 찾아보고, 확인을 거쳐 일정을 등록·수정·삭제할 수 있게 해 주는 플러그인입니다. 결과는 연결한 계정이 솔루션 화면에서 볼 수 있는 범위와 같습니다. 부기사 오피스를 연결한 사무소는 정리한 글과 매물 카드를 오피스 대화방으로 보낼 수도 있고, 오피스에 메일 계정을 연결한 사용자는 확인한 메일을 본인 주소로 보낼 수도 있습니다. 보내기는 사용자가 요청하고 확인했을 때만 이루어집니다.

This plugin connects Claude and ChatGPT to the Bugisa real-estate office solution used by Korean brokerage offices. It lets office administrators and staff search listings, customers, schedules, inquiries and expiring contracts within their own account permissions, create, edit or delete schedules after confirming, and, for offices that use Bugisa Office, post a summary and listing cards to an office chat room, or send an email from the user's own office mailbox after a preview, only after the user explicitly asks and confirms.

## 구성
- `.mcp.json`: 부기사 원격 MCP 서버 `https://bugisa.com/mcp` (OAuth 로그인, API 키 없음)
- `skills/bugisa`: 도구 사용 방법과 저장·보내기 전 확인 규칙

## 연결 방법
1. 플러그인을 추가하고 Bugisa 커넥터의 「연결」을 누릅니다.
2. 사무소 홈페이지 주소를 입력하고, 그 사무소 솔루션의 내 아이디(관리자·직원)로 로그인한 뒤 「허용하고 연결」을 누릅니다.

자세한 안내: https://bugisa.com/ai-connect
개인정보 처리: https://bugisa.com/ai-connect-privacy

## 문의
주식회사 부기사 · bugisa@bugisa.com · 070-5236-4540

## 파일 구성 (Claude · ChatGPT/Codex)
도구는 모두 원격 서버(`https://bugisa.com/mcp`)에 있고, 두 폴더는 그 서버를 쓰도록 알려 주는 설정과 사용법(`skills/`)만 담습니다.

| 폴더 | 쓰는 곳 |
|---|---|
| `claude/` | Claude 디렉터리 (이 저장소의 `claude` 폴더로 제출) |
| `openai/` | ChatGPT·Codex (이 폴더를 ZIP으로 묶어 제출) |
