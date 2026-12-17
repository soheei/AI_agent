# Claude Code 세팅 정리본 (보안 등급 + 내 PC 현황 + 새 PC 설치)

가이드 기준일: 2026-10-05 / 내 PC 현황 기준일: 2026-12-17

이 문서는 세 가지를 합쳤습니다.

1. 세팅 가이드 (섹션 0~7): 도구별 보안 등급, 필수 기본기, 슬래시 커맨드, 전달용 프롬프트
2. 내 PC 현황 (섹션 8~11): 실제로 설치된 플러그인·스킬·MCP, 중복 정리 기록
3. 새 PC 설치 (섹션 12): 같은 폴더의 `install-claude-setup.ps1`로 한 번에 설치

같은 폴더의 파일: `Claude-Code-세팅-정리본.md`(이 문서), `install-claude-setup.ps1`(설치 스크립트), `personal-skills-20261217.zip`(개인 스킬 42개 백업)

---

## 0. 먼저 읽기

### 이 문서의 한계

- 각 저장소의 실제 코드를 열어보고 검증한 것이 **아닙니다**. 등급은 "구조적 위험"(실행 권한, 네트워크 통신, 훅 설치, 출처 신뢰도, 안전장치 우회 유도 여부)으로 매긴 **추정**입니다.
- 원문의 성능 수치("토큰 절반", "월 15억 토큰 무료", "100% 정확")는 홍보 문구이고 확인하지 못했습니다.
- 슬래시 커맨드 108개는 자료 기준이며, 버전마다 바뀌므로 공식 문서와 `/help`로 재확인하세요.
- 섹션 8~11은 2026-12-17에 이 PC의 `claude plugin list`, `claude mcp list`, `~/.claude/skills`, `~/.agents/skills`, `settings.json`을 읽어 만든 현황입니다. 플러그인은 `hooks.json`, `.mcp.json`, 스크립트 목록까지만 열어봤고 코드를 전부 읽지는 않았습니다. 개인 스킬은 폴더 이름만 보고 분류했습니다.

### 등급 기준

| 등급 | 의미 | 설치 원칙 |
| --- | --- | --- |
| 🟢 1등급 | 텍스트 지침 위주, 공식 또는 평판 확인 가능 | 설치 전 SKILL.md만 훑어보고 설치 |
| 🟡 2등급 | 스크립트·훅이 들어있을 수 있으나 평판 있음 | 포함된 스크립트 내용 읽고 설치 |
| 🟠 3등급 | 출처 미확인, 강한 권한, 외부 통신, 자동 실행 훅 | 격리된 연습 프로젝트에서만, 개별 승인 |
| 🔴 4등급 | 코드·프롬프트 외부 유출 가능, 또는 안전장치 우회를 유도 | **설치 비권장** |

---

## 1. 한눈에 보기

| 등급 | 도구 | 출처 | 용도 | 등급 근거 |
| --- | --- | --- | --- | --- |
| 🟢 | skill-creator | anthropics/skills | 대화로 내 스킬 만들기 | Anthropic 공식 저장소 |
| 🟢 | handoff | mattpocock/skills | 세션 넘길 때 요약 인계 | 텍스트 지침 위주로 추정 |
| 🟢 | grill-me | mattpocock/skills | 코딩 전 질문으로 가정 점검 | 텍스트 지침 위주로 추정 |
| 🟢 | karpathy-guidelines | forrestchang/andrej-karpathy-skills | 과설계·멋대로 추측 방지 규칙 | 지침 문서 성격으로 추정 |
| 🟡 | superpowers | obra/superpowers | 기획·디버깅·테스트·리뷰 워크플로 | 널리 쓰이나 규모가 크고 세션 시작 훅 포함 가능 |
| 🟡 | agent-skills (24개) | addyosmani/agent-skills | /spec → /ship 단계별 흐름 | 저자 신원 확인 가능, 스크립트 포함 여부는 미확인 |
| 🟡 | ui-ux-pro-max | nextlevelbuilder | 색·폰트·디자인 자동 선택 | 보조 스크립트 포함 가능성, 내용 미확인 |
| 🟡 | caveman | juliusbrussee/caveman | 설명 줄여 토큰 절약 | 위험보다는 **품질 부작용**(설명 생략) 때문 |
| 🟠 | ponytail | DietrichGebert/ponytail (claudeskills.info 경유) | 출력 최소화 플러그인 | 개인 마켓플레이스 + 비공식 사이트 안내 |
| 🟠 | graphify | PyPI `graphifyy` | 코드베이스를 지식 그래프로 | 철자 함정 이름 + 자동 갱신 훅 |
| 🟠 | archify (원저자 저장소 직접) | tt-a1i/archify | 구조도 HTML 생성 | 본체는 MIT 오픈소스이나 설치 경로가 위험(아래 🔴 참고) |
| 🟠 | code-review-skill | awesome-skills/code-review-skill | 20+ 언어 코드 리뷰 | 출처·내용 모두 미확인 |
| 🟠 | playwright-skill | lackeyjb/playwright-skill | 브라우저 자동 테스트 | 임의 코드 실행 + 로그인된 브라우저 세션 접근 가능 |
| 🟠 | context-mode | mksglu/context-mode | 컨텍스트 정리·세션 복구 | 내용을 잘 모르며 도구 출력을 가로채는 구조일 수 있어 보수적으로 분류 |
| 🔴 | OmniRoute | diegosouzapw/OmniRoute | 무료 모델 350개 연결 | 아래 상세 |
| 🔴 | reborn-archify 설치기 | `npx --yes reborn-archify` | Archify 설치 대행 | 아래 상세 |

