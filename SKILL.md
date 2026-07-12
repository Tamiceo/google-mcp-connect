---
name: google-mcp-connect
description: Google 계정(Gmail·Calendar·Drive·Docs·Sheets·Slides)을 Claude Code에 로컬 MCP로 연결한다. "Gmail 연동", "구글 캘린더 붙여줘", "Drive MCP", "구글 계정 연결", "Google MCP 설치", "지메일 클로드에 연결" 같은 요청에 트리거. OAuth Client 발급부터 .mcp.json 등록·재시작까지 끝까지 따라가는 절차 스킬.
---

# Google 도구 Claude Code에 연결하기

Google 계정 하나를 Claude Code에 붙여 Gmail·Calendar·Drive·Docs·Sheets·Slides를 도구로 쓰게 만드는 절차.

## 구성

MCP 서버 2개로 6개 서비스를 덮는다.

| 서버 | 패키지 | 커버 |
|------|--------|------|
| `gdrive` | `@piotr-agier/google-drive-mcp` | Drive · Docs · Sheets · Slides · Calendar |
| `gmail` | `@gongrzhe/server-gmail-autoauth-mcp` | Gmail |

> claude.ai 내장 커넥터는 Anthropic 계정당 Google 1개만 물리고 "계정 추가"가 없다. 로컬 MCP가 표준 경로다.

## 시작 전 확인

사용자에게 묻는다.

1. **연결할 Google 계정 주소** — OAuth 동의 화면에서 이 계정을 골라야 한다. 가장 흔한 사고 지점.
2. **슬러그** (선택) — 계정 여러 개를 구분해 부를 짧은 이름. 하나만 붙일 거면 `gdrive` / `gmail` 그대로 간다. 아래 `<slug>`가 나오면 이름에 붙일 접미사(`gdrive-mfl` 등)라고 보면 된다.
3. **해당 도메인의 Workspace 관리자인지** — 관리자면 OAuth User Type을 Internal, 아니면 External + Test users에 본인 등록.

---

## 0단계 — keys.env에 섹션 준비

키를 `~/.allroundplay/keys.env` 로 중앙 관리하는 환경이면, 발급 전에 빈 섹션부터 잡아둔다. (해당 파일을 안 쓰면 이 단계는 건너뛴다.)

```env
# ─────────────────────────────────────────────
# <NAME> / <email> Google 계정 키
# ─────────────────────────────────────────────
# Google OAuth (GCP project: <project-id>) — https://console.cloud.google.com/apis/credentials
# 사용처:
#   - gdrive<-slug> MCP 서버 (.mcp.json — Drive/Docs/Sheets/Slides/Calendar)
#   - gmail<-slug> MCP 서버 (.mcp.json — Gmail)
# 메모: Desktop app 타입. credential JSON은 ~/.config/claude-google/gcp-oauth.keys.json (YYYY-MM-DD)
<NAME>_GOOGLE_CLIENT_ID=
<NAME>_GOOGLE_CLIENT_SECRET=
```

2단계에서 JSON을 받으면 그 안의 `client_id` / `client_secret` 값을 이 빈칸에 채운다.

**refresh token은 keys.env에 적지 않는다.** 각 MCP 서버가 자기 credential 파일에 알아서 저장한다.

## 1단계 — Google Cloud Console에서 OAuth Client 발급

Claude가 대신 못 한다. 사용자에게 단계별로 안내하고 완료를 기다린다.

