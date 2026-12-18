# 기술 스택

Agent Workspace는 **Local-first Desktop Application**을 기준으로 기술 스택을 구성한다. 핵심 기술은 Workflow Orchestration, Local Execution, Persistence, Security Boundary에 집중하고, 제품 목적과 직접 관련이 낮은 인프라는 MVP에 포함하지 않는다.

{% hint style="info" %}
**기술 스택 원칙**

* Desktop Framework는 Tauri 2를 사용한다.
* MVP 공식 Desktop Platform은 **Windows와 macOS**로 한정하고 Linux는 확장 범위로 둔다.
* UI는 React + TypeScript로 구성한다.
* Workflow Runtime은 TypeScript 기반 자체 DAG Scheduler를 사용한다.
* Local Execution과 Security Boundary는 Rust Core가 담당한다.
* 구조화 데이터는 SQLite, 실제 파일과 대용량 데이터는 Local File Storage에 저장한다.
* Provider와 Tool은 Adapter 계층으로 추상화한다.
* Cloud는 MVP 필수 Runtime이 아니라 확장 계층으로 둔다.
{% endhint %}

#### Core Stack

<table><thead><tr><th width="210.421875">영역</th><th width="170.3984375">기술</th><th>역할</th></tr></thead><tbody><tr><td>Desktop Framework</td><td>Tauri 2</td><td>Windows / macOS Desktop Shell, Rust Core, Capability / Scope</td></tr><tr><td>Frontend</td><td>React</td><td>Desktop UI, Workflow Editor, Run / Result 화면</td></tr><tr><td>Language</td><td>TypeScript</td><td>Frontend 및 Node.js Runtime Sidecar / Application 계층</td></tr><tr><td>Local Core</td><td>Rust</td><td>Local Tool Gateway, Policy, Local Execution, Persistence Boundary</td></tr><tr><td>Platform Abstraction</td><td>UI / Rust Platform Adapter</td><td>Windows / macOS Desktop UX 및 OS Integration 분리</td></tr><tr><td>Workflow Runtime Host</td><td>Node.js Sidecar</td><td>UI와 분리된 장기 실행 Runtime Process</td></tr><tr><td>Workflow Runtime</td><td>Custom DAG Scheduler (TypeScript)</td><td>Graph 실행, Dependency, Parallel, 실패 격리, Retry, Checkpoint, HITL</td></tr><tr><td>Local DB</td><td>SQLite</td><td>Workflow / Run / NodeRun / Attempt 및 메타데이터 저장</td></tr><tr><td>File Storage</td><td>Local File System</td><td>Artifact, Import File, Large Output, Log</td></tr><tr><td>Secret Storage</td><td>OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)</td><td>Rust 기반 API Key / Secret 로컬 보안 저장 (개발용 CLI는 .env 유지)</td></tr><tr><td>External Tool Interface</td><td>MCP / API Adapter</td><td>외부 Tool 및 Service 연결</td></tr></tbody></table>

#### Desktop Framework

**Tauri 2**

Desktop Framework는 **Tauri 2**를 사용한다.

```
Tauri Desktop App
├─ WebView
│  ├─ React + TypeScript Shared UI
│  └─ UI Platform Adapter
│     ├─ Windows
│     └─ macOS
└─ Rust Core
   ├─ Local Tool Gateway
   ├─ Policy Engine
   ├─ Secret Manager
   ├─ Local Persistence Service
   └─ Platform Adapter
      ├─ Windows Local Executor / OS Integration
      └─ macOS Local Executor / OS Integration
```

Tauri의 Rust Core와 WebView UI를 분리해 UI 계층과 Local Security / Execution Boundary를 명확히 구분한다.

Tauri Capability / Scope는 플랫폼 수준 접근 제어에 사용하고, Agent Action의 실제 실행 허용 여부는 별도의 Rust Policy Engine에서 판정한다.

#### Frontend

**React + TypeScript**

React + TypeScript는 다음 영역을 담당한다.

* Home / Task Input
* Workflow Preview
* Visual Workflow Editor
* Node Inspector
* Guidance / Custom Workflow
* Run Status / Runtime Canvas
* HITL / Approval UI
* Result / Artifact Workspace
* Settings
* Windows / macOS Desktop UX Adapter

