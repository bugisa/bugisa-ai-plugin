# 부기사 (Bugisa) plugin for Claude

부기사 부동산 솔루션을 쓰는 중개사무소가 Claude에서 우리 사무소의 매물, 고객(손님·물건지), 일정, 문의, 계약 만료 예정 매물을 대화로 찾아볼 수 있게 해 주는 플러그인입니다. 부기사 오피스를 연결한 사무소는 정리한 글과 매물 카드를 오피스 대화방으로 보낼 수도 있습니다. 보내기는 사용자가 요청하고 확인했을 때만 이루어집니다.

This plugin connects Claude to the Bugisa real-estate office solution used by Korean brokerage offices. It lets an office administrator search listings, customers, schedules, inquiries and expiring contracts in conversation, and, for offices that use Bugisa Office, post a summary and listing cards to an office chat room after the user explicitly asks and confirms.

## 구성
- `.mcp.json`: 부기사 원격 MCP 서버 `https://bugisa.com/mcp` (OAuth 로그인, API 키 없음)
- `skills/bugisa`: 도구 사용 방법과 보내기 전 확인 규칙

## 연결 방법
1. 플러그인을 추가하고 부기사 커넥터의 「연결」을 누릅니다.
2. 사무소 홈페이지 주소를 입력하고, 그 사무소 솔루션의 관리자로 로그인한 뒤 「허용하고 연결」을 누릅니다.

자세한 안내: https://bugisa.com/ai-connect
개인정보 처리: https://bugisa.com/ai-connect-privacy

## 문의
주식회사 부기사 · bugisa@bugisa.com · 070-5236-4540

## 파일 구성 (Claude · ChatGPT/Codex 공용)
같은 저장소를 두 곳에 씁니다. 도구는 모두 원격 서버(`https://bugisa.com/mcp`)에 있고, 사용법(`skills/`)도 함께 씁니다.

| 파일 | 쓰는 곳 |
|---|---|
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude (이 저장소로 제출) |
| `plugin.json`, `mcp.json`, `assets/` | ChatGPT·Codex (ZIP으로 제출) |
| `skills/`, `README.md`, `LICENSE` | 둘 다 |
