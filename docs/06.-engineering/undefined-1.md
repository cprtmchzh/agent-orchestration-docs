# 구현 구조

Agent Workspace의 구현 구조는 **Core UX / System Design에서 확정된 제품 모델을 실제 코드와 Runtime에 매핑하는 Engineering 구조**를 정의한다. Canonical Workflow, Run / NodeRun / Attempt, Adapter, Rust Security Boundary의 의미는 상위 문서 결정을 그대로 사용하고 이 문서에서는 구현 경계와 모듈 책임만 구체화한다.

{% hint style="info" %}
**구현 원칙**

* 하나의 Monorepo에서 React UI, Node.js Runtime Sidecar, Rust Core를 관리한다.
* UI, Runtime, Rust Core는 서로의 내부 구현에 직접 의존하지 않고 Schema / Contract를 통해 연결한다.
* Canonical Workflow Schema는 제품 Workflow의 Source of Truth다.
* DAG Scheduler 내부 상태와 실행 큐는 Runtime 구현 세부사항으로 한정한다.
* Windows와 macOS의 차이는 Platform Adapter 내부로 제한한다.
{% endhint %}

## Repository / Module 구조

```
agent-workspace/
├─ apps/
│  ├─ desktop/
│  │  ├─ src/
│  │  │  ├─ app/
│  │  │  ├─ features/
│  │  │  ├─ components/
│  │  │  ├─ stores/
│  │  │  ├─ lib/
│  │  │  └─ platform/
│  │  │     ├─ windows/
│  │  │     └─ macos/
│  │  └─ src-tauri/
│  │     └─ src/
│  │        ├─ commands/
│  │        ├─ sidecar/
│  │        ├─ tools/
│  │        ├─ policy/
│  │        ├─ persistence/
│  │        ├─ secrets/
│  │        ├─ events/
│  │        └─ platform/
│  │           ├─ windows/
│  │           └─ macos/
│  └─ runtime-sidecar/
│     └─ src/
│        ├─ compiler/
│        ├─ runtime/
│        ├─ providers/
│        ├─ tools/
│        ├─ ipc/
│        └─ checkpoints/
├─ packages/
│  ├─ workflow-schema/
│  ├─ ipc-contracts/
│  └─ shared-types/
├─ tests/
│  ├─ contract/
│  ├─ integration/
│  └─ e2e/
└─ scripts/
```

pnpm Workspace 기반 Monorepo를 사용한다. `apps/desktop/src`는 React UI, `src-tauri`는 Rust Desktop Backend, `runtime-sidecar`(현재 저장소 `packages/agent-runtime`)는 Node.js 기반 자체 DAG Scheduler Runtime을 담당한다.

## Process Boundary

```
React WebView
   ↕ Tauri Command / Channel
Rust Core
   ↕ persistent stdin/stdout + NDJSON
Node.js Runtime Sidecar
```

* React → Rust 요청/응답: Tauri Command
* Rust → React Runtime 상태: Tauri Channel
* Rust ↔ Sidecar: persistent stdin/stdout + NDJSON
* React와 Sidecar는 직접 통신하지 않는다.
* Message Contract와 Transport 구현은 분리하여 추후 Local Socket으로 교체 가능하게 한다.

Rust Core는 Desktop Backend 진입점이자 Local Security / Execution Boundary다.

## Workflow Validation / Runtime Pipeline

```
Run Request
   ↓
Run Snapshot
   ↓
Canonical Schema & DAG Validation
   ↓
DAG Scheduler
   ↓
Runtime Executor
```

### DAG Validation & Scheduler

실행기는 Canonical Workflow(Run Snapshot)의 DAG 유효성을 검증한 뒤 준비된 Node를 스케줄러로 직접 실행한다.

* Input / Work Step / Output Node 변환
* Edge / Dependency 변환
* Fan-out / Fan-in 구성
* Node 실행 함수 Binding
* Graph Compile

Compiler는 Provider 호출, Tool 실행, DB 저장, UI Event 전달을 직접 담당하지 않는다.

Run은 현재 편집 중인 Workflow가 아니라 **Run Snapshot**을 기준으로 Compile한다.

## Runtime Components

```
Runtime Executor
├─ Workflow Compiler
├─ Dependency / Ready Resolver
├─ Runtime Event Mapper
├─ Provider Adapter
├─ Tool Adapter
├─ Checkpoint Adapter
└─ Scheduler
```

실행기 내부 상태와 이벤트를 제품 Domain 상태로 그대로 노출하지 않는다. Runtime Event Mapper가 공통 Runtime Event로 변환하고 Run / NodeRun / Attempt가 제품 실행 상태의 Source of Truth가 된다.

## Runtime Event

Runtime Event는 두 종류로 구분한다.

```
Persistent Event
→ 실행 이력·복구·감사에 필요한 Event

Transient Event
→ Progress / Streaming 등 UI 표시 전용 Event
```

Persistent Event는 Run 단위 `sequence`를 사용해 순서를 보존한다. Content Delta, Token Stream, 세부 Progress와 같은 고빈도 Event는 기본적으로 DB에 영속화하지 않고 Tauri Channel을 통해 UI에 전달한다.

## Persistence

