# 개발 규칙 및 주요 기술 결정

본 문서는 Agent Workspace 구현 시 코드베이스 전반에 적용할 Engineering 규칙과 품질 기준을 정의한다. 제품 동작과 Domain 의미는 Core / System Design 문서를 기준으로 하며, 이 문서에서는 구현 과정에서 일관되게 지켜야 할 규칙을 다룬다.

## Architecture Boundary

다음 경계를 유지한다.

```
React UI
→ Tauri IPC
→ Rust Core
→ Sidecar IPC
→ Node.js Runtime
```

* React는 Local File / Shell / Secret에 직접 접근하지 않는다.
* Sidecar는 Local System Action을 직접 수행하지 않고 Rust Tool Gateway에 요청한다.
* Rust Core는 Workflow Orchestration을 담당하지 않는다.
* Canonical Workflow Schema에 실행기 내부 필드를 저장하지 않는다.
* UI / Runtime / Rust는 내부 모듈을 직접 참조하지 않고 공통 Contract를 사용한다.

## Platform-specific Code

MVP 공식 지원 Platform은 Windows와 macOS다.

공통 Product / Runtime 코드를 우선하고 OS 차이는 Platform Adapter 내부로 제한한다.

```
X features/* 내부에 isWindows / isMac 분기 확산

O platform.openFile(...)
O platform.registerShortcut(...)
O PlatformExecutor trait / interface
```

* React Platform Code: `src/platform/windows`, `src/platform/macos`
* Rust Platform Code: `src-tauri/src/platform/windows`, `src-tauri/src/platform/macos`
* Workflow Schema / Runtime Contract / Policy Rule은 OS 독립적으로 유지한다.
* Linux는 MVP 공식 QA / Release 대상이 아니다.

## Schema / Contract

* Canonical Workflow, IPC Message, Runtime Event는 명시적 Schema를 가진다.
* TypeScript 경계는 Zod로 Runtime Validation한다.
* Rust 경계는 serde 기반 구조체로 검증한다.
* IPC Contract 변경 시 TypeScript와 Rust Contract Test를 함께 갱신한다.
* Library 교체가 Canonical Workflow Schema나 IPC Contract 변경으로 이어지지 않도록 한다.

## Error Handling

Error는 Category, Code, Retryable 여부, 사용자 메시지를 분리한다.

대표 Category:

```
PROVIDER
TOOL
VALIDATION
PERMISSION
NETWORK
TIMEOUT
PERSISTENCE
RUNTIME
USER_INPUT
```

Error Code는 문자열 기반으로 관리한다.

예:

```
PROVIDER_RATE_LIMIT
PROVIDER_TIMEOUT
TOOL_EXECUTION_FAILED
PERMISSION_DENIED
VALIDATION_FAILED
PERSISTENCE_WRITE_FAILED
RUNTIME_INTERNAL_ERROR
```

일시적 Provider / Network 오류만 제한적으로 자동 Retry한다. 기본 자동 Retry는 최대 2회이며 Retry-After가 있으면 우선 사용하고 그 외에는 Exponential Backoff를 적용한다.

파일 수정, 외부 POST, 메일 전송 등 Mutating Tool은 중복 실행 위험 때문에 기본적으로 자동 Retry하지 않는다.

내부 Error Detail과 사용자 표시 Message는 분리하고 Secret / Credential은 Error에 포함하지 않는다.

## Retry / Checkpoint

Retry, Attempt, Resume, Partial Re-run의 의미는 Core 정의를 그대로 사용한다.

Engineering 구현에서는 다음 원칙을 적용한다.

* 일시적 API 오류(429·5xx) 자동 Retry와 같은 Run 안의 Work Step 재실행은 동일 NodeRun에 새 Attempt를 생성해 기록한다(출력 계약 위반은 자동 Retry하지 않는다).
* 사용자 Retry·Resume·Partial Re-run과 현재 단계의 승인 대기 이후 재개는 기존 Run을 수정하지 않고 새 Run(parent_run_id 참조)을 생성하며, 다시 실행하는 노드의 Attempt sequence는 원본 기록에서 이어 센다(상주 Sidecar 도입 후 같은 Run 안에서 승인을 기다리는 방식을 추가한다).
* Checkpoint는 Node 완료, Approval 진입 등 안정된 실행 경계에서 저장한다.
* Token Stream / UI Progress마다 Checkpoint를 생성하지 않는다.
* Crash Recovery에서 결과가 불확실한 Mutating Action은 자동 재실행하지 않는다.