Frontend는 Local File System이나 Shell을 직접 실행하지 않는다. 공통 Product UI를 유지하고 OS별 Window Chrome, Shortcut, Menu 등 필요한 Desktop 차이만 Platform Adapter 내부에서 처리한다.

#### Workflow Runtime

**Custom DAG Scheduler (Node.js / TypeScript)**

메인 Workflow Runtime은 TypeScript로 직접 구현한 DAG Scheduler를 사용한다. (기존 `LangGraph.js`는 superstep 장벽과 예외 시 형제 중단 문제로 메인 실행기에서 제외)

주요 책임:

* Graph Execution
* Node Dependency
* Fan-out / Fan-in
* Parallel Execution
* Runtime State
* Retry
* Checkpoint / Resume
* HITL Wait / Resume
* Model / Agent Step
* Tool Orchestration

```
Canonical Workflow Schema
        ↓
Workflow Validator
        ↓
DAG Scheduler Runtime
```

제품의 Canonical Workflow Schema는 실행기 내부 표현과 분리해 저장한다.

OpenAI Agents SDK와 같은 별도 Agent Runtime은 메인 Runtime 위에 중첩하지 않는다.

#### Local Core

**Rust**

Rust Core는 로컬 시스템에 영향을 주는 실행과 보안 경계를 담당한다.

```
Rust Core
├─ Rust Tool Gateway
├─ Policy Engine
├─ Secret Manager
├─ Local Persistence Service
└─ Platform Adapter
   ├─ Windows
   │  └─ Local Executor / OS Integration
   └─ macOS
      └─ Local Executor / OS Integration
```

Rust Core를 통과하는 대표 작업:

* File read / write / move / delete
* Shell / CLI
* Process
* OS Resource
* Clipboard
* External Application
* Local Browser Automation
* Secret / API Key
* Local Persistence

첫 범위(MVP)에서는 계획별 작업 폴더에 대한 파일 도구와 Secret·Local Persistence를 중심으로 연결하며, Shell / CLI는 OS 샌드박스 또는 격리 실행 환경 확보 후, Local Browser Automation은 내부망 접근·세션 격리 설계 후 확장 범위에서 연다.

#### Provider Integration

Provider는 공통 Adapter를 통해 연결한다.

```
Provider Adapter
├─ OpenAI
├─ Anthropic
├─ Gemini
└─ Other / Local Provider
```

각 Provider의 공식 SDK 또는 API는 Provider Adapter 내부 구현으로 사용한다.

Workflow와 Runtime이 특정 Provider SDK의 Request / Response 구조에 직접 종속되지 않도록 한다.

#### Tool Integration

Tool은 Provider와 별도 계층으로 관리한다.

```
Tool Adapter
├─ Local Tool
│  └─ Rust Tool Gateway
├─ MCP Tool
├─ External API Tool
└─ Browser Tool
```

Local Tool은 Rust Core를 통과하며, MCP와 Remote API는 Adapter를 통해 연결한다. 첫 범위(MVP)의 Local Tool은 계획별 작업 폴더 내 파일 도구 중심이며, Shell 도구는 OS 샌드박스 또는 격리 실행 환경 확보 후, Browser 도구는 내부망 접근·세션 격리 설계 후 확장 범위에서 연다.

Tool 실행에는 Capability, Scope, Risk / Approval 정책을 적용한다.

#### Persistence

**SQLite**

SQLite는 MVP의 기본 Local Database다.

저장 대상:

* Workflow
* Run
* NodeRun
* Attempt
* Checkpoint Metadata
* Artifact / Source Metadata
* Execution Event
* Security Event
* Settings
* Provider / Tool Metadata

**Local File Storage**

파일 시스템에는 다음 데이터를 저장한다.

* Generated Artifact
* Imported File
* Large Structured Output
* Temporary Execution File
* Large Log / stdout / stderr

실제 Artifact 파일은 SQLite BLOB으로 저장하지 않고 파일 시스템에 두며 DB에는 메타데이터와 경로를 저장한다.

#### Secret Storage

**OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)**

