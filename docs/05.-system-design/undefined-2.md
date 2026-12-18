# 데이터 / 인터페이스 설계

Agent Workspace의 데이터 / 인터페이스 설계는 **제품 독립적인 Workflow 정의**, **실행 기록**, **로컬 저장**, **Runtime Adapter**, **향후 Cloud Sync**를 분리하는 것을 기본 원칙으로 한다.

{% hint style="info" %}
**핵심 원칙**

* Workflow 정의는 특정 실행기 내부 구조와 분리된 Canonical Schema로 관리한다.
* Run / NodeRun / Attempt는 Workflow 정의와 독립된 실행 데이터로 저장한다.
* SQLite는 구조화된 상태와 메타데이터의 기본 Source of Truth로 사용한다.
* 실제 파일과 대용량 데이터는 Local File Storage에 저장한다.
* Provider, Tool, Persistence는 Adapter 계층으로 분리한다.
* Cloud는 Sync / Sharing / Organization 확장을 위한 선택적 계층이다.
{% endhint %}

#### Data & Interface Overview

```mermaid
flowchart TD
    CW[Canonical Workflow Schema]
    WR[Node.js Workflow Runtime]
    PA[Provider Adapter]
    TA[Tool Adapter]
    PEA[Persistence Adapter]
    RC[Tauri / Rust Core]
    DB[(SQLite)]
    FS[Local File Storage]
    MP[Model Providers]
    RT[Remote Tools - MCP / API]
    CLOUD[Central Cloud - Expansion]

    CW --> WR
    WR --> PA
    WR --> TA
    WR --> PEA
    PA --> MP
    TA --> RT
    TA --> RC
    PEA --> RC
    RC --> DB
    RC --> FS
    DB -. Sync Adapter .-> CLOUD
    FS -. Optional Artifact Sync .-> CLOUD
```

### Canonical Workflow Schema

Workflow는 제품 내부의 공통 실행 정의 포맷으로 저장한다.

```
Workflow
├─ id
├─ name
├─ description
├─ origin
│  ├─ guidance
│  ├─ generated
│  └─ custom
├─ lifecycle
│  ├─ temporary
│  └─ saved
├─ nodes[]
├─ edges[]
└─ metadata
```

생성 출처와 저장 상태를 분리한다.

* `guidance`: Provided Guidance 원본
* `generated`: 자연어 입력으로 생성된 Workflow
* `custom`: Guidance Customize 또는 Saved Workflow 편집 결과
* `temporary`: 실행 후 필요 시 저장하는 일회성 상태
* `saved`: Library에서 재사용 가능한 저장 상태

Node는 초기 범위에서 다음 세 종류만 사용한다.

```
Node
├─ Input Node
├─ Work Step Node
└─ Output Node
```

Work Step은 다음 실행 설정을 가진다.

```
Work Step
├─ id
├─ name
├─ prompt
├─ execution_mode
│  ├─ auto
│  ├─ model
│  └─ agent
├─ model_config
├─ agent_config
├─ tools[]
├─ hitl_policy
├─ input_ports[]
├─ output_ports[]
└─ output_persistence
```

Edge는 데이터 전달과 실행 Dependency를 함께 표현한다.

```
Edge
├─ id
├─ source_node
├─ source_port
├─ target_node
├─ target_port
└─ dependency
```

Workflow Schema에는 실행 상태나 실행기 내부 구현 필드를 포함하지 않는다.

```
Canonical Workflow
        ↓
Workflow Validator
        ↓
DAG Scheduler / Runtime Executor
```

### Run Data

실행 데이터는 다음 계층으로 관리한다.

```
Workflow
   ↓
Run
   ↓
NodeRun
   ↓
Attempt
```

#### Run

```
Run
├─ id
├─ workflow_id
├─ parent_run_id
├─ run_input
├─ run_snapshot
├─ status
├─ started_at
├─ completed_at
├─ result
├─ artifacts[]
└─ sources[]
```

`parent_run_id`는 Partial Re-run, 사용자 Retry, Resume, 확보된 결과로 계속 실행, 그리고 현재 단계의 승인 대기 이후 재개에서 원본 Run을 추적할 때 사용한다. 현재 단계의 승인 기록에는 승인자를 남기지 않고 결정과 시각만 실행 기록에 저장하며, 추후 도구 승인(정책 ASK)과 같은 기록 이름을 공유할 수 있도록 자리를 둔다(Security Audit Log는 정책 엔진·도구 승인 작업에서 도입). 도구 승인에서 1회·Run 동안·Workflow 허가의 판정 기준(Source of Truth)은 Rust가 직접 가지며, 실행 기록의 승인 목록은 이력·표시용으로만 사용한다.

#### NodeRun

```
NodeRun
├─ id
├─ run_id
├─ node_id
├─ status
├─ inputs
├─ outputs
├─ used_sources[]
├─ generated_artifacts[]
├─ attempts[]
├─ reused_from_node_run_id
├─ started_at
└─ completed_at
```

`reused_from_node_run_id`는 Partial Re-run, 사용자 Retry, Resume, 확보된 결과로 계속 실행, 승인 대기 이후 재개에서 이전 결과의 출처를 추적한다.

#### Attempt