---

## 2. 🔴 4등급 상세 (설치 비권장)

### 2-1. OmniRoute

원문 방식은 로컬 프록시를 띄우고 `ANTHROPIC_BASE_URL`을 `localhost:20128`로 바꿔서 Claude Code의 모든 요청을 그쪽으로 보내는 구조입니다.

- **코드와 프롬프트가 제3자 무료 제공자로 흘러갑니다.** 요청이 "다음 무료 모델"로 자동 분산되므로 어느 제공자가 내 소스코드, 에러 로그, 환경변수 내용을 받는지 통제할 수 없습니다. 무료 제공자는 입력을 학습·로깅에 쓸 수 있습니다.
- 회사·연구실·ETRI 같은 **외부 반출이 제한된 코드에는 사실상 사용 불가**입니다.
- Claude가 아닌 모델이 답하므로 도구 호출 형식이 달라 오동작하거나, 파일 수정을 잘못할 수 있습니다.
- `npm install -g`로 전역 설치되는 프록시이고, 켜져 있는 동안 내 모든 대화가 통과합니다.
- "사실상 무제한"은 확인 불가한 주장입니다. 무료 한도는 보통 제공자가 언제든 바꿉니다.

### 2-2. reborn-archify 설치기 (`npx --yes reborn-archify`)

- **`npx --yes`는 내려받은 패키지를 확인 없이 바로 실행**합니다. 제3자 래퍼가 원저자 설치기를 한 번 더 감싸므로 신뢰 대상이 한 단계 늘어납니다.
- 안내문이 "클로드가 실행을 거부하면 `!`를 붙여 클로드를 거치지 않고 돌리라"고 합니다. 안전장치가 막았을 때 **우회하라는 안내**는 그 자체로 위험 신호입니다. 안내문은 "클로드의 판단 자체는 옳다"고 인정하면서도 우회법을 알려주고 있습니다.
- 악의적이라는 증거를 찾은 것은 아닙니다. 다만 위 두 이유로 이 경로는 쓰지 않는 것이 맞습니다.
- 대안: Archify가 필요하면 `github.com/tt-a1i/archify` 저장소를 직접 열어 SKILL.md와 스크립트를 읽은 뒤, 프로젝트 폴더 `.claude/skills/archify`에 **복사**하는 방식(🟠)이 낫습니다.

---

## 3. 필수 세팅 (도구가 아니라 기본기)

스킬을 설치하기 전에 이 5가지가 먼저입니다. 효과 대비 위험이 가장 낮습니다.

| # | 항목 | 하는 일 | 방법 |
| --- | --- | --- | --- |
| 1 | CLAUDE.md | 프로젝트 맥락을 매번 다시 설명하지 않게 함 | 프로젝트 폴더에서 `/init` |
| 2 | 민감 파일 읽기 차단 | `.env`, 키, 인증서를 모델이 읽지 못하게 함 | `/permissions` 또는 settings.json의 deny 규칙 |
| 3 | 플랜 모드 습관 | 큰 수정 전에 계획부터 확인 | `/plan 작업설명` |
| 4 | 컨텍스트 관리 | 길어지면 품질 하락 방지 | `/context`로 확인 → `/compact` |
| 5 | 되돌리기 장치 | 잘못 고쳤을 때 복구 | git 브랜치 작업 + `/rewind` |

추가로 권장:

- `/security-review`: 현재 브랜치 변경분의 보안 취약점 점검(내장)
- `/sandbox`: 샌드박스 모드로 명령 실행 범위 제한
- `/fewer-permission-prompts`: 읽기 전용 명령만 허용 목록에 올려 팝업 줄이기

