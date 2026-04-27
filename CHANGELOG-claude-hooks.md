# Claude Code Hooks 연동 변경 내역

이 문서는 기존 Copilot용 hook 시스템을 Claude Code에서 동작하도록 변경한 내용을 설명합니다.

## 배경

이 리포의 `.claude/hooks/` 디렉토리에는 원래 GitHub Copilot용으로 작성된 hook 스크립트가 있습니다.
Copilot은 `hooks.json` 파일을 읽어 hook을 등록하지만, Claude Code는 `settings.json`에서 hook을 등록합니다.
실행 스크립트(Node.js 로직)는 양쪽 모두 동일한 stdin/stdout JSON 프로토콜을 사용하므로, 스크립트 자체는 거의 수정 없이 재사용할 수 있습니다.

## 변경한 파일

### 1. `.claude/settings.json` (새로 생성)

Claude Code가 hook을 인식하도록 설정 파일을 생성했습니다.

기존 `hooks.json`(Copilot 전용)에 정의된 hook을 Claude Code 형식으로 매핑한 것입니다.

> **참고**: hook 명령 경로는 상대경로(`bash .claude/hooks/run-hook.sh`)를 사용합니다.
> Claude Code는 항상 프로젝트 루트에서 hook을 실행하므로 상대경로가 안전합니다.
> `$CLAUDE_PROJECT_DIR` 환경변수는 세션 시작 타이밍에 따라 비어있을 수 있어 사용하지 않았습니다.

| Claude Code 이벤트 | 실행되는 hook | 하는 일 |
|---|---|---|
| `PreToolUse` (Bash) | `tool-guardian` | 위험한 셸 명령 감지/차단 |
| `PreToolUse` (Write\|Edit) | `tool-guardian` | 위험한 파일 조작 감지/차단 |
| `PostToolUse` (Write\|Edit) | `format-lint` | 파일 수정 후 자동 포맷팅/린트 |
| `UserPromptSubmit` | `log-prompt` | 사용자 프롬프트 로그 기록 |
| `SessionStart` | `session-start` | 세션 시작 로그 |
| `Stop` | `session-end` + `scan-secrets` | 세션 종료 로그 + 시크릿 유출 스캔 |

### 2. `.claude/hooks/lib/core.mjs` (3곳 수정)

로그 저장 경로와 기본 폴더명을 변경했습니다.

| 변경 전 | 변경 후 | 이유 |
|---|---|---|
| `.github/logs/${name}` | `.claude/logs/${name}` | 로그를 `.claude/` 아래에 저장 |
| `fallbackName = 'copilot'` | `fallbackName = 'claude'` | 기본 로그 폴더명 변경 |
| `getLogDir('copilot')` | `getLogDir('claude')` | 에러 로그 경로 변경 |

### 3. `.claude/hooks/lib/logging-hooks.mjs` (3곳 수정)

세션/프롬프트 로그 경로를 변경했습니다.

| 변경 전 | 변경 후 |
|---|---|
| `getLogDir('copilot')` (3곳) | `getLogDir('claude')` |

## 변경하지 않은 파일

| 파일 | 이유 |
|---|---|
| `.claude/hooks/hooks.json` | Copilot 전용 설정 파일. Claude Code가 읽지 않으므로 수정 불필요 |
| `.claude/hooks/run-hook.sh` | Node.js 경로를 찾아 실행하는 래퍼. 변경 없이 동작 |
| `.claude/hooks/run-hook.ps1` | Windows PowerShell용 래퍼. 변경 없이 동작 |
| `.claude/hooks/lib/tool-guardian.mjs` | `tool_name`/`tool_input` 형식을 이미 지원하여 수정 불필요 |
| `.claude/hooks/lib/tool-context.mjs` | `input.toolName ?? input.tool_name`으로 양쪽 호환 |
| `.claude/hooks/lib/format-lint.mjs` | 변경 불필요 |
| `.claude/hooks/lib/secrets-scan.mjs` | 변경 불필요 |
| `.claude/hooks/lib/process-utils.mjs` | 변경 불필요 |
| `.claude/hooks/lib/script-runtime.mjs` | 변경 불필요 |
| `.claude/hooks/scripts/*` | 변경 불필요 |
| `.claude/agents/*` | 변경 불필요 (Claude Code 에이전트로 활용 가능) |
| `.claude/skills/*` | 변경 불필요 (Claude Code 스킬로 활용 가능) |

## 로그 경로 변경

```
변경 전: .github/logs/copilot/
변경 후: .claude/logs/claude/
```

로그 파일 종류:
- `session.log` — 세션 시작/종료 기록
- `prompts.log` — 사용자 프롬프트 기록
- `tool-guardian.log` — 위험 명령 감지 기록
- `format-lint.log` — 포맷팅/린트 결과
- `scan.log` — 시크릿 스캔 결과
- `hook-errors.log` — hook 실행 에러

## 동작 원리

기존 스크립트가 수정 없이 재사용 가능한 이유:

1. **입력 호환**: `tool-context.mjs`가 Copilot(`toolName`) / Claude Code(`tool_name`) 양쪽 필드명을 모두 처리
2. **출력 호환**: `hookSpecificOutput.permissionDecision` 응답 포맷이 양쪽 동일
3. **실행 체인 동일**: 이벤트 발생 → stdin JSON 전달 → 셸 명령 실행 → stdout JSON 응답

```
Claude Code
  │ stdin: { "tool_name": "Bash", "tool_input": { "command": "rm -rf /" } }
  ▼
run-hook.sh → hook-runner.mjs → tool-guardian.mjs
  │
  ▼ stdout: { "hookSpecificOutput": { "permissionDecision": "deny", ... } }
Claude Code가 명령 차단
```
