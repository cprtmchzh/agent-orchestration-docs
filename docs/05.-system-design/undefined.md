# 시스템 아키텍처

Agent Workspace는 **Local-first Desktop Architecture**를 기본으로 한다. Workflow 실행과 로컬 시스템 접근은 Desktop 내부에서 수행하고, Central Cloud는 향후 Sync·Sharing·Organization 기능을 위한 확장 계층으로 분리한다.

{% hint style="info" %}
**핵심 원칙**

* Desktop Runtime은 Cloud 연결 없이도 핵심 Workflow를 실행할 수 있어야 한다.
* 제품의 Workflow 정의는 특정 실행기 내부 구조와 분리된 Canonical Workflow Schema로 관리한다.
* 자체 DAG Scheduler 기반의 Node.js Workflow Runtime이 Workflow Orchestration과 Agent 실행을 담당한다.
* Tauri / Rust Core는 로컬 시스템 접근과 보안 경계를 담당한다.
* MVP 공식 Desktop Platform은 **Windows와 macOS**로 한정한다.
* 공통 Application / Runtime 구조는 공유하고, OS 종속 Desktop UX와 Local Execution은 **Platform Adapter**로 분리한다.
* Provider, Tool, Persistence는 Adapter 계층으로 분리한다.
* Central Cloud는 MVP 핵심 실행 경로에 포함하지 않는다.
{% endhint %}

#### Overall Architecture

<figure><img src="https://780866224-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Ficef5WcFFtHdqvhkr2Nh%2Fuploads%2FhjET2fVSC5ehwV80Cwfj%2FChatGPT%20%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5%202026%E1%84%82%E1%85%A7%E1%86%AB%2010%E1%84%8B%E1%85%AF%E1%86%AF%206%E1%84%8B%E1%85%B5%E1%86%AF%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%2003_21_39.png?alt=media&#x26;token=1aa13630-1869-4c78-be31-c7e7fa3b1ebc" alt=""><figcaption></figcaption></figure>

### Layer Responsibility

#### React + TypeScript UI

사용자 인터랙션과 시각적 Workflow 편집을 담당한다.

주요 역할:

* Home / Task Input
* Workflow Preview
* Workflow Editor / Canvas
* Guidance / Custom Workflow UI
* Run 상태 표시
* HITL / Approval UI
* Result / Artifact Workspace
* Settings / Permission UI

UI 계층은 Workflow 실행 로직이나 로컬 시스템 권한을 직접 처리하지 않는다.

공통 Product UI는 React + TypeScript로 유지하며, Window Chrome, Shortcut, Native Menu 등 Desktop UX 차이가 필요한 영역만 UI Platform Adapter를 통해 Windows와 macOS 구현으로 분리한다.

### Application Layer

UI와 Runtime 사이에서 제품 수준의 Use Case를 조정한다.

주요 역할:

* Workflow 생성 / 수정 / 저장
* Run 생성
* Guidance → Custom Workflow 전환
* Validation 요청
* Runtime 실행 요청
* Result / Artifact 연결
* 사용자 입력과 Runtime 데이터 변환

### Canonical Workflow Schema

Workflow 정의는 특정 Runtime 구현에 종속되지 않는 제품 자체 Schema로 관리한다.

```
Canonical Workflow
        ↓
Workflow Validator
        ↓
DAG Scheduler / Runtime Executor
```

Workflow에는 Input / Work Step / Output Node와 Edge, 실행 설정을 포함한다.

실행기 내부 State, 스케줄링 큐 등 Runtime 구현 세부정보는 Canonical Schema에 포함하지 않는다.

### Node.js Workflow Runtime (DAG Scheduler)

자체 DAG Scheduler 기반의 Node.js Runtime이 Agent Workspace의 메인 Workflow Runtime이다.

주요 책임:

* Graph Execution
* Node Dependency
* Fan-out / Fan-in
* Parallel Execution
* Runtime State
* Retry
* Checkpoint / Resume
* HITL 대기
* Model / Agent Step 실행
* Tool Orchestration

OpenAI Agents SDK와 같은 별도 Agent Runtime을 핵심 실행 계층에 중첩하지 않는다. Provider별 SDK는 Adapter 내부 구현으로 사용할 수 있다.

### Provider Adapter

모델 Provider 차이를 Runtime에서 분리한다.

```
Provider Adapter
├─ OpenAI
├─ Anthropic
├─ Gemini
└─ Other / Local Provider
```

Workflow와 Workflow Runtime은 Provider별 SDK 세부 구현에 직접 의존하지 않는다.

### Tool Adapter

Tool 실행 방식을 공통 Interface 뒤로 분리한다.

```
Tool Adapter
├─ Local Tool
├─ MCP Tool
├─ External API Tool
└─ Browser Tool
```

Remote API / MCP 등은 해당 Adapter를 통해 연결한다.

로컬 시스템에 직접 영향을 주는 Tool은 Rust Tool Gateway를 통과한다.

### Tauri / Rust Core

Tauri / Rust Core는 Desktop의 **Local Execution Boundary이자 Security Boundary**다.

다음 작업은 Rust Core를 통해 수행한다.

* File read / write / move / delete
* Shell / CLI execution
* Process control
* OS resource access
* Secret / API key access
* Clipboard
* External application launch
* Local Browser Automation
* Local Persistence access