## Logging / Audit

Execution Log와 Security Audit Log는 분리한다.

### Execution Log

기본 기록:

* Run / NodeRun / Attempt 시작·종료
* Provider / Tool 호출 성공·실패
* Retry
* Error Code
* Duration
* Sanitized Metadata

Prompt / Response 전문, 파일 전체 내용, API Key, Authorization Header, Credential은 일반 로그에 기본 저장하지 않는다.

대용량 Runtime Log / stdout / stderr는 Local File에 저장하고 Run 연결에 필요한 핵심 Metadata는 SQLite에 저장한다.

### Security Audit Log

권한과 정책 판단을 추적한다.

```
run_id
node_run_id
tool_id
action
resource
capability / scope
decision
risk
approval
reason_code
timestamp
```

Debug Build에서도 Secret Redaction 규칙은 해제하지 않는다.

Log Rotation / Retention의 구체적인 수치는 설정 가능하게 두고 운영·테스트 결과에 따라 확정한다.

## Testing Strategy

테스트는 다음 네 계층으로 구분한다.

```
Unit
↓
Contract
↓
Integration
↓
E2E
```

### Unit

* Workflow Compiler
* Validation
* Dependency / Scheduler Logic
* Adapter Mapping
* Policy 관련 순수 로직

### Contract

TypeScript ↔ Rust 경계를 우선 검증한다.

* Canonical Schema
* NDJSON IPC
* Tool Request / Result
* Runtime Event

Contract Test는 필수 Merge Gate로 둔다.

### Integration

* DAG Validation / Scheduler → Runtime Executor → Adapter
* Sidecar → Rust Persistence
* Tool Adapter → Rust Gateway
* Provider Adapter Mapping

### E2E

실제 Tauri App의 대표 사용자 Flow를 검증한다.

* Workflow 생성 / 편집
* Run
* Runtime 상태 표시
* Approval
* Result / Artifact 생성

모든 세부 기능을 E2E로 덮기보다 Unit / Contract / Integration에서 대부분의 오류를 잡고 E2E는 핵심 Flow 중심으로 유지한다.

## Git / CI

Branch 전략은 단순한 GitHub Flow를 사용한다.

```
main
↑
feature/*
fix/*
```

PR Merge Gate:

* Lint / Format Check
* Type Check
* JS / TS Unit Test
* Contract Test
* Rust Test
* Build Check

main 또는 주요 통합 시 Integration / Desktop E2E를 수행한다.

Windows와 macOS는 각각 CI Build / Test 경로를 유지한다. Release 단계의 Installer 형식, Code Signing, macOS Notarization, Auto Update Channel은 별도 Release 정책에서 최종 확정한다.

고정 Coverage 수치를 목표로 삼기보다 Compiler, Contract, Policy, Persistence 등 실패 영향이 큰 핵심 로직의 테스트를 우선한다.

## Security Rules

* Secret 원문은 Workflow, Snapshot, Run, Log, Artifact, Cloud Sync에 저장하지 않는다.
* 모든 Local System Action은 Rust Tool Gateway를 통과한다.
* Policy Engine의 DENY를 하위 계층에서 우회하지 않는다.
* 도구 허가(1회·Run 동안·Workflow)의 판정 기준은 Rust가 가지며, 실행 기록의 승인 목록은 이력·표시용으로만 사용한다.
* Provider Request도 외부 전송 전 검사(첫 범위: 공급자 주소 허용 목록, 앱에 등록된 키 값, 개인키·잘 알려진 토큰 모양 검출; 4단계 분류는 확장 범위) 대상이다.
* Platform Adapter는 공통 Policy Decision을 집행하며 OS별로 정책 의미를 변경하지 않는다.

## 주요 기술 결정 요약

* Monorepo: pnpm Workspace
* Desktop: Tauri 2 + React + TypeScript
* Runtime Host: Node.js Sidecar
* Runtime: Custom DAG Scheduler (Node.js / TypeScript)
* IPC: Tauri Command / Channel + Sidecar NDJSON
* Workflow Source of Truth: Canonical Workflow Schema
* Persistence: SQLite + Local File Storage
* Secret: OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자, 개발용 CLI는 `.env` 유지)
* Canvas: React Flow
* Frontend State: Zustand
* Validation: Zod
* Official Platform: Windows / macOS
* OS 차이 처리: UI / Rust Platform Adapter
* Linux: Expansion