settings.json deny 규칙 예시(스키마는 버전에 따라 바뀔 수 있으니 공식 문서로 재확인):

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  }
}
```

---

## 4. 부수적인 것들 (필요할 때만)

| 목적 | 후보 | 등급 | 메모 |
| --- | --- | --- | --- |
| 세션 인계 | handoff | 🟢 | 긴 작업을 다음 날 이어갈 때 |
| 요구사항 점검 | grill-me | 🟢 | 코딩 전에 빈 구멍 찾기 |
| 코딩 규율 | karpathy-guidelines | 🟢 | 과설계 억제 |
| 스킬 직접 제작 | skill-creator | 🟢 | 반복 업무를 스킬로 |
| 체계적 워크플로 | superpowers 또는 agent-skills | 🟡 | 둘 중 하나만 (아래 비교) |
| 프론트 디자인 | ui-ux-pro-max | 🟡 | UI 작업할 때만 |
| 코드 구조 시각화 | archify | 🟠 | 설치 경로 주의 |
| 브라우저 테스트 | playwright-skill | 🟠 | 개발 서버 대상으로만 |
| 대형 저장소 탐색 | graphify | 🟠 | 파일 수십 개 이상일 때만 |
| 토큰 절약 | ponytail / caveman | 🟠 / 🟡 | 아래 비교 참고 |
| 컨텍스트 정리 | context-mode | 🟠 | 내용 미확인, 내장 `/compact`로 먼저 해결 |

---

## 5. 대안 비교와 추천

### 5-1. 토큰 절약

| 방법 | 장점 | 단점 | 등급 |
| --- | --- | --- | --- |
| 내장 `/context` + `/compact` + `/clear` | 외부 코드 없음, 공식 지원, 위험 0 | 직접 습관을 들여야 함 | 내장 |
| caveman | 설치 간단, 텍스트 기반 | 설명이 줄어 **변경 이유를 못 알아봄**, 학습·리뷰에 불리 | 🟡 |
| ponytail | 코드를 짧게 강제 | 비공식 경로 설치, "정확도 그대로"는 미검증, 설명도 짧아짐 | 🟠 |
| OmniRoute | (원문 기준) 비용 0 | 코드 외부 유출, 품질 불안정 | 🔴 |

**추천: 내장 기능 먼저.** 코드 변경의 이유를 이해하며 진행하는 작업이라면 설명을 깎는 caveman·ponytail은 맞지 않습니다. 정말 필요하면 caveman을 특정 작업에서만 켜는 정도가 무난합니다.

### 5-2. 개발 워크플로

| 방법 | 장점 | 단점 | 등급 |
| --- | --- | --- | --- |
| superpowers | 기획·디버깅·테스트·리뷰까지 폭넓음, 사용자 많음 | 무겁고 토큰 소모 큼, 세션 시작 시 자동 주입 | 🟡 |
| agent-skills (Addy Osmani) | `/spec→/plan→/build→/test→/review→/ship` 흐름이 명확 | 24개라 과함, 스크립트 내용 미확인 | 🟡 |
| 내장 `/plan` + `/code-review` + `/security-review` | 설치 없음 | 단계 연결은 직접 | 내장 |

**추천: 내장 3종으로 시작 → 부족하면 agent-skills 또는 superpowers 중 하나만.** 둘을 같이 쓰면 지침이 충돌할 수 있습니다.

### 5-3. 코드베이스 파악

| 방법 | 장점 | 단점 | 등급 |
| --- | --- | --- | --- |
| `/init`으로 CLAUDE.md | 가장 가볍고 안전 | 대형 저장소엔 얕음 | 내장 |
| graphify | 큰 저장소에서 반복 탐색 비용 감소(주장) | 철자 함정 패키지, 자동 훅 | 🟠 |
| archify (직접 복사) | 사람이 볼 구조도 HTML 생성 | 구조도 정확도는 사람이 검증해야 함 | 🟠 |

**추천: `/init` + 필요할 때 archify를 원저자 저장소에서 직접 받아 읽고 사용.**

### 5-4. 브라우저 테스트

| 방법 | 장점 | 단점 | 등급 |
| --- | --- | --- | --- |
| playwright-skill | 자동 UI 테스트 | 임의 스크립트 실행, 로그인된 세션·내부망 접근 가능 | 🟠 |
| `/chrome` (Claude in Chrome 내장) | 공식 경로 | 설정 필요 | 내장 |
| 수동 테스트 | 위험 없음 | 느림 | - |

**추천: 개발용 localhost 대상으로만 playwright-skill, 로그인 정보가 든 브라우저 프로필은 쓰지 않기.**

---

## 6. 슬래시 커맨드 치트시트 (자료 기준 108개)

### 🚀 시작 & 프로젝트 세팅

| 커맨드 | 기능 |
| --- | --- |
| `/init` | CLAUDE.md 자동 생성 |
| `/memory` | CLAUDE.md 편집, 자동 메모리 켜기·끄기 |
| `/import [codex/gemini/cursor]` | 다른 도구 설정 가져오기 |
| `/add-dir <경로>` | 세션에 접근 폴더 추가 |
| `/cd <경로>` | 대화 유지, 작업 폴더만 이동 |
| `/login`, `/logout` | 로그인, 로그아웃 |
| `/doctor` (`/checkup`) | 설치·설정 점검 |
| `/status` | 버전·모델·계정 상태 |
| `/help` | 도움말 |
| `/powerup` | 인터랙티브 기능 학습 |
| `/release-notes` | 변경 로그 |

### 🔐 권한 & 설정

| 커맨드 | 기능 |
| --- | --- |
| `/config` (`/settings`) | 설정 화면 |
| `/permissions` (`/allowed-tools`) | 도구 허용·확인·거부 규칙 |
| `/fewer-permission-prompts` | 읽기 전용 명령 허용으로 팝업 감소 |
| `/auto-mode-setup` | 오토 모드 설정 초안 |
| `/update-config` | 말로 settings.json 수정 |
| `/hooks` | 훅 설정 보기 |
| `/sandbox` | 샌드박스 모드 |
| `/privacy-settings` | 개인정보 설정 |
| `/keybindings` | 단축키 설정 |
| `/terminal-setup` | Shift+Enter 등 터미널 설정 |

### 🖥️ 화면 & 입력

| 커맨드 | 기능 |
| --- | --- |
| `/theme`, `/color` | 테마, 프롬프트 바 색 |
| `/statusline` | 하단 상태줄 |
| `/output-style` | 출력 스타일 |
| `/tui` | 터미널 렌더러 |
| `/focus`, `/scroll-speed` | 포커스 뷰, 스크롤 속도 (fullscreen 전용) |
| `/voice` | 음성 받아쓰기 |
| `/copy [N]` | 마지막 답변 복사 |
| `/export` | 대화 내보내기 |

### 🧠 모델 & 컨텍스트

| 커맨드 | 기능 |
| --- | --- |
| `/model` | 모델 변경 |
| `/effort` | 추론 강도 (low~max, auto) |
| `/fast` | 패스트 모드 |
| `/advisor` | 중요한 순간 두 번째 모델 조언 |
| `/plan` | 플랜 모드 |
| `/goal` | 조건 달성까지 반복 작업 |
| `/context` | 컨텍스트 사용량 보기 |
| `/compact` | 대화 요약해 컨텍스트 비우기 |
| `/autocompact` | 자동 압축 기준 |
| `/btw` | 기록에 안 남는 곁다리 질문 |
| `/recap` | 세션 한 줄 요약 |

### 🗂️ 세션 관리

| 커맨드 | 기능 |
| --- | --- |
| `/clear` (`/reset`, `/new`) | 새 대화 |
| `/resume` (`/continue`) | 이전 대화 이어가기 |
| `/rename` | 세션 이름 변경 |
| `/rewind` (`/checkpoint`, `/undo`) | 코드·대화 되돌리기 |
| `/branch` | 대화 갈래 나누기 |
| `/diff` | 변경 코드 확인 |
| `/exit` (`/quit`) | 종료 |
| `/teleport` (`/tp`) | 클라우드 세션을 내 터미널로 |
| `/remote-control` (`/rc`) | claude.ai·폰에서 세션 조작 |
| `/desktop` (`/app`) | 데스크톱 앱에서 이어가기 |
| `/mobile` | 모바일 앱 QR |

### ⚡ 병렬 작업 & 자동화

| 커맨드 | 기능 |
| --- | --- |
| `/tasks` (`/bashes`) | 백그라운드 작업 보기 |
| `/background` (`/bg`) | 세션 백그라운드 실행 |
| `/fork` | 대화 복사해 새 백그라운드 세션 |
| `/subtask` | 서브에이전트에게 곁가지 작업 |
| `/stop` | 백그라운드 세션 중지 |
| `/agents` | 서브에이전트 관리 안내 |
| `/list-agents` (`/peers`) | 메시지 가능한 에이전트 목록 |
| `/batch` | 큰 작업 5~30개로 분할 병렬 처리 |
| `/loop` (`/proactive`) | 프롬프트 반복 실행 |
| `/schedule` (`/routines`) | 클라우드 예약 작업 |
| `/deep-research` | 출처 달린 리서치 리포트 |
| `/workflows` | 워크플로 진행 상황 |
| `/workflow-authoring` | 워크플로 스크립트 작성 레퍼런스 |

### 🔍 코드 리뷰 & 검증

| 커맨드 | 기능 |
| --- | --- |
| `/code-review` (`/review`) | 변경·PR 버그 리뷰 (`--fix`로 바로 수정) |
| `/ultrareview` | 클라우드 멀티 에이전트 심층 리뷰 |
| `/security-review` | 보안 취약점 점검 |
| `/simplify` | 코드 단순화 |
| `/run` | 앱을 띄워 동작 확인 |
| `/verify` | 실제 실행으로 변경 검증 |
| `/run-skill-generator` | /run·/verify용 실행법을 스킬로 저장 |
| `/autofix-pr` | PR의 CI 실패·리뷰 코멘트 자동 수정 |
| `/debug` | 디버그 로그 기반 원인 분석 |

### 🧰 스킬 · 플러그인 · 연결

| 커맨드 | 기능 |
| --- | --- |
| `/skills` | 스킬 목록, 노출 설정 |
| `/skill-doctor` | 스킬별 컨텍스트 비용·사용 빈도 |
| `/reload-skills`, `/reload-plugins` | 재시작 없이 다시 불러오기 |
| `/plugin` | 플러그인 설치·켜기·끄기 |
| `/mcp` | MCP 서버 연결·인증 |
| `/ide`, `/chrome` | IDE 연동, Claude in Chrome |
| `/install-github-app`, `/install-slack-app` | GitHub·Slack 앱 설치 |
| `/web-setup`, `/remote-env` | 클라우드 세션용 GitHub 연결, 기본 환경 |
| `/setup-bedrock`, `/setup-vertex` | Bedrock, Vertex 인증 마법사 |

### 🎨 디자인 & 특수 스킬

| 커맨드 | 기능 |
| --- | --- |
| `/design`, `/design-sync`, `/design-login` | 디자인 캔버스, 디자인 시스템 동기화, 인증 |
| `/dataviz` | 차트·대시보드 가이드 |
| `/claude-api` | Claude API 레퍼런스·마이그레이션 |
| `/artifacts` | 아티팩트 목록 |

### 💳 사용량 · 계정 · 피드백

| 커맨드 | 기능 |
| --- | --- |
| `/usage` (`/cost`, `/stats`) | 비용·한도·통계 |
| `/rate-limit-options` | 한도 도달 시 선택지 (풀네임 입력) |
| `/usage-credits`, `/upgrade`, `/passes` | 크레딧, 업그레이드, 무료 이용권 |
| `/insights` | 최근 세션 분석 HTML 리포트 |
| `/team-onboarding` | 팀원 온보딩 가이드 생성 |
| `/bug` (`/share`), `/feedback` | 버그 신고, 피드백 |
| `/heapdump` | 메모리 진단 (풀네임 입력) |

### 🎵 재미 / 🪦 없어진 커맨드

| 커맨드 | 설명 |
| --- | --- |
| `/radio`, `/stickers` | Claude FM 라디오, 스티커 주문 |
| `/pr-comments` (v2.1.91 삭제) | "이 PR 코멘트 보여줘"라고 말로 요청 |
| `/vim` (v2.1.92 삭제) | `/config`에서 Editor mode 변경 |
| `/ultraplan` (삭제) | `/plan` 사용 |

### 초보자 추천 5개

1. `/init`: 새 프로젝트 첫 단계
2. `/plan`: 큰 작업 전 계획 확인
3. `/context` → `/compact`: 길어졌을 때
4. `/resume`: 어제 작업 이어가기
5. `/rewind`: 실수 되돌리기

---

## 7. Claude Code에 전달할 프롬프트

아래 블록 전체를 Claude Code 입력창에 붙여넣으세요. 설치 전에 반드시 사용자 승인을 받도록 설계했습니다. (새 PC에서는 섹션 12의 스크립트가 같은 원칙으로 설치를 대신합니다.)

```
너는 내 Claude Code 환경을 안전하게 세팅하는 도우미야.
아래 규칙을 순서대로, 단계마다 멈춰서 내 승인을 받으며 진행해줘.