```
Node.js Workflow Runtime (DAG Scheduler)
   ├─ Tool Request
   │    ↓
   │  Rust Tool Gateway
   │    ↓
   │  Policy / Permission / Scope / Approval
   │    ↓
   │  Local Executor
   │
   └─ Persistence Request
        ↓
      Persistence Adapter
        ↓
      Rust Local Persistence Service
```

Agent Runtime이 로컬 File System이나 Shell에 직접 접근하지 않도록 한다. 첫 범위(MVP)에서는 계획별 작업 폴더에 대한 파일 도구와 Secret·Local Persistence를 중심으로 연결하며, Shell / CLI 실행은 OS 샌드박스 또는 격리 실행 환경 확보 후, Local Browser Automation은 내부망 접근·세션 격리 설계 후 확장 범위에서 연다.

### Platform Abstraction

MVP의 공식 지원 Desktop Platform은 **Windows와 macOS**다. Linux는 향후 확장 범위로 둔다.

```
Shared Product / Runtime
├─ React + TypeScript UI
├─ Canonical Workflow Schema
├─ Node.js Workflow Runtime (DAG Scheduler)
├─ Provider / Tool Adapter
└─ Rust Policy / Persistence
          ↓
     Platform Adapter
       ├─ Windows
       └─ macOS
```

Platform Adapter는 OS 차이를 흡수하는 경계다.

* UI Platform Adapter: Window Chrome, Shortcut, Menu, Native Desktop Interaction
* Rust Platform Adapter: File / Process / OS API, Local Executor, 앱 수준 작업 폴더 경로 제한 (향후 OS Sandbox Enforcement 확장), Platform Integration

Canonical Workflow와 Runtime Contract는 OS에 종속되지 않는다. 공통 Policy Engine이 동일한 정책 의미를 유지하고, 실제 OS별 집행 방식만 Platform Adapter가 담당한다.

### Persistence Architecture

로컬 저장은 두 계층으로 분리한다.

```
SQLite
→ Workflow / Run / NodeRun / Attempt
→ Checkpoint Metadata
→ Artifact / Source Metadata
→ Settings

Local File Storage
→ Generated Artifact
→ Imported File
→ Large Output
→ Temporary Execution File
→ Log
```

SQLite는 구조화된 상태와 메타데이터의 기본 Source of Truth로 사용하고, 실제 파일과 대용량 데이터는 Local File Storage에 저장한다.

Runtime은 Persistence Adapter를 통해 저장을 요청하고, 실제 Local Persistence 접근은 Rust Core 경계를 거친다.

### Execution Flow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as React UI
    participant APP as Application Layer
    participant RT as Node.js Workflow Runtime (DAG Scheduler)
    participant AD as Provider / Tool Adapter
    participant RC as Rust Core
    participant OS as Local System

    U->>UI: Run Workflow
    UI->>APP: Run Request
    APP->>RT: Validate & Execute
    RT->>AD: Model / Tool Request

    alt Remote Provider / API
        AD-->>RT: Remote Result
    else Local Tool
        AD->>RC: Tool Request
        RC->>RC: Policy / Scope / Approval
        RC->>OS: Execute
        OS-->>RC: Result
        RC-->>AD: Tool Result
        AD-->>RT: Result
    end

    RT-->>APP: Run State / Result
    APP-->>UI: UI State
```

### Local-first Runtime

MVP의 핵심 실행 경로는 다음과 같다.

```
Desktop
├─ Workflow Definition
├─ Runtime
├─ Local Tool Execution
├─ Persistence
└─ Artifact Management
```

Cloud 연결이 없어도 Workflow 생성·실행·Resume·Result 확인이 가능해야 한다.

### Central Cloud — Expansion

Central Cloud는 향후 확장 기능을 위한 선택적 계층이다.

주요 역할:

* Account / Identity
* Device Sync
* Workflow Sharing
* Team / Organization
* Shared Knowledge
* Policy / Permission Sync
* Metadata Sync
* Optional Artifact Sync
* Linux Desktop Support

```
Desktop Local Runtime
        ↓
     Sync Layer
        ↓
Central Cloud
```

Cloud는 MVP의 필수 Workflow Runtime으로 사용하지 않는다.

### MVP / Expansion Boundary

#### MVP

* React + TypeScript Desktop UI
* Tauri 2
* Canonical Workflow Schema
* Node.js Workflow Runtime (DAG Scheduler)
* Provider Adapter
* Tool Adapter
* Tauri / Rust Core
* SQLite
* Local File Storage
* Local-first Workflow Execution
* Permission / Approval / 앱 수준 작업 폴더 경로 제한 기본 구조 (계획별 작업 폴더 및 파일 도구 중심)
* Windows / macOS 공식 지원
* UI / Rust Platform Adapter

#### Expansion

* Runtime 프로세스 OS Sandbox (Windows / macOS OS 수준 격리)
* Shell 도구 (OS Sandbox 또는 격리 실행 환경 확보 후 개방)
* Browser 도구 (내부망 접근·세션 격리 설계 후 개방)
* 사용자 지정 작업 폴더 Scope 확장
* Central Cloud
* Account / Identity
* Multi-device Sync
* Team / Organization
* Shared Knowledge
* Organization Policy
* Optional Artifact Sync

세부 Domain Lifecycle은 **도메인 및 실행 모델**, 실제 Schema·Adapter·Persistence Contract는 **데이터 / 인터페이스 설계**, 권한·Policy·Sandbox 규칙은 **보안 및 권한 설계**에서 정의한다.