SQLite는 구조화된 상태와 메타데이터를 저장하고 실제 Artifact와 대용량 데이터는 Local File Storage에 저장한다.

### SQLite

```
workflows
runs
node_runs
attempts
checkpoints
artifacts
sources
execution_events
security_events
settings
```

Workflow Definition과 Run Snapshot은 Canonical JSON 중심으로 저장한다.

```
workflows.definition_json
runs.run_input_json
runs.run_snapshot_json
```

Run / NodeRun / Attempt / Event는 조회와 상태 추적이 필요한 실행 데이터이므로 별도 Record로 관리한다.

### Local File Storage

```
AgentWorkspaceData/
├─ artifacts/{run_id}/
├─ imports/
├─ temp/
└─ logs/
```

Artifact 실제 파일은 SQLite BLOB으로 저장하지 않고 File Storage에 두며 DB에는 Metadata와 Storage Path를 저장한다.

## Checkpoint Adapter

Runtime Checkpoint 저장은 Runtime 내부 DB에 직접 기록하지 않는다.

```
Workflow Runtime
   ↓
Checkpoint Adapter
   ↓ IPC
Rust Persistence Service
   ↓
SQLite
```

Checkpoint는 Resume / Crash Recovery를 위한 Runtime Persistence다. Run Snapshot과 역할을 분리한다.

## Tool Interface

Runtime은 Tool 구현 방식과 무관한 공통 Contract를 사용한다.

```
Tool Request
   ↓
Tool Registry
   ├─ Local → Rust Tool Gateway
   ├─ MCP → MCP Adapter
   └─ Remote → API Adapter
```

Local Tool은 Rust Core의 Policy / Scope / Approval을 반드시 통과한다. Runtime은 Rust 내부 File / Shell / Process 구현을 직접 참조하지 않는다. 첫 범위(MVP)의 Local Tool은 계획별 작업 폴더 내 파일 도구 중심이며(Shell·Browser 도구는 선행 보안 조건 확보 후 확장 범위), 1회·Run 동안·Workflow 도구 허가의 판정 기준은 Rust가 가지고 실행 기록의 승인 목록은 이력·표시용으로만 사용한다.

Tool Contract는 Request ID, Run / NodeRun Context, Tool ID, Input, Result, Error, Metadata를 중심으로 구성하고 Zod / serde 경계 검증을 적용한다.

## Provider Adapter

```
Workflow Runtime
   ↓
Provider Adapter
   ├─ OpenAI
   ├─ Anthropic
   ├─ Gemini
   └─ Other / Local
```

Provider별 SDK Request / Response와 Streaming Event는 Adapter 내부에서 공통 Provider Contract로 정규화한다.

Provider 호출은 Node.js Sidecar에서 수행하며 API Key 원문은 영구 저장하지 않는다.

```
Provider Adapter
   ↓ secret_ref
Rust Secret Manager
   ↓
OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)
```

Workflow / Run / Checkpoint / Log / Artifact에는 `secret_ref`만 유지한다. 현재는 Rust가 Runtime을 띄울 때 허용 목록으로 좁힌 환경 변수로 키를 넘기며, 상주 Sidecar 도입 후에는 요청할 때마다 받아 쓰는 방식으로 전환한다(개발용 CLI는 `.env` 유지).

## Scheduler / Concurrency

Run 내부의 단계 Scheduler는 Node.js Sidecar 내부에서 동작하며, 여러 Run의 동시 실행 제어는 호스트(Rust Core) 정책으로 관리한다. 별도 Message Queue나 분산 Scheduler는 MVP에 두지 않는다.

```
Dependency 완료
   ↓
Ready Queue
   ↓
Concurrency Slot
   ↓
Node 실행
```

기본 정책:

* Ready Queue는 MVP에서 FIFO
* Dependency가 없는 Node는 병렬 실행
* 초기 안전 기본값은 동시 Run 2개(호스트 정책, Sidecar 프로세스당 실행 1개), Run당 Work Step 4개(Runtime 설정 범위 1~8)
* Provider별 Concurrency / Rate Limit은 Adapter 단위로 별도 제어
* WAITING\_APPROVAL 상태는 실행 Slot을 점유하지 않는다.
* Mutating Local Tool은 Workspace / Resource 충돌을 확인하고 필요 시 직렬화한다.
* Pause는 신규 Dispatch를 중단하고, Cancel은 가능한 Provider / Tool에 Best-effort Abort를 전달한다.

동시 실행 수는 제품 고정 규칙이 아니라 설정 가능한 Runtime 기본값으로 둔다.

## Platform Adapter

MVP 공식 지원 Platform은 Windows와 macOS다.

```
Shared Application / Runtime
        ↓
Platform Interface
   ┌────┴─────┐
Windows     macOS
```

### UI Platform Adapter

* Window Chrome
* Keyboard Shortcut
* Native Menu / Context Menu
* Desktop-specific Interaction

### Rust Platform Adapter

* File / Process / OS API
* Local Executor
* 앱 수준 작업 폴더 경로 제한 (Runtime 프로세스 OS Sandbox는 확장 범위)
* Native Integration

공통 Feature, Canonical Workflow, Runtime, Policy Rule에는 OS 분기를 넣지 않는다. Linux는 향후 Platform Adapter 추가로 확장 가능한 구조만 유지한다.