## 공통 규칙
- 설치·삭제·설정 변경은 내가 "진행"이라고 답한 뒤에만 실행한다.
- `npx -y`, `npx --yes`, `curl | sh`처럼 확인 없이 실행되는 방식은 쓰지 않는다. 설치 전에 패키지 이름과 출처 저장소를 먼저 보여준다.
- 코드를 고치거나 설정을 바꿀 때마다 "무엇을, 왜 바꿨는지"를 설명한다. 동작 확인만 하고 끝내지 않는다.
- 팀/회사 공유 레포의 파일(Makefile, config 등)은 제자리 수정하지 말고 feature 브랜치 → 명확한 커밋 메시지 → push → GitLab MR 흐름으로 안내한다.
- 모르는 것, 확인 못 한 것은 "모른다/확인 못 했다"고 말한다. 추측으로 설치하지 않는다.
- 설치 대상의 SKILL.md와 포함된 스크립트를 먼저 읽고, 네트워크 통신·파일 삭제·훅 등록·환경변수 변경이 있으면 요약해서 알려준다.

## 1단계: 진단 (읽기 전용, 변경 금지)
1. `claude --version`, `node --version`, `python3 --version` 확인
2. ~/.claude/settings.json, ~/.claude/skills, 프로젝트의 .claude/ 현황 확인
3. 현재 ANTHROPIC_BASE_URL 환경변수가 기본값이 아닌지 확인 (바뀌어 있으면 알려줘)
4. 기존 settings.json을 백업할 위치를 제안 (아직 복사하지 말고 제안만)
결과를 표로 요약하고 멈춰.