API Key와 Secret은 **OS 보안 저장소(macOS 키체인, Windows 자격 증명 관리자)**에 저장하고 Rust가 읽고 쓴다. 개발용 CLI에서는 `.env`를 계속 사용한다.

```
Provider Config
     ↓
secret_ref
     ↓
Rust Secret Manager
     ↓
OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)
```

Workflow, Run, Log, Artifact, Cloud Sync에는 Secret 원문을 저장하지 않는다.

#### Cloud — Expansion

Central Cloud는 확장 범위다.

주요 용도:

* Account / Identity
* Device Sync
* Workflow Sharing
* Team / Organization
* Shared Knowledge
* Organization Policy
* Metadata Sync
* Optional Artifact Sync

Cloud Provider는 AWS 계열 인프라를 기준으로 확장 가능하게 설계하되, 세부 Service 구성은 Cloud 기능 범위가 구체화되는 단계에서 확정한다.

MVP Workflow 실행은 Cloud에 의존하지 않는다.

#### MVP에서 제외하는 인프라

초기 구현에는 다음 인프라를 기본 전제로 두지 않는다.

* Microservice Architecture
* Distributed Message Queue
* Kubernetes
* 별도 Local PostgreSQL Server
* Cloud-dependent Workflow Runtime

시스템의 기술적 깊이는 Workflow Runtime, Stateful Execution, Local Security Boundary, Persistence, Provider / Tool Abstraction에 집중한다.

### Platform 지원 범위

MVP의 공식 지원 대상은 **Windows와 macOS**다.

```
Shared Stack
├─ React + TypeScript
├─ Tauri 2
├─ Node.js Sidecar
├─ Custom DAG Scheduler Runtime
├─ Canonical Workflow Schema
└─ Rust Core
      ↓
Platform Adapter
├─ Windows
└─ macOS
```

Linux는 기술적으로 확장 가능하도록 경계를 유지하되 MVP 공식 지원·QA·배포 범위에서는 제외한다.

### Engineering 기본 라이브러리

아래 항목은 핵심 아키텍처가 아니라 구현 편의성을 위한 **교체 가능한 기본 선택**으로 사용한다.

<table><thead><tr><th width="210.2578125">영역</th><th width="260.10546875">기본 선택</th><th>용도</th></tr></thead><tbody><tr><td>Package Manager / Workspace</td><td>pnpm Workspace</td><td>Frontend, Runtime, Shared Package 관리</td></tr><tr><td>Frontend Build</td><td>Vite</td><td>React 개발 / Build</td></tr><tr><td>Workflow Canvas</td><td>@xyflow/react</td><td>Node / Edge 기반 Workflow Editor</td></tr><tr><td>Frontend State</td><td>Zustand</td><td>Editor / Runtime UI State</td></tr><tr><td>Schema / Validation</td><td>Zod 4</td><td>Canonical Schema, IPC, Runtime Event 검증</td></tr><tr><td>JS/TS Unit Test</td><td>Vitest</td><td>Frontend / Runtime 단위 테스트</td></tr><tr><td>React Component Test</td><td>Testing Library</td><td>UI Component / Interaction 테스트</td></tr><tr><td>Desktop E2E</td><td>WebdriverIO + Tauri Service</td><td>실제 Tauri App E2E</td></tr><tr><td>JS/TS Lint</td><td>ESLint</td><td>TypeScript / React 정적 검사</td></tr><tr><td>Format</td><td>Prettier</td><td>코드 포맷 통일</td></tr><tr><td>Node Runtime Log</td><td>Pino</td><td>Sidecar 구조화 로그</td></tr><tr><td>Rust SQLite</td><td>rusqlite</td><td>Rust Core의 SQLite 접근</td></tr><tr><td>DB Migration</td><td>rusqlite_migration</td><td>SQLite Schema Migration</td></tr><tr><td>Rust Serialization</td><td>serde + serde_json</td><td>IPC / Persistence JSON 변환</td></tr><tr><td>Rust Async</td><td>Tokio</td><td>Sidecar I/O 및 비동기 작업</td></tr><tr><td>Rust Error</td><td>thiserror + anyhow</td><td>Domain Error / Application Error</td></tr><tr><td>Rust Logging</td><td>tracing + tracing-subscriber</td><td>구조화 Event / Span Logging</td></tr><tr><td>Sidecar Process</td><td>tauri-plugin-shell</td><td>Node.js Sidecar 실행 및 stdin/stdout</td></tr><tr><td>Secret Storage</td><td>OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)</td><td>Rust를 통한 API Key / Secret 보관 (개발용 CLI는 .env 유지)</td></tr><tr><td>CI</td><td>GitHub Actions</td><td>Build / Test / Lint</td></tr><tr><td>Desktop Packaging</td><td>Tauri Bundler</td><td>Windows / macOS Packaging</td></tr></tbody></table>

