# google-mcp-connect

Claude Code에 Google 계정(Gmail · Calendar · Drive · Docs · Sheets · Slides)을 붙이는 **Claude Code 스킬**입니다.

클로드에게 "구글 계정 연결해줘" 라고 말하면, 이 스킬이 OAuth Client 발급부터 인증 · `.mcp.json` 등록 · 재시작 확인까지 끝까지 태워줍니다.

## 설치

```bash
mkdir -p ~/.claude/skills/google-mcp-connect
curl -o ~/.claude/skills/google-mcp-connect/SKILL.md \
  https://raw.githubusercontent.com/Tamiceo/google-mcp-connect/main/SKILL.md
```

Claude Code를 재시작하면 끝.

## 사용

Claude Code에서 그냥 이렇게 말하면 됩니다.

> 구글 계정 연결해줘

Google Cloud Console 작업(로그인 · OAuth 발급)은 사람 손이 필요해서 클로드가 단계별로 안내하고, 나머지(인증 실행 · 설정 파일 등록)는 클로드가 처리합니다.

## 무엇이 붙나

MCP 서버 2개로 6개 서비스를 덮습니다.

| 서버 | 패키지 | 커버 |
|------|--------|------|
| `gdrive` | `@piotr-agier/google-drive-mcp` | Drive · Docs · Sheets · Slides · Calendar |
| `gmail` | `@gongrzhe/server-gmail-autoauth-mcp` | Gmail |

## 알아둘 것

- **계정 하나만** 붙습니다. 두 패키지 모두 토큰 저장 경로가 고정이라 같은 패키지로 두 번째 Google 계정은 못 물립니다.
- **6개월 미사용 시 토큰 만료.** 끊기면 `auth` 명령만 다시 돌리면 됩니다 (스킬에 적혀 있습니다).
- 가장 흔한 사고는 **OAuth 동의 화면에서 다른 계정을 고르는 것**입니다. 스킬이 매 단계 짚어줍니다.
