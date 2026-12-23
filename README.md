# claude-student-starter

AI 코딩 도구(**Claude Code · GitHub Copilot · OpenAI Codex**), **VS Code**, **GitHub**를 처음 쓰는 사람을 위한
**프로젝트 시작 템플릿**이다. 과제 보고서, 업무 문서, 자료 분석, 프로그램 만들기처럼 파일로 결과를 남기는 일에 두루 쓴다.
설치 안내 문서와, 세 AI 도구가 함께 쓰는 기본 설정(하네스)이 들어 있다.

## 시작하기
1. 위쪽 초록색 **Use this template** → **Create a new repository** → 이름을 정하고 **Private** 선택 → 생성
2. [docs/01-설치.md](docs/01-설치.md)를 따라 Git·VS Code·AI 도구를 설치한다.
3. [docs/04-GitHub-작업-흐름.md](docs/04-GitHub-작업-흐름.md)를 따라 내 레포를 컴퓨터로 가져온다(clone).
4. [프로젝트-개요.md](프로젝트-개요.md)에 무엇을, 왜, 언제까지 만드는지 적는다. AI가 일을 시작할 때 이 파일을 먼저 읽는다.
5. 받은 자료는 `input/`에 넣고, `work/`에서 작업하고, 완성본은 `output/`에 둔다.

## 폴더 쓰는 법
| 폴더 | 넣는 것 | 과제 보고서라면 | 업무라면 |
|------|---------|----------------|----------|
| `input/` | 받은 자료 원본. 고치지 않는다 | 과제 설명, 읽기 자료, 데이터 | 요청 메일, 지난 보고서, 엑셀 자료 |
| `work/` | 작업 중인 파일 | 초안, 분석 코드 | 초안, 회의 메모, 정리 표 |
| `output/` | 제출하거나 공유할 완성본 | 제출할 보고서 | 보낼 보고서, 발표 자료 |

프로젝트 하나에 레포 하나를 쓴다. 매주 나오는 과제나 작은 업무를 한 레포에 모으려면 `work/01-제목/`, `work/02-제목/`처럼 하위 폴더를 나눈다.

## 문서 읽는 순서
| 번호 | 문서 | 내용 |
|------|------|------|
| 01 | [설치](docs/01-설치.md) | Windows·Mac별 Git, GitHub, VS Code, Claude Code·Copilot·Codex 설치 |
| 02 | [채팅창과 VS Code의 차이](docs/02-채팅창과-VSCode-차이.md) | 웹 채팅창과 VS Code 속 AI가 할 수 있는 일 비교 |
| 03 | [VS Code에서 AI 쓰기](docs/03-VSCode-AI-사용법.md) | 채팅 창 열기, 파일 지정, 허락 창, plan 모드, 되돌리기 |
| 04 | [GitHub로 작업 관리](docs/04-GitHub-작업-흐름.md) | 템플릿 → clone → commit → push |
| 05 | [하네스·MCP·스킬](docs/05-하네스-MCP-스킬.md) | 뜻과 이 템플릿에 넣은 설정 설명 |
| 06 | [활용 예시와 주의](docs/06-활용-예시와-주의.md) | 보고서·업무 문서·자료 분석·코딩 예시, AI 사용 규정, 개인정보와 기밀 |

## 전체 구조
```
프로젝트-개요.md        목적·결과물·마감·조건 (가장 먼저 채운다)
input/                 받은 자료 원본
work/                  작업 중인 파일
output/                완성본
AI-사용기록.md          AI를 어디에 썼는지 적는 표
docs/                  안내 문서
AGENTS.md              세 AI 도구가 함께 읽는 공통 규칙 (규칙은 여기만 고친다)
CLAUDE.md              Claude Code용 — AGENTS.md를 불러온다
.agents/skills/        공통 스킬 원본 (Codex·Copilot)
.claude/settings.json  Claude Code 권한 설정 (허용·질문·금지)
.claude/skills/        스킬 복사본 (Claude Code)
.codex/config.toml     Codex 승인·격리 설정
.vscode/settings.json  VS Code·Copilot 설정
*.example              MCP 연결 예시 (이름에서 .example을 지우면 켜짐)
```

## 주의
- 수업과 직장마다 AI 허용 범위가 다르다. 과제는 강의계획서, 업무는 회사·기관의 규정을 먼저 확인한다.
- 회사 기밀이나 다른 사람의 개인정보가 든 파일은 허락 없이 이 폴더에 넣지 않는다.
- 요금제·설치 방법은 2026년 11월 기준이다. 각 회사가 바꿀 수 있으므로 공식 문서를 함께 확인한다.
