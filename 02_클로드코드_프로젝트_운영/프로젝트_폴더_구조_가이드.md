# Claude Code 프로젝트 폴더 구조 가이드

- 기준: 공식 문서 `code.claude.com/docs/ko/claude-directory` (2026-10-05 확인)
- 합친 자료: 올려주신 구조 이미지, "추천 .claude 폴더 구조" 글, 공식 문서
- 한계: 공식 문서 이 한 페이지만 확인했습니다. 세부 동작(예: skill 자동 호출 조건)은 버전에 따라 달라질 수 있어 각 항목의 "참조" 문서를 따로 확인하세요.

## 목차

1. 한눈에 보는 구조
2. 이미지·글과 공식 문서의 차이 (먼저 확인)
3. 파일별 역할
4. 어디에 무엇을 둘까 (비교와 추천)
5. 단계별 확장
6. 전역(`~/.claude`) 구조
7. 보안과 정리
8. 예시 파일
9. Claude에게 줄 프롬프트
10. 체크리스트

---

## 1. 한눈에 보는 구조

```text
your-project/
├── CLAUDE.md                  # [커밋] 매 세션 로드되는 프로젝트 지침 (200줄 이하 권장)
├── CLAUDE.local.md            # [개인] 직접 만들고 .gitignore에 추가
├── .mcp.json                  # [커밋] 팀 공유 MCP 서버 (루트에 위치, .claude 안이 아님)
├── .worktreeinclude           # [선택] git worktree로 복사할 gitignored 파일 목록
├── docs/                      # [이 가이드의 제안] 인수인계.md, 진행일지.md
└── .claude/
    ├── settings.json          # [커밋] 권한, hooks, 환경변수, 기본 모델
    ├── settings.local.json    # [gitignore] 내 개인 설정 덮어쓰기
    ├── rules/                 # 주제별 지침 (paths: 로 조건부 로드 가능)
    │   ├── testing.md
    │   └── api-design.md
    ├── skills/                # 반복 절차 (폴더 + SKILL.md)
    │   └── security-review/
    │       ├── SKILL.md
    │       └── checklist.md
    ├── agents/                # 전문 역할 subagent
    │   └── code-reviewer.md
    ├── commands/              # 기존 방식 (새로 만들 땐 skills 권장)
    ├── output-styles/         # 팀이 공유하는 응답 스타일이 있을 때만
    ├── workflows/             # /workflows에서 저장한 .js (직접 작성하지 않음)
    └── agent-memory/          # 자동 생성 (memory: project인 subagent만)
```

hooks 폴더는 공식 구조에 **없습니다.** hooks는 `settings.json`의 `hooks` 키에 등록하고, 실행할 스크립트는 원하는 위치에 둘 수 있습니다. (아래 2장 참고)

---

## 2. 이미지·글과 공식 문서의 차이

| 올려주신 자료 | 공식 문서 기준 | 비고 |
|---|---|---|
| `.mcp.jason` | `.mcp.json` | 오타. 위치도 **프로젝트 루트**이고 `.claude/` 안이 아님 |
| `Claude.local.md`, `CLAUSE.local.md` | `CLAUDE.local.md` | 프로젝트 루트. **직접 만들고 `.gitignore`에 추가**해야 함 |
| `.cl Claude/`, `settings,json` | `.claude/`, `settings.json` | 오타 |
| `skill.md` | `SKILL.md` | 대문자 파일명 |
| `commands/` (`/project:<name>`) | `/name`으로 호출 | commands와 skills는 같은 메커니즘. 같은 이름이면 skill이 우선. 새로 만들 땐 skills 권장 |
| `hooks/validate-bash.sh` 폴더 | 공식 폴더 없음 | hooks는 `settings.json`에 등록. 스크립트를 `.claude/hooks/`에 두는 건 **관례**일 뿐 자동 인식되지 않음 |
| 글의 "`hooks/format_after_edit.py`" 등 | 위와 동일 | 위치는 자유, 등록이 핵심 |

이미지와 글의 큰 방향(CLAUDE.md, settings, rules, skills, agents 분리)은 공식 문서와 맞습니다.

---

## 3. 파일별 역할