#### 적용 원칙

* React Flow는 Workflow의 Source of Truth가 아니라 **Canvas View / Editor**로 사용한다.
* Zustand는 Persistent State가 아니라 **Frontend Projection State**로 사용한다.
* Zod는 TypeScript compile-time type을 대체하지 않고 **runtime boundary validation**에 사용한다.
* SQLite 접근은 Frontend에서 직접 수행하지 않고 Rust Persistence Service를 통해 수행한다.
* Sidecar와 Rust 간 NDJSON Protocol은 `serde_json` / Zod Schema로 양쪽 경계를 검증한다.
* Library 교체 시 Canonical Workflow Schema, IPC Contract, Persistence Contract를 변경하지 않는 것을 원칙으로 한다.

### IPC 구현 기본값

05에서 확정한 책임 구조를 실제 구현에서는 다음 방식으로 연결한다.

```
React WebView
   ↕ Tauri Command / Channel
Rust Core
   ↕ persistent stdin/stdout + NDJSON
Node.js Sidecar
```

* React → Rust 요청/응답: Tauri Command
* Rust → React Runtime 상태 전달: Tauri Channel
* Rust ↔ Node.js Sidecar: 장기 실행 stdin/stdout + NDJSON
* React와 Sidecar는 직접 통신하지 않는다.

Sidecar 트래픽이나 기능 복잡도가 증가하면 IPC Transport를 Local Socket으로 교체할 수 있도록 Message Contract와 Transport 구현을 분리한다.

### Provider / Secret 구현 기본값

Provider API 호출은 Node.js Sidecar의 Provider Adapter에서 수행한다.

```
Custom DAG Scheduler Runtime
   ↓
Provider Adapter
   ↓
secret_ref 요청 (상주 Sidecar 도입 후; 현재는 Runtime 실행 시 허용 목록 환경 변수 전달)
   ↓
Rust Secret Manager
   ↓
OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)
   ↓
Credential 사용 (상주 Sidecar 도입 후에는 요청 시 일시 사용)
   ↓
Provider API
```

* Provider SDK는 Sidecar 내부 Adapter에 둔다.
* API Key / Secret의 영구 저장 위치는 OS 보안 저장소(macOS 키체인, Windows 자격 증명 관리자)이며 Rust가 읽고 쓴다. 개발용 CLI는 `.env`를 계속 사용한다.
* Workflow / Run / Checkpoint / Log / Artifact에는 `secret_ref`만 저장한다.
* 현재(단발 실행 경로)는 Rust가 Runtime을 띄울 때 허용 목록으로 좁힌 환경 변수로 키를 넘기며, 상주 Sidecar 도입 후에는 요청할 때마다 Rust에서 받아 쓰는 방식으로 전환한다.
* Provider Request는 외부 전송 전 검사(첫 범위: 공급자 주소 허용 목록, 앱에 등록된 키 값, 개인키·잘 알려진 토큰 모양 검출; 4단계 데이터 분류는 확장 범위)의 적용 대상이다.

### 확정 / 후속 결정 구분

**확정**

* Tauri 2
* React + TypeScript
* Rust Core
* Node.js Runtime Sidecar
* Custom DAG Scheduler Runtime
* SQLite
* Local File Storage
* OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)
* Provider Adapter
* Tool Adapter
* MCP / External API Integration
* Local-first Architecture
* Windows / macOS Official Support
* Shared Stack + Platform Adapter

**후속 결정**

* Cloud Service 상세 구성
* Telemetry 외부 수집 여부
* Auto Update / Release Channel 정책
* Code Signing / Notarization 세부 운영
* 조직 기능 도입 시 Authorization Policy Engine