## 2단계: 필수 기본 세팅 (승인 후 진행)
1. 이 프로젝트에서 /init 으로 CLAUDE.md 생성 (기존 파일이 있으면 덮어쓰지 말고 diff를 보여줘)
2. permissions deny 규칙 제안: .env, .env.*, secrets/ 하위 읽기 차단.
   공식 문서에서 현재 settings.json 스키마를 확인한 뒤 적용하고, 확인 못 하면 적용하지 말고 알려줘.
3. 권한 팝업 줄이기는 읽기 전용 명령만 허용 목록에 올린다 (/fewer-permission-prompts)
4. /sandbox 사용 가능 여부와 켜는 방법 안내

## 3단계: 1등급 스킬 (각각 SKILL.md 요약 보여주고 승인받은 뒤 설치)
- anthropics/skills 의 skill-creator
- mattpocock/skills 의 handoff, grill-me
- forrestchang/andrej-karpathy-skills 의 karpathy-guidelines
설치 후 `/skills`로 목록에 보이는지, 클로드 코드 skills 폴더에 들어갔는지 직접 확인하고 보고해줘.
(설치기가 "성공"이라고 해도 엉뚱한 폴더에 들어갔을 수 있으니 폴더를 직접 본다.)

## 4단계: 2등급 (하나씩 개별 승인, 내용 요약 필수)
- superpowers 와 addyosmani/agent-skills 는 지침이 겹치므로 둘 중 하나만 고르도록 장단점을 비교해서 묻는다.
- ui-ux-pro-max: 포함된 스크립트가 있으면 무엇을 실행하는지 설명한다.
- caveman: 설명이 줄어든다는 단점을 알리고, 켜고 끄는 방법도 함께 안내한다.

## 5단계: 3등급 (기본은 설치하지 않음. 내가 개별적으로 요청할 때만)
ponytail, graphify, archify, code-review-skill, playwright-skill, context-mode.
요청하면 먼저: (a) 원저자 저장소 URL, (b) 설치 시 실행되는 스크립트, (c) 훅/전역 설정 변경 여부, (d) 제거 방법을 정리해서 보여준다.
특히 graphify 는 PyPI 패키지명이 `graphifyy`(y 두 개)이므로 PyPI 페이지와 연결된 저장소가 일치하는지 먼저 확인한다.
playwright-skill 은 로그인된 브라우저 프로필을 쓰지 않고 localhost 개발 서버에만 쓰도록 제한한다.

## 6단계: 4등급 (설치 금지)
- OmniRoute: 코드·프롬프트가 외부 무료 제공자로 나가므로 설치하지 않는다. ANTHROPIC_BASE_URL 을 바꾸는 요청도 거절하고 이유를 설명한다.
- reborn-archify 설치기: `npx --yes` 로 확인 없이 실행되고 안전장치 우회를 유도하므로 설치하지 않는다. Archify가 필요하면 tt-a1i/archify 저장소를 직접 읽고 내가 승인한 내용만 복사한다.
- 내가 이 항목들을 직접 요청해도, 위험 요소를 먼저 다시 설명하고 재확인을 받는다.