```
Attempt
├─ id
├─ node_run_id
├─ sequence
├─ status
├─ started_at
├─ completed_at
├─ error
└─ execution_metadata
```

Retry 시 이전 Attempt와 원본 Run을 덮어쓰지 않는다. 같은 Run 내 자동 Retry·재실행은 동일 NodeRun에 새 Attempt를 추가하며, 사용자 Retry·Resume으로 생성된 새 Run에서 다시 실행하는 노드의 `sequence`는 원본 기록의 마지막 번호 다음부터 이어 센다.

### Local Persistence

```
SQLite
= 구조화된 상태 / 메타데이터

Local File Storage
= 실제 파일 / 대용량 데이터
```

#### SQLite

```
SQLite
├─ workflows
├─ runs
├─ node_runs
├─ attempts
├─ checkpoints
├─ artifacts_metadata
├─ sources_metadata
├─ execution_events
├─ security_events
├─ settings
└─ provider / tool metadata
```

Workflow Runtime의 실행 상태와 Checkpoint 저장도 Persistence Adapter를 통해 Tauri / Rust Core의 로컬 저장 경계를 거쳐 처리한다. 구조화된 Execution Event와 Security Audit Event는 SQLite에 저장하고, 대용량 stdout / stderr와 상세 파일 로그는 Local File Storage로 분리할 수 있다.

#### Local File Storage

```
Local File Storage
├─ generated files
├─ imported files
├─ large structured outputs
├─ temporary execution files
└─ logs
```

Artifact 실제 파일은 DB BLOB으로 저장하지 않고 파일 시스템에 저장한다.

```
Artifact Metadata
├─ id
├─ run_id
├─ generated_by_node_run_id (optional)
├─ type
├─ name
├─ file_path
├─ mime_type
├─ size
└─ created_at
```

Checkpoint의 큰 Payload나 파일 기반 중간 결과도 필요하면 Local File Storage로 분리한다.

### Provider Adapter

Provider Adapter는 모델 추론 계층을 추상화한다.

```
Provider Adapter
├─ OpenAI
├─ Anthropic
├─ Gemini
└─ Other / Local Provider
```

```
ModelRequest
├─ model
├─ messages
├─ system
├─ tools
├─ generation_options
└─ response_format
```

```
ModelResponse
├─ content
├─ tool_calls[]
├─ usage
├─ finish_reason
└─ metadata
```

개별 Provider SDK는 Adapter 내부 구현으로 사용한다.

### Tool Adapter

Tool Adapter는 외부 능력 실행을 추상화한다.

```
Tool Adapter
├─ Local Tool
│  └─ Rust Tool Gateway
├─ MCP Tool
├─ External API Tool
└─ Browser Tool
```

Runtime은 Tool 구현 방식과 무관하게 공통 Interface를 사용한다.

```
ToolRequest
├─ tool_id
├─ action
├─ arguments
├─ permission_context
└─ execution_context
```

```
ToolResult
├─ success
├─ output
├─ error
├─ artifacts[]
└─ metadata
```

로컬 시스템에 영향을 주는 Tool은 Rust Tool Gateway를 통과한다. 첫 범위(MVP)의 Local Tool은 계획별 작업 폴더 내 파일 도구 중심이며, Shell 도구는 OS 샌드박스 또는 격리 실행 환경 확보 후, Browser 도구는 내부망 접근·세션 격리 설계 후 확장 범위에서 연다. 또한 1회·Run 동안·Workflow 도구 허가의 판정 기준은 Rust가 가지며, 실행 기록의 승인 목록은 이력·표시용으로만 유지한다.

### Persistence Adapter

Runtime은 DB와 파일 시스템에 직접 접근하지 않고 Persistence Adapter를 사용한다.

```
Node.js Workflow Runtime
   ↓
Persistence Adapter
   ↓
Tauri / Rust Core
   ↓
SQLite / Local File Storage
```

이를 통해 Runtime과 실제 저장 구현을 분리한다.

### Cloud Sync Interface

Cloud는 Local Runtime 위에 붙는 선택적 Sync Layer로 설계한다.

```
SQLite / Local Storage
        ↓
Sync Adapter
        ↓
Central Cloud
```

주요 Sync 대상:

* Workflow Definition
* Run Metadata
* Artifact Metadata
* 선택적 Artifact File
* Shared Knowledge
* Policy / Permission Metadata

데이터별 기본 Sync 방향은 다음과 같다.

<table><thead><tr><th width="190.109375">데이터</th><th>기본 방향</th></tr></thead><tbody><tr><td>Workflow Definition</td><td>Full Sync 가능</td></tr><tr><td>Run Metadata</td><td>Metadata Sync 가능</td></tr><tr><td>Artifact</td><td>사용자 / 조직 정책에 따라 선택</td></tr><tr><td>API Key / Secret</td><td>Local Only</td></tr><tr><td>Local Path</td><td>Local Only 또는 Device-specific Metadata</td></tr></tbody></table>

Cloud 연결 여부와 관계없이 Core Workflow 실행은 Local Runtime에서 수행한다.

상세 JSON Schema, 실제 DB Table, Migration 전략, Adapter별 메서드, Cloud API Contract는 Engineering 단계에서 정의한다.