| 파일 | 범위 | 커밋 | 역할 | 로드 시점 |
|---|---|---|---|---|
| `CLAUDE.md` | 프로젝트 / 전역 | ✓ | 프로젝트 맥락, 명령어, 규칙 | 매 세션 시작 |
| `CLAUDE.local.md` | 프로젝트 | ✗ | 이 프로젝트에 대한 개인 선호 | CLAUDE.md와 함께 |
| `.mcp.json` | 프로젝트 | ✓ | 팀 공유 MCP 서버 (비밀값은 `${ENV}` 참조) | 세션 시작 |
| `settings.json` | 프로젝트 / 전역 | ✓ | permissions, hooks, env, model | 항상 적용 (강제) |
| `settings.local.json` | 프로젝트 | ✗ | 개인 설정 덮어쓰기 | 항상 적용 |
| `rules/*.md` | 프로젝트 / 전역 | ✓ | 주제별 지침. `paths:` 없으면 시작 시, 있으면 해당 파일을 읽을 때 | 조건부 |
| `skills/<name>/SKILL.md` | 프로젝트 / 전역 | ✓ | 반복 절차. `/name` 또는 자동 호출 | 필요할 때 |
| `agents/*.md` | 프로젝트 / 전역 | ✓ | 자기 컨텍스트와 도구 제한이 있는 subagent | 호출될 때 |
| `output-styles/*.md` | 프로젝트 / 전역 | ✓ | 시스템 프롬프트 스타일 | 세션 시작 |
| `workflows/*.js` | 프로젝트 / 전역 | ✓ | 여러 subagent 조율 스크립트 | 시작 시 `/이름`으로 등록 |

**강제 vs 안내**: `settings.json`(permissions, hooks)은 Claude가 따르든 말든 **강제**됩니다. CLAUDE.md와 rules는 Claude가 읽는 **안내**일 뿐 강제가 아닙니다. "반드시 막아야 하는 것"은 CLAUDE.md가 아니라 permissions나 hooks에 넣어야 합니다.

---

## 4. 어디에 무엇을 둘까 (비교와 추천)

| 하고 싶은 것 | 위치 | 장점 | 단점·주의 |
|---|---|---|---|
| 항상 알아야 할 프로젝트 맥락 | `CLAUDE.md` | 매번 자동 로드 | 길수록 준수도 하락. 200줄 이하 권장 |
| 특정 파일 작업 때만 필요한 규칙 | `rules/` + `paths:` | 필요할 때만 로드되어 컨텍스트 절약 | 여전히 강제는 아님 |
| 반복 절차 (배포, 리뷰, 이슈 수정) | `skills/` | 필요할 때만 로드, 참고 문서를 같이 묶음 | `description`을 잘 써야 자동 호출됨 |
| 반드시 막거나 허용할 명령 | `settings.json` permissions | 강제됨 | 패턴 문법을 익혀야 함 |
| 이벤트마다 자동 실행 (포맷 등) | `settings.json` hooks | 강제 자동화 | 자동 실행이라 위험. 최소 권한으로 |
| 격리된 전문 역할 (읽기 전용 리뷰어) | `agents/` | 컨텍스트 분리, 도구 제한 가능 | 관리할 파일이 늘어남 |
| 외부 도구 연결 | `.mcp.json` | 팀 공유 | 연결할수록 보안·컨텍스트 부담. 토큰은 환경변수로 |

**추천**: CLAUDE.md를 슬림하게 정리하고 `settings.json`의 permissions부터 만드세요. rules, skills, agents는 "같은 문제가 반복될 때" 하나씩 추가하고, hooks는 마지막에 꼭 필요할 때만 쓰세요.

---

## 5. 단계별 확장

| 단계 | 할 일 | 추가 기준 |
|---|---|---|
| 0 | CLAUDE.md를 200줄 이하로 정리 | 지금 바로. 상세 내용은 `docs/`로 이동 |
| 1 | `settings.json`에 permissions(허용·차단) | 민감 파일 차단, 반복 승인 팝업 감소 |
| 2 | `rules/`로 분리 | CLAUDE.md가 200줄에 가까워지거나 특정 파일에만 해당하는 규칙이 생길 때 |
| 3 | skill 하나 | 가장 자주 반복하고 기준이 명확한 작업 하나만 |
| 4 | reviewer agent | 읽기 전용 검토 역할이 필요할 때 (`tools: Read, Grep, Glob`) |
| 5 | hook | 자동 실행의 이득이 위험보다 클 때 |
| 6 | `.mcp.json` | 외부 도구를 팀이 같이 써야 할 때 |

