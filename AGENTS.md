# Codex 작업 지침 (프로젝트 로컬)

이 파일은 `c:\Users\user\agent-shcool` 프로젝트에서 Codex가 **매 작업마다 반드시 읽고** 따라야 하는 로컬 지침이다.

## 0) 필수 규칙

- 모든 작업 시작 시: **반드시 `AGENTS.md`를 먼저 읽고**, 지침에 맞춰 작업을 수행한다.
- 모든 작업 종료 시: **반드시 `AGENTS.md`의 “업데이트 로그”를 갱신**한다.
- 지침이 애매하거나 충돌한다고 판단되면: 작업을 멈추고, 충돌 지점을 짧게 적은 뒤 사용자에게 확인 질문 1개만 한다.

## 1) 작업 전 체크리스트

- 목표를 1문장으로 재정의한다.
- 변경 범위(파일/폴더)를 명확히 한다.
- 실행할 커맨드/테스트가 있으면 먼저 나열한다.
- 외부 네트워크/권한 상승이 필요할 가능성이 있으면 사전에 명시한다.

## 2) 작업 중 규칙

- 최소 변경 원칙: 필요한 만큼만 수정한다.
- 로컬 컨벤션 준수: 기존 코드 스타일/포맷/폴더 구조를 우선한다.
- 불필요한 리포맷 금지: 의미 없는 공백/정렬만 바꾸는 대규모 변경을 피한다.
- 문서/마크다운: 렌더링을 깨는 요소(줄끝 공백/CRLF 등)를 의도적으로 다룬다.
- 결과 검증: 가능하면 변경 후 최소 1개 검증(예: `Get-Content`, 테스트 실행, 스크립트 실행)을 수행한다.

## 3) 작업 후 규칙 (반드시 수행)

작업이 끝나면 아래 항목을 업데이트한다.

- “업데이트 로그”에 날짜(현지) + 요약 + 변경 파일 + 검증 여부를 1줄로 기록한다.
- 지침이 부족해서 시행착오가 있었으면: “운영 규칙” 섹션에 1~2줄 규칙을 추가한다.
- 다음에 반복될 패턴이면: “반복 작업 레시피”에 명령/절차를 추가한다.

## 4) 운영 규칙 (필요 시 계속 확장)

- PowerShell 인코딩 확인:
  - 터미널에서 한글이 깨져 보이면 `Get-Content -Encoding UTF8 <file>`로 확인한다. (파일 자체는 UTF-8이어도 기본 디코딩이 ANSI일 수 있음)

- 브라우저/앱 직접 조작 요청:
  - YouTube “재생해줘/열어줘”처럼 GUI 조작이 필요한 요청은 이 환경에서 직접 수행할 수 없을 수 있다.
  - 가능한 범위에서 검색 결과(제목/채널/게시일)와 링크를 제공하고, 사용자가 클릭해 재생하도록 안내한다.
  - 단, 사용자가 허용하면 `Start-Process chrome.exe "<url>"`로 브라우저를 직접 띄우는 방식은 가능할 수 있다. (GUI 실행)

- MCP/확장 설치 요청:
  - “OpenChrome MCP”처럼 명칭이 모호하면 설치 전에 정확한 식별자(공식 문서 링크, GitHub 레포, npm 패키지명)를 1개 요청한다.
  - 이 작업 환경에 MCP 클라이언트가 연결되어 있지 않으면, 설치만으로 “Codex가 브라우저를 조작”하는 목표가 달성되지 않을 수 있으니 먼저 제약을 설명한다.

- 마크다운 줄바꿈 정책:
  - “행 단위 줄바꿈이 항상 보장되어야 하는” 문서는 `<br>` 대신 **줄끝 공백 2칸(`␠␠`)**을 사용한다.
  - “줄끝 공백이 섞여서 관리가 어려운” 문서는 `<br>` 정책으로 전환할 수 있다.
  - 둘 중 무엇을 쓸지는 사용자 요청을 최우선으로 한다.

## 5) 반복 작업 레시피

- `spring_poem.md`처럼 “줄바꿈 정책”을 바꿀 때:
  - 정책 결정: `<br>` 또는 줄끝 공백 2칸 중 하나로 통일
  - 태그/공백 정리
  - `Get-Content <file>`로 육안 확인

## 6) 업데이트 로그 (최신이 위)

- 2026-03-19: Git 글로벌 `user.name`/`user.email`을 나중에 변경/삭제하는 방법 안내. 변경: `AGENTS.md`. 검증: N/A(설명).
- 2026-03-19: Git `user.name`/`user.email` 글로벌 설정 의미(다른 저장소 영향, 로컬 우선순위) 안내. 변경: `AGENTS.md`. 검증: N/A(설명).
- 2026-03-19: Git 원격 `origin` 추가. 변경: `AGENTS.md`. 검증: `git remote -v`.
- 2026-03-19: `git init` 실행으로 로컬 Git 저장소 초기화. 변경: `.git/`, `AGENTS.md`. 검증: `git status --porcelain`.
- 2026-03-19: 사용자 요청에 따라 `docs/` 폴더 내부 파일 전부 삭제(폴더는 유지). 변경: `AGENTS.md`. 검증: `Get-ChildItem docs`가 비어있음.
- 2026-03-19: `docs` 폴더 생성 후 문서 정리. 이동: `docs/spring_poem.md`, `docs/openchrome_mcp_summary.md`. 사본: `docs/AGENTS.md` (루트 `AGENTS.md`는 유지). 변경: `AGENTS.md`. 검증: `Get-ChildItem docs`.
- 2026-03-19: 문서 표현/표기 어색함 정리(OpenChrome 표기 통일, 중학생 문서 시점 정리). 변경: `AGENTS.md`, `openchrome_mcp_summary.md`. 검증: `Get-Content -Encoding UTF8 AGENTS.md`.
- 2026-03-19: MCP 설치/연동을 “요청만 하면 자동으로 되는지”에 대한 답변을 반영(절차/제약 강조). 변경: `AGENTS.md`. 검증: `Get-Content -Encoding UTF8 AGENTS.md`.
- 2026-03-19: `openchrome_mcp_summary.md`를 중학생도 이해하기 쉬운 버전으로 개정. 변경: `openchrome_mcp_summary.md`, `AGENTS.md`. 검증: `Get-Content -Encoding UTF8 openchrome_mcp_summary.md`.
- 2026-03-19: “OpenChrome MCP” 작동/구성/제어 조건 요약 문서 추가. 변경: `openchrome_mcp_summary.md`, `AGENTS.md`. 검증: `Get-Content -Encoding UTF8 openchrome_mcp_summary.md`.
- 2026-03-19: Chrome을 `Start-Process chrome.exe`로 실행해 YouTube 영상(윤하 - 염라 M/V) 재생 링크를 열고, MCP/확장 설치 요청 처리 규칙 보강. 변경: `AGENTS.md`. 검증: `Get-Content -Encoding UTF8 AGENTS.md`.
- 2026-03-19: GUI(브라우저) 직접 조작 한계 시 링크 안내 규칙 추가. 변경: `AGENTS.md`. 검증: 규칙 반영 확인.
- 2026-03-19: 터미널 한글 깨짐 방지를 위해 PowerShell UTF-8 확인 규칙 추가. 변경: `AGENTS.md`. 검증: `Get-Content -Encoding UTF8 AGENTS.md`.
- 2026-03-19: 프로젝트 로컬 작업 지침 파일 `AGENTS.md` 추가. 변경: `AGENTS.md`. 검증: 파일 생성 확인(도구 적용).