1. **연결할 계정으로** [console.cloud.google.com](https://console.cloud.google.com) 로그인 (다른 계정으로 로그인돼 있으면 사고 난다)
2. **새 프로젝트 생성** — 이름은 아무거나 (`claude-mcp` 권장)
3. **API 3개 활성화**: Gmail API, Google Calendar API, Google Drive API
4. **OAuth 동의 화면** 설정
   - User Type: Workspace 관리자면 Internal, 아니면 External → **Test users에 본인 계정 추가**
   - 앱 이름·지원 이메일 입력
5. **스코프(범위 / 데이터 액세스) 3개만** 추가
   - `.../auth/drive`
   - `.../auth/gmail.modify`
   - `.../auth/calendar`
   - 나머지는 체크하지 않는다
6. **사용자 인증 정보 → OAuth 클라이언트 ID 만들기**
   - 애플리케이션 유형: **데스크톱 앱** (Web app 아님 — 틀리면 인증이 안 돌아온다)
   - 생성 후 **JSON 다운로드**

## 2단계 — 키 파일 배치

```bash
mkdir -p ~/.config/claude-google
mv ~/Downloads/client_secret_*.json ~/.config/claude-google/gcp-oauth.keys.json
chmod 600 ~/.config/claude-google/gcp-oauth.keys.json
```

## 3단계 — Drive 쪽 인증 (Drive·Docs·Sheets·Slides·Calendar)

```bash
GOOGLE_DRIVE_OAUTH_CREDENTIALS=~/.config/claude-google/gcp-oauth.keys.json \
  npx -y @piotr-agier/google-drive-mcp auth
```

브라우저가 뜬다. **1단계에서 정한 그 계정으로 로그인**할 것을 사용자에게 다시 환기한다. "확인되지 않은 앱" 경고가 뜨면 → 고급 → 안전하지 않음(이동).

토큰 저장 위치: `~/.config/google-drive-mcp/tokens.json`

## 4단계 — Gmail 인증

이 패키지는 키 파일 경로가 하드코딩(`~/.gmail-mcp/gcp-oauth.keys.json`)이라 복사가 먼저다.

```bash
mkdir -p ~/.gmail-mcp
cp ~/.config/claude-google/gcp-oauth.keys.json ~/.gmail-mcp/gcp-oauth.keys.json
chmod 600 ~/.gmail-mcp/gcp-oauth.keys.json
npx -y @gongrzhe/server-gmail-autoauth-mcp auth
```

브라우저 → 같은 계정 로그인 → 동의. 토큰 저장 위치: `~/.gmail-mcp/credentials.json`

## 5단계 — MCP 서버 등록

`~/.mcp.json`의 `mcpServers`에 두 개를 넣는다 (파일이 없으면 만든다). 경로는 **절대경로**로 — `~`는 안 먹는다. `<HOME>`은 실제 홈 경로로 치환.

```json
{
  "mcpServers": {
    "gdrive": {
      "command": "npx",
      "args": ["-y", "@piotr-agier/google-drive-mcp"],
      "env": {
        "GOOGLE_DRIVE_OAUTH_CREDENTIALS": "<HOME>/.config/claude-google/gcp-oauth.keys.json"
      }
    },
    "gmail": {
      "command": "npx",
      "args": ["-y", "@gongrzhe/server-gmail-autoauth-mcp"]
    }
  }
}
```

## 6단계 — 재시작하고 확인

MCP 서버는 새 세션에서 로드된다.

> Claude Code 종료 → 재실행 → `/mcp` 로 `gdrive`, `gmail`이 connected인지 확인 → "최근 메일 1개 읽어줘"로 가벼운 테스트

---

## 알려진 한계

- **계정 하나만.** 두 패키지 모두 토큰 경로가 고정이라 같은 패키지로 두 번째 Google 계정은 못 붙인다. 여러 계정이 필요하면 계정별로 다른 패키지를 찾아야 한다.
- **6개월 미사용 시 refresh token 만료.** 끊기면 3·4단계 `auth` 명령만 다시 실행하면 된다.
- **Gmail 패키지가 `gmail.settings.basic` 스코프도 요청**한다. 동의 화면에서 그냥 허용하면 통과. 라벨 조작에서 문제 생기면 그 스코프를 동의 화면에 추가한다.
- **가장 큰 사고: OAuth 동의 때 다른 계정 선택.** 매 인증 단계마다 계정을 짚어준다.

## 진행 가시화

단계가 기니 TodoWrite로 6단계를 띄우고 완료마다 갱신한다.