**새 파일을 추가하기 전 질문**: "이 파일이 없으면 어떤 반복 문제가 생기는가?" 답이 모호하면 아직 추가하지 마세요.

### 팀 공용 vs 개인

| 팀 공용 (커밋) | 개인 (커밋 안 함) |
|---|---|
| `CLAUDE.md`, `rules/`, `skills/`, `agents/`, `settings.json`, `.mcp.json` | `CLAUDE.local.md`, `settings.local.json`, `~/.claude/` 전체 |

팀 레포에는 개인 취향을 넣지 말고, 프로젝트에서 반복적으로 필요한 규칙만 두세요.

### 인수인계.md와 진행일지.md 위치

공식 구조에 없는 파일이라 `.claude/` 안이 아니라 `docs/` 같은 일반 폴더에 두는 것을 제안합니다. CLAUDE.md에는 "세션 시작 때 `docs/인수인계.md`를 읽는다"고만 적습니다. 위치는 자유이니 쓰시던 폴더가 있으면 그대로 쓰세요.

---

## 6. 전역(`~/.claude`) 구조

프로젝트와 같은 구조가 모든 프로젝트에 적용되는 개인 버전으로 존재합니다.

| 경로 | 역할 |
|---|---|
| `~/.claude/CLAUDE.md` | 모든 프로젝트에 적용되는 개인 선호. 프로젝트 CLAUDE.md와 함께 로드되고, 충돌하면 프로젝트가 우선 |
| `~/.claude/settings.json` | 전역 기본 설정. 프로젝트 settings.json이 같은 키를 덮어씀 |
| `~/.claude/rules/`, `skills/`, `agents/` 등 | 개인용 확장 |
| `~/.claude.json` | 앱 상태, OAuth, 개인 MCP 서버 (`/config`로 관리) |
| `~/.claude/projects/<project>/memory/` | 자동 메모리 (Claude가 직접 작성) |
| `~/.claude/keybindings.json`, `themes/` | 단축키, 색 테마 |

Windows는 `%USERPROFILE%\.claude`이고, `CLAUDE_CONFIG_DIR`을 설정하면 그 경로가 대신 쓰입니다.

---

## 7. 보안과 정리

- **대화 기록은 암호화 없이 평문**으로 `~/.claude/projects/<project>/<session>.jsonl`에 저장됩니다. 도구가 `.env`를 읽거나 명령이 비밀번호를 출력하면 그 값이 기록에 남습니다.
- 줄이는 방법: `.env`, `secrets/` 읽기를 permissions로 deny, `cleanupPeriodDays` 낮추기(기본 30일), 환경변수 `CLAUDE_CODE_SKIP_PROMPT_HISTORY` 설정.
- 프로젝트별 기록 삭제: `claude project purge <경로> --dry-run`으로 먼저 계획을 확인한 뒤 실행 (v2.1.124 이상 필요).
- **삭제하면 안 되는 것**: `~/.claude.json`, `~/.claude/settings.json`, `~/.claude/plugins/` (인증, 설정, 플러그인 보관).
- `.mcp.json`의 토큰은 `"${NOTION_TOKEN}"`처럼 환경변수 참조로만 쓰고 값을 직접 쓰지 마세요.
- `CLAUDE.local.md`와 `.claude/settings.local.json`이 `.gitignore`에 있는지 확인하세요. `settings.local.json`은 Claude가 저장할 때 전역 git 제외 목록에 자동 추가하지만, 팀과 규칙을 공유하려면 프로젝트 `.gitignore`에도 직접 추가해야 합니다.

### 관리 기준 (코드처럼 관리)

| 항목 | 적어둘 것 |
|---|---|
| Skills | 목적, 입력, 산출물, 마지막 검토일 |
| Agents | 역할, 도구 권한, 사용 조건 |
| Hooks | 트리거, 실행 명령, 실패 시 동작 |
| Settings | 권한을 바꾼 이유와 승인자 |
| 참고 문서 | 오래된 문서 제거 기준 |

---

## 8. 예시 파일 (공식 문서 예시를 줄여 옮김)

### CLAUDE.md

```markdown
# Project conventions

## Commands
- Build: `npm run build`
- Test: `npm test`
- Lint: `npm run lint`

## Rules
- Named exports, never default exports
- Tests live next to source: `foo.ts` -> `foo.test.ts`

## 문서
- 세션 시작 때 docs/인수인계.md를 읽는다. docs/진행일지.md는 필요할 때만 읽는다.
```

