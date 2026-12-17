# 팀 역할

Agent Workspace는 4인 개발팀을 기준으로 **1명의 Architecture / Runtime Lead와 3명의 영역 Owner** 구조로 역할을 분담한다.

단순히 Frontend / Backend / Agent를 독립적으로 나누기보다, 프로젝트의 기술적 Critical Path를 담당하는 Lead가 전체 Contract와 Integration을 관리하고 각 Owner가 자신의 영역을 독립적으로 구현하는 형태를 사용한다.

{% hint style="info" %}
개발 역량 차이를 고려하여 **가장 숙련된 개발자를 Architecture / Runtime Lead에 배치**한다.

Lead는 별도의 관리 전담 역할이 아니라 핵심 Runtime을 직접 구현하는 Technical Lead다.
{% endhint %}

***

### 1. 역할 구성

<table><thead><tr><th width="260">역할</th><th>주요 책임</th></tr></thead><tbody><tr><td><strong>Architecture / Runtime Lead</strong></td><td>전체 Architecture, Canonical Workflow Schema, DAG 검증, Workflow Runtime(DAG Scheduler), Retry/Resume, Runtime Contract, Integration, 핵심 PR Review</td></tr><tr><td><strong>Frontend / Desktop UX</strong></td><td>React UI, Workflow Editor, Run UI, Result/Artifact UI, Desktop Interaction, UI Platform Adapter</td></tr><tr><td><strong>Core / Platform</strong></td><td>Tauri/Rust Core, IPC, SQLite, Local Persistence, Tool Gateway, Policy/Security, Local Tool, Platform Adapter, Cloud 연동 기반</td></tr><tr><td><strong>Agent / AI Execution</strong></td><td>Provider Adapter, Model/Agent 실행, Tool Calling, Prompt/Context 구성, Structured Output, Guidance 연동, AI 실행 품질 검증</td></tr></tbody></table>

***

### 2. Architecture / Runtime Lead

프로젝트의 가장 복잡한 실행 구조와 영역 간 Integration을 담당한다.

주요 책임:

* Canonical Workflow Schema
* Workflow Compiler
* Node.js Workflow Runtime (DAG Scheduler)
* Run / NodeRun / Attempt
* Dependency Scheduling
* Fan-out / Fan-in
* Parallel Execution
* Retry / Partial Re-run
* Checkpoint / Resume
* Runtime Event Contract
* 전체 Architecture Integration
* 핵심 PR Review

Lead의 역할은 다른 팀원의 구현을 대신하는 것이 아니라, 각 영역이 독립적으로 개발될 수 있도록 **Contract와 Boundary를 먼저 정의하고 Integration Risk를 관리하는 것**이다.

***

### 3. Frontend / Desktop UX

사용자가 Workflow를 만들고 실행 상태와 결과를 이해할 수 있도록 Desktop Product Experience를 구현한다.

주요 책임:

* Home / Task Input
* Workflow Preview
* Visual Workflow Editor
* Node Inspector
* Runtime State 표시
* HITL / Approval UI
* Error / Retry UX
* Result Workspace
* Artifact / Source UI
* Settings
* Windows / macOS UI Platform Adapter

Frontend는 Runtime 내부 구현을 직접 관리하지 않고, Runtime Event Contract를 통해 상태를 표현한다.

***

### 4. Core / Platform

Local Desktop 환경에서 실제 시스템 자원과 Persistence를 담당하는 **Trust / Platform Boundary**를 구현한다.

주요 책임:

* Tauri / Rust Core
* React ↔ Rust IPC
* Rust ↔ Node.js Sidecar Process 관리
* SQLite Persistence
* Local File Storage
* Rust Tool Gateway
* File / Shell / Process 실행
* Permission / Scope
* Deterministic Policy Engine
* Secret 관리
* Security Audit
* Windows / macOS Platform Adapter

Cloud 확장 단계에서는 Local Persistence와 Central Cloud 사이의 Sync Layer 및 Cloud Integration의 Primary Owner 역할도 담당한다.

***

### 5. Agent / AI Execution

각 Work Step 내부에서 Model, Agent, Tool이 실제로 어떻게 작업을 수행하는지 담당한다.

주요 책임:

* Provider Adapter
* Model Execution
* Agent Loop
* Tool Calling
* Tool Adapter
* Prompt / Context Assembly
* Structured Output
* Guidance 실행 연결
* Provider별 차이 처리
* AI 실행 품질 검증

Runtime Lead가 **어떤 Step을 언제 실행할지**를 담당한다면, Agent / AI Execution은 **해당 Step 내부에서 AI가 어떻게 작업을 수행할지**를 담당한다.

***

### 6. 공동 설계 영역

역할은 나누되 핵심 Boundary를 한 명에게만 의존하지 않는다.

<table><thead><tr><th width="280">공동 설계 대상</th><th>주요 참여 역할</th></tr></thead><tbody><tr><td><strong>Canonical Workflow Schema</strong></td><td>Architecture / Runtime Lead + Agent / AI + Core / Platform</td></tr><tr><td><strong>Runtime Event Contract</strong></td><td>Architecture / Runtime Lead + Frontend</td></tr><tr><td><strong>IPC Contract</strong></td><td>Architecture / Runtime Lead + Core / Platform</td></tr><tr><td><strong>Tool Contract</strong></td><td>Agent / AI + Core / Platform</td></tr><tr><td><strong>Artifact / Persistence Contract</strong></td><td>Architecture / Runtime Lead + Frontend + Core / Platform</td></tr><tr><td><strong>Security-sensitive Execution</strong></td><td>Architecture / Runtime Lead + Core / Platform + Agent / AI</td></tr></tbody></table>

***

### 7. 협업 원칙

Lead에게 모든 복잡한 구현이 집중되면 전체 일정의 병목이 될 수 있어 다음 원칙을 적용한다.

```
Lead
Contract / Boundary 정의
        ↓
각 Owner
독립 구현
        ↓
Cross Review
        ↓
Integration
```

* 각 영역은 Primary Owner를 명확히 지정한다.
* 핵심 Contract는 관련 역할이 함께 검토한다.
* 다른 영역의 내부 구현에 직접 의존하는 대신 Contract를 통해 연결한다.
* 기능 완료보다 End-to-End Integration을 우선한다.
* 핵심 PR은 최소 1명 이상의 Cross Review를 거친다.
* 팀원 전체가 PoC, Integration Test, 최종 Scenario 검증에 참여한다.

이 구조를 통해 개발 역량 차이를 활용하면서도 특정 인원에게 모든 구현과 Integration이 집중되는 문제를 줄인다.