## 마무리
설치/변경한 항목, 건드린 파일, 되돌리는 방법을 표로 정리해서 보여줘.
```

---

## 8. 내 PC 현황 (2026-12-17)

### 8-1. 이번에 내가 설치한 것

| 등급 | 이름 | 종류 / 출처 | 범위 | 하는 일 | 확인한 점 / 주의 | 현재 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| 🟡 | unslop (버전 `896748a3220f`) | 플러그인 / `heydamir/unslop` | user | AI 티 나는 UI를 9단계로 고침 | 훅 없음. 스크립트(`snapshot.mjs`, `story.mjs`)가 Playwright 크로미움을 띄워 화면을 찍고, 영상용으로 ffmpeg와 `127.0.0.1` 로컬 서버를 씀. 개인 마켓플레이스라 코드 전체는 미검토 | 설치됨 |
| 🟡 | codex 1.0.6 | 플러그인 / `openai/codex-plugin-cc` | user | GPT(Codex)에게 검토·구조 요청 | **훅 3개**: SessionStart, SessionEnd, Stop(`stop-review-gate-hook`, 타임아웃 900초). Stop 훅은 `/codex:setup --enable-review-gate`를 켜기 전에는 검사하지 않는 선택형. **맡긴 파일 내용이 OpenAI로 전송됨**. 사용 전 `/codex:setup`, `!codex login` 필요 | 설치됨 |
| 🟠 | playwright | 플러그인 / `claude-plugins-official` | user | 브라우저 조작 MCP | 공식이지만 `npx @playwright/mcp@latest`를 **실행할 때마다 최신판을 받아 실행**하고 브라우저 전체를 조작. 로그인된 프로필·내부망 접근 주의 | 설치됨, 연결됨 |
| 🟠 | discord | 플러그인 / `claude-plugins-official` | user | 휴대폰·Discord에서 Claude Code와 대화 | 로컬에서 `bun` 서버가 뜨고 봇 토큰이 필요. 외부 메시지가 세션으로 들어오는 통로라 **프롬프트 주입 경로**가 될 수 있음 | 설치됨, **연결 실패**(`CONNECTION_CLOSED`) |
| 🟢 | frontend-design 공식판 | 플러그인 / `claude-plugins-official` | user | 화면 디자인 지침 | 동기화판과 중복 | **제거함**(섹션 11) |
| 🟢 | skill-creator 공식 플러그인 | 플러그인 / `claude-plugins-official` | user | 스킬 제작·평가 | 개인 스킬판과 `anthropic-skills` 판이 이미 있어 중복 | **제거함**(섹션 11) |
| 🟡 | hallmark | 스킬 / `nutlope/hallmark` | 전역 (`~/.agents/skills` → `~/.claude/skills` 연결) | 새 웹페이지를 AI 티 없이 디자인 | 설치기의 보안 평가: Gen **Med Risk**, Socket 0 alerts, Snyk Low Risk. 참고 문서 위주. **다른 에이전트(Cursor, Codex, Gemini 등) 폴더에도 같이 깔림** | 설치됨 |

변경된 설정: `~/.claude/settings.json`의 `enabledPlugins`에 플러그인 추가, `extraKnownMarketplaces`에 `heydamir`, `openai-codex` 추가.

설치하지 않은 것

| 이름 | 이유 |
| --- | --- |
| 21st MCP | 프로젝트 `.mcp.json`이 필요하고 `API_KEY_21ST`(21st.dev 발급)가 있어야 함. 프로젝트가 없어 건너뜀. 설치 명령: `npx @21st-dev/cli@latest init --client claude` |
| Astryx | React 프로젝트 필요. 설치 명령: `npx @astryxdesign/cli init` |
| Hairline | `package.json`이 있는 프로젝트 필요. 설치 명령: `npm i @lucasmarkes/hairline` |

### 8-2. 원래 있던 것: 플러그인과 MCP

플러그인 (claude.ai 계정에서 동기화되는 것: 새 PC에서 로그인하면 자동으로 들어옴)

| 등급 | 이름 | 버전 | 하는 일 | 메모 |
| --- | --- | --- | --- | --- |
| 🟡 | superpowers@synced | 7.1.0 | 기획·디버깅·TDD·리뷰 워크플로 | **세션 시작 시 지침이 자동 주입됨**. agent-skills와 동시 사용 금지 |
| 🟠 | sales@synced | 2.1.0 | 영업 스킬 40여 개 + 외부 서비스 MCP 20여 개 | Slack, Salesforce, HubSpot, Gong, ZoomInfo 등. 현재 **전부 인증 전**이라 동작 안 함. 안 쓰면 비활성화 권장 |
| 🟢 | Notion@synced | 0.1.1 | Notion 연동 스킬 | Notion 커넥터와 함께 쓰임 |
| 🟢 | frontend-design@synced | 1.1.1 | 화면 디자인 지침 | |

MCP 서버 연결 상태

| 상태 | 서버 |
| --- | --- |
| √ 연결됨 | claude.ai Claude Docs, Google Drive, Notion, Gmail, playwright |
| ! 인증 필요 | claude.ai Supabase, sales 플러그인의 Slack·Salesforce·Close·monday·Clay·ZoomInfo·Notion·Atlassian·Fireflies·Apollo·Outreach·Microsoft 365·Similarweb·Gong·Otter·Calendly·Lusha·Crunchbase |
| × 연결 실패 | discord (`CONNECTION_CLOSED`) |
| - 미설정 | sales의 Google Calendar·Gmail·Google Drive |

Gmail, Google Drive 커넥터는 메일·문서 내용을 읽을 수 있어, 읽은 내용 속 "지시문"이 주입 공격 통로가 될 수 있습니다. 필요한 작업에서만 켜두는 것을 권장합니다.

### 8-3. 원래 있던 것: 개인 스킬 (`~/.claude/skills`, 정리 후 약 45개)

실제 Claude Code가 읽는 폴더는 `~/.claude/skills`입니다. 아래는 폴더 이름으로 분류한 것이고, 이 중 42개는 `personal-skills-20261217.zip`에 백업돼 있습니다(hallmark는 연결 폴더라 제외, `synced`·`.trash`도 제외).

| 등급 | 묶음 | 포함 스킬 | 메모 |
| --- | --- | --- | --- |
| 🟡 | caveman 계열 (14개) | caveman, caveman-commit, -compress, -discover, -evidence-review, -explore, -help, -learn, -manage, -optimize, -review, -setup, -stats, cavecrew | 가이드 5-1: 출력을 줄여 토큰 절약. **설명이 줄어 변경 이유를 놓칠 수 있음**. `-setup`, `-discover`, `-manage`, `-optimize`는 Caveman Cloud(외부 게이트웨이) 연동용이므로 실행 전 주의 |
| 🟠 | context-mode 계열 (9개) | context-mode, context-mode-ops, ctx-doctor, ctx-index, ctx-insight, ctx-purge, ctx-search, ctx-stats, ctx-upgrade | `ctx-upgrade`는 **GitHub에서 받아 빌드하고 훅/설정을 고침**, `ctx-insight`는 외부 대시보드를 엶, `ctx-purge`는 지식 DB 삭제 |
| 🟠 | playwright-skill | playwright-skill | 임의 스크립트 실행. localhost 개발 서버에만 사용. `playwright` 플러그인과 성격이 다름(스킬 vs MCP) |
| 🟠 | code-review-skill | code-review-skill | 출처·내용 미확인. 내장 `/code-review`와 겹침 |
| 🟡 | ui-ux-pro-max 계열 | ui-ux-pro-max, design, design-system, brand, banner-design, slides, ui-styling | ui-ux-pro-max는 가이드 4번 항목. 나머지 6개는 같은 계열로 **보이나 출처 미확인**. 보조 스크립트·데이터 파일이 있을 수 있음 |
| 🟢 | 가이드 1등급 | grill-me, handoff, karpathy-guidelines, skill-creator | 가이드의 🟢 목록과 같은 이름. 출처 저장소 일치 여부는 미확인 |
| 🟡 | 작업 방식 지침 | investigate-first, lean-build, migration, safe-refactor, surgical-patch, verify-and-stop | **출처 미확인**. 이름상 텍스트 지침으로 추정. `SKILL.md`를 읽어보고 유지할지 정할 것 |
| 🟡 | hallmark | hallmark | 8-1 참고 |

`~/.agents/skills`에만 있는 `babysit, canvas, create-hook, create-rule, create-skill, create-subagent, find-skills, loop, migrate-to-skills, sdk, shell, split-to-prs, statusline, update-cli-config, update-cursor-settings`는 Cursor 같은 다른 에이전트용으로 보이며 Claude Code는 읽지 않습니다. 출처는 확인하지 못했습니다.

---

## 9. 내 환경에서 짚을 점 (우선순위 순)

| # | 문제 | 왜 문제인가 | 제안 |
| --- | --- | --- | --- |
| 1 | **스킬이 너무 많음** (개인 스킬 약 45개 + 플러그인 스킬 + 영업 스킬 40여 개) | 스킬 설명이 매 세션 컨텍스트를 차지하고, 서로 지침이 충돌할 수 있음 | `/skill-doctor`로 비용·사용 빈도를 보고, 안 쓰는 묶음(sales, caveman, context-mode 중 일부)을 끄기 |
| 2 | ~~superpowers 이중 설치~~ | 해결됨 (섹션 11) | |
| 3 | ~~frontend-design, skill-creator 중복~~ | 해결됨 (섹션 11) | |
| 4 | caveman을 켜 두면 설명이 짧아짐 | 변경 이유를 이해하며 진행하는 작업과 안 맞음 (가이드 5-1) | 특정 작업에서만 켜기 |
| 5 | discord 연결 실패 | 설정 안 된 채 상주 | 쓰지 않으면 `claude plugin disable discord@claude-plugins-official`. 쓸 거면 `/discord:configure` |
| 6 | sales 플러그인의 미인증 MCP 20여 개 | 안 쓰는 서비스 연결 목록이 길고 시작 때 점검 대상 | 영업 업무가 아니면 비활성화 |
| 7 | codex 플러그인의 Stop 훅 | 켜면 답변이 끝날 때마다 GPT 검사가 돌아 사용량을 빨리 씀 | 처음엔 켜지 말고 말로 맡기기 (자동 검사는 기본 꺼짐) |
| 8 | 민감 파일 읽기 차단 규칙 없음 | 가이드 섹션 3-2 항목이 `settings.json`에 아직 없음 | `permissions.deny`에 `.env`, `secrets/` 추가 (스키마는 공식 문서로 재확인) |

---

## 10. 한 장 요약

| 구분 | 개수 | 대표 |
| --- | --- | --- |
| 이번에 설치 (유지) | 플러그인 4 + 스킬 1 | unslop, codex, playwright, discord / hallmark |
| 이번에 설치했다가 제거 | 플러그인 2 | frontend-design 공식판, skill-creator 공식판 |
| 원래 있던 플러그인 | 4 | superpowers, sales, Notion, frontend-design (모두 @synced) |
| 개인 스킬 폴더 | 약 45 | caveman 계열, context-mode 계열, ui-ux-pro-max 계열 |
| 연결된 MCP | 5 | Claude Docs, Drive, Notion, Gmail, playwright |
| 4등급 (🔴) | 0 | OmniRoute, reborn-archify는 확인한 폴더와 설정에서 발견하지 못함 |
| `ANTHROPIC_BASE_URL` 변경 | 확인 안 함 | 가이드 1단계 진단 항목. 아직 점검하지 않았음 |

---

## 11. 중복 정리 기록 (2026-12-17)

| 작업 | 내용 | 되돌리는 방법 |
| --- | --- | --- |
| superpowers 개인 스킬 15개 이동 | `~/.claude/skills`의 brainstorming 등 15개를 `~/.claude/skills-backup-20261217`로 이동. 이 중 5개는 플러그인판과 동일, 10개는 구버전 | 폴더를 `~/.claude/skills`로 되돌려 놓기 |
| frontend-design 공식판 제거 | 동기화판 `frontend-design@synced`는 유지 | `claude plugin install frontend-design@claude-plugins-official` |
| skill-creator 공식 플러그인 제거 | 개인 스킬판과 `anthropic-skills` 판은 유지 | `claude plugin install skill-creator@claude-plugins-official` |

그대로 둔 것: playwright 플러그인과 playwright-skill(성격이 다름: MCP와 스킬), `~/.agents/skills` 쪽 사본(다른 에이전트용).

---

## 12. 새 PC에서 한 번에 설치하기

### 준비물

| 항목 | 이유 |
| --- | --- |
| Claude Code 설치 + 로그인 | `claude` 명령이 있어야 함. 로그인하면 superpowers, sales, Notion, frontend-design(@synced)과 Gmail·Drive 같은 claude.ai 커넥터가 자동으로 동기화됨 |
| Node.js (npx 포함) | Hallmark 설치와 playwright MCP에 필요 |
| git | 마켓플레이스 저장소 복제에 필요 |
| 이 폴더의 파일 3개 | `install-claude-setup.ps1`, `personal-skills-20261217.zip`을 같은 폴더에 둘 것 |

### 실행

PowerShell에서 폴더로 이동한 뒤 아래 한 줄을 실행합니다.

```powershell
powershell -ExecutionPolicy Bypass -File .\install-claude-setup.ps1
```

### 스크립트가 하는 일 (그룹마다 y/n 확인)

| 단계 | 내용 |
| --- | --- |
| 0 | claude, node, npx, git 존재 확인 |
| 1 | 마켓플레이스 등록: `heydamir/unslop`, `openai/codex-plugin-cc` |
| 2 | 플러그인: unslop, codex, playwright, discord (하나씩 묻고 설치. discord는 쓸 때만) |
| 3 | Hallmark: `npx skills add nutlope/hallmark -g` |
| 4 | 개인 스킬 42개를 `~/.claude/skills`로 복원 (이미 있는 폴더는 건너뜀) |
| 5 | `claude plugin list`로 결과 확인 |

스크립트가 **하지 않는 것**: 🔴 4등급 설치, `settings.json` 자동 수정, `npx --yes`, 21st/Astryx/Hairline(프로젝트가 필요), 로그인과 토큰 입력.

### 설치 후 직접 할 일

1. Claude Code에서 `/reload-plugins` 실행(또는 재시작) 후 `/skills`, `/plugin`으로 확인
2. Codex를 쓰면 `/codex:setup` 후 `!codex login` (브라우저 로그인은 직접, GPT Plus 이상 필요)
3. `settings.json`의 `permissions.deny`에 `.env`, `secrets/` 읽기 차단 추가 (섹션 3)
4. 복원한 개인 스킬 중 출처 미확인 6개(섹션 8-3)의 `SKILL.md` 훑어보기
5. React 프로젝트가 생기면 21st, Astryx, Hairline 설치 (섹션 8-1의 명령)
6. 안 쓰는 묶음(sales, caveman, context-mode)은 `/skill-doctor`를 보고 끄기

### 한계

- zip 백업은 2026-12-17 시점 스냅샷입니다. 이후 스킬을 추가하거나 고치면 다시 만들어야 합니다.
- 스킬 zip에는 `node_modules`, `.git`을 뺐습니다. 스킬에 의존 패키지가 필요하면 복원 후 각 스킬의 안내대로 설치해야 할 수 있습니다.
- 플러그인의 버전은 고정하지 않았으므로 새 PC에서는 그 시점의 최신판이 설치됩니다. 이 문서의 등급과 확인 내용은 위 버전 기준입니다.
- 스크립트는 문법 검사만 했고 새 PC에서 실행해 본 것은 아닙니다. 첫 실행은 y/n 확인 단계에서 천천히 진행하세요.