### .claude/settings.json (permissions)

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test *)",
      "Bash(npm run *)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  }
}
```

`Bash(npm test *)`처럼 와일드카드를 쓸 수 있습니다. `permissions.allow` 같은 배열 설정은 범위(전역, 프로젝트, 로컬)를 합치고, `model` 같은 단일 값은 가장 구체적인 범위가 이깁니다. `Read(...)` 규칙 문법은 공식 문서의 permissions 페이지로 확인하세요.

### 5단계에서만: hook 예시 (자동 실행 주의)

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
      }]
    }]
  }
}
```

Claude가 파일을 고치거나 쓸 때마다 Prettier가 자동 실행됩니다. 어떤 명령이 어떤 조건에서 실행되는지 직접 이해한 뒤에만 추가하세요.

### .claude/rules/testing.md (조건부 로드)

```markdown
---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
---

# Testing Rules

- Use descriptive test names: "should [expected] when [condition]"
- Mock external dependencies, not internal modules
```

`paths:`가 있으면 해당 파일을 읽을 때만 로드되고, 없으면 CLAUDE.md처럼 세션 시작 때 로드됩니다. 하위 폴더(`rules/frontend/react.md`)도 자동으로 인식됩니다.

### .claude/skills/security-review/SKILL.md

```markdown
---
description: Reviews code changes for security vulnerabilities, authentication gaps, and injection risks
disable-model-invocation: true
argument-hint: <branch-or-path>
---

## Diff to review

!`git diff $ARGUMENTS`

Audit the changes above for injection, auth gaps, and hardcoded secrets.
Use checklist.md in this skill directory for the full checklist.
Report findings with severity ratings and remediation steps.
```

`disable-model-invocation: true`이면 내가 `/security-review`로 직접 부를 때만 실행됩니다. `!` 뒤의 명령은 셸에서 실행되어 결과가 프롬프트에 들어가므로 어떤 명령인지 확인하세요.

### .claude/agents/code-reviewer.md

```markdown
---
name: code-reviewer
description: Reviews code for correctness, security, and maintainability
tools: Read, Grep, Glob
---

You are a senior code reviewer. Review for correctness, security, maintainability.
Every finding must include a concrete fix.
```

`tools:`로 읽기 전용 도구만 허용하면 검토만 하고 수정하지 못합니다.

---

## 9. Claude에게 줄 프롬프트

2단계로 나눴습니다. **1단계는 계획만, 2단계는 승인한 것만 실행**합니다.

### 9-1. 계획 단계 (파일 변경 없음)

```text
이 프로젝트의 Claude Code 설정 구조를 정리하고 싶어. 이번 단계에서는 어떤 파일도 만들거나 수정하거나 이동하지 말고 "계획"만 작성해줘.

먼저 공식 문서 https://code.claude.com/docs/ko/claude-directory 를 읽고, 파일 위치와 이름은 공식 문서를 기준으로 해줘. 내 기존 파일이 공식 구조와 다르면 알려줘.

## 1. 현황 점검 (읽기만)
- 프로젝트 루트와 .claude/ 의 현재 파일 목록, CLAUDE.md 줄 수
- .gitignore 에 CLAUDE.local.md 와 .claude/settings.local.json 이 있는지
- 설정 파일에 토큰이나 키가 들어 있는지
- 코드 구조, 빌드·테스트 설정, 반복될 만한 작업(리뷰, 테스트, 배포 등)

## 2. 분류 표
현재 CLAUDE.md의 각 항목을 아래 중 어디로 보낼지 표로 보여줘. 항목마다 이유를 한 줄씩 적어줘.
- 유지(CLAUDE.md) / rules/ (paths 조건 포함) / skills/ / settings.json permissions / hooks / docs/인수인계.md / docs/진행일지.md / 삭제
- 판단 기준: "이 파일이 없으면 어떤 반복 문제가 생기는가?" 답이 모호하면 만들지 않는다.
- "반드시 지켜야 하는 것"은 CLAUDE.md가 아니라 permissions나 hooks에 넣는다 (CLAUDE.md는 강제가 아니므로).

## 3. 제안 구조
- 최소 구조부터 시작해줘: CLAUDE.md 슬림화(200줄 이하) + settings.json
- 이후 단계별 확장 계획: rules → skill 1개 → reviewer agent → hook 순서로, 각 단계의 추가 기준을 적어줘
- 각 파일마다: 경로, 목적, 포함할 내용, 팀 공유(커밋)인지 개인용인지
- 선택지가 여럿이면 장단점을 비교하고 추천해줘
- hooks는 자동 실행 위험이 있으므로 꼭 필요한 경우만 제안하고, 제안할 때는 트리거·실행 명령·실패 시 동작·위험을 함께 설명해줘

## 4. 결과물 형식
- "현재 구조 → 제안 구조" 폴더 트리 비교
- CLAUDE.md 전/후 줄 수
- 확실하지 않은 것은 추측하지 말고 "확인 필요"로 표시

규칙: 코드는 건드리지 마. 기존 내용은 이유 없이 지우지 마. 비밀값은 설정 파일에 직접 넣지 말고 환경변수 참조를 써.
```

### 9-2. 실행 단계 (승인 후)

```text
계획을 승인할게. 아래 항목만 실행해줘: [승인할 항목 번호나 이름]

- 팀/회사 공유 레포라면 현재 브랜치에서 직접 고치지 말고 feature 브랜치를 만들고, 단계별로 명확한 메시지로 커밋한 뒤 push하고 GitLab MR을 열 수 있게 안내해줘.
- 파일 이동은 git mv 로 하고, 삭제는 하지 말고 필요하면 먼저 물어봐.
- 기존 CLAUDE.md는 덮어쓰기 전에 diff를 먼저 보여줘.
- 단계마다 "무엇을 왜 바꿨는지" 설명해줘. 동작 확인만 하고 끝내지 마.
- hooks와 permissions 변경은 한 번에 하나씩 적용하고 내 확인을 받아줘.
- 끝나면 변경한 파일 목록, 실제로 로드됐는지 확인하는 방법(/memory, /skills, /permissions, /hooks 등), 되돌리는 방법을 알려줘.
- 확인하지 못한 것은 추측하지 말고 알려줘.
```

### 9-3. 이미 CLAUDE.md가 비대해진 프로젝트에서 한 단계만 하고 싶을 때

```text
CLAUDE.md가 너무 길어졌어. 파일은 아직 수정하지 말고, 각 항목을 "계속 CLAUDE.md / .claude/rules/로 이동(paths 조건 포함) / skill로 분리 / docs/로 이동" 으로 나눠 표로 보여줘. 이동한다면 새 파일 경로와 이유도 적어줘. 내가 승인하면 그때 diff로 보여줘.
```

---

## 10. 체크리스트

- [ ] 팀 규칙과 개인 취향이 섞이지 않았다.
- [ ] `CLAUDE.local.md`와 `settings.local.json`이 `.gitignore`에 있다.
- [ ] CLAUDE.md가 200줄 이하이고, 상세 내용은 rules나 docs로 분리했다.
- [ ] "반드시 지켜야 하는 것"은 CLAUDE.md가 아니라 permissions나 hooks에 있다.
- [ ] `.env`, `secrets/` 읽기가 deny 되어 있다.
- [ ] 토큰이나 키가 설정 파일에 직접 들어 있지 않다 (`${ENV}` 참조 사용).
- [ ] hooks는 자동 실행 위험을 이해하고 최소 권한으로 설계했다.
- [ ] skills는 반복 작업에만 만들었고, 새 workflow는 commands 대신 skills로 만들었다.
- [ ] 각 skill, agent, hook에 관리 기준(목적, 소유자, 마지막 검토일)이 있다.
- [ ] 쓰지 않는 설정을 정기적으로 제거한다.
- [ ] 팀 레포의 설정 변경은 브랜치와 MR로 리뷰받는다.

---

## 참고 및 한계

- 공식 문서의 CLAUDE.md 길이 권장은 **200줄 이하**입니다. 앞서 드린 워크플로 가이드에는 "100줄 안팎"(더 엄격한 제 제안)이라고 적혀 있으니, 필요하면 200줄 이하로 맞추세요.
- `CLAUDE.md` 안에서 다른 파일을 `@파일명`으로 불러오는 import 동작은 이번 문서에서 확인하지 못했습니다.
- 이 가이드의 `docs/` 폴더, 한글 파일명, 단계 구분은 공식 구조가 아니라 제안입니다.
- 위 예시의 hook과 permissions 문법은 문서 시점 기준입니다. 적용 전에 공식 문서의 settings, hooks, permissions 페이지로 현재 문법을 확인하세요.
