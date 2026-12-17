# 추진 일정

Agent Workspace의 개발 기간은 **총 6개월**을 기준으로 한다.

일정은 초기 기술 위험을 빠르게 제거하고 Advanced MVP 확보에 가장 큰 비중을 둔 뒤, Cross-platform 안정화와 Cloud 확장, 최종 검증으로 이어지는 구조로 구성한다.

{% hint style="info" %}
**일정 원칙**

전체 약 6개월 중 약 3.5개월을 Advanced MVP 확보에 사용한다.

MVP 범위를 줄이는 대신 초기 PoC와 병렬 개발을 통해 일정 위험을 줄인다.
{% endhint %}

***

### 1. 6개월 Roadmap

<table><thead><tr><th width="120">기간</th><th width="265">Phase</th><th>주요 목표</th></tr></thead><tbody><tr><td><strong>1개월차</strong></td><td>Foundation &#x26; Intensive PoC</td><td>핵심 Architecture와 Runtime 기술 위험 검증</td></tr><tr><td><strong>2개월차</strong></td><td>Core Product Integration</td><td>Task → Workflow → Run → Result 통합</td></tr><tr><td><strong>3개월차</strong></td><td>Advanced MVP Completion</td><td>고급 실행 제어·복구·보안 기능 구현</td></tr><tr><td><strong>4개월차 초반</strong></td><td>Advanced MVP Completion</td><td>Advanced 기능 Integration 및 MVP 완성</td></tr><tr><td><strong>4개월차 후반</strong></td><td>Cross-platform Stabilization</td><td>Windows / macOS 안정화</td></tr><tr><td><strong>5개월차</strong></td><td>Cloud &#x26; Multi-device Expansion</td><td>Account / Sync / Sharing 중심 Cloud 연결</td></tr><tr><td><strong>6개월차</strong></td><td>Final Validation &#x26; Refinement</td><td>실제 Scenario 검증, 오류 수정, UX·성능·배포 완성</td></tr></tbody></table>

***

### 2. 일정 구조

```
Month 1
Foundation & Intensive PoC
        ↓
Month 2
Core Product Integration
        ↓
Month 3
Advanced MVP Development
        ↓
Month 4 - First Half
Advanced MVP Completion
        ↓
Month 4 - Second Half
Windows / macOS Stabilization
        ↓
Month 5
Cloud & Multi-device Expansion
        ↓
Month 6
Final Validation & Refinement
```

***

### 3. High-level WBS

<table><thead><tr><th width="60">WBS</th><th width="235">Work Package</th><th>주요 작업</th></tr></thead><tbody><tr><td><strong>1.0</strong></td><td>Foundation &#x26; PoC</td><td>Desktop Shell, Sidecar, IPC, Workflow Runtime, Persistence, Tool Gateway, Platform PoC</td></tr><tr><td><strong>1.1</strong></td><td>Desktop Foundation</td><td>Tauri / React / Rust 기본 구조 및 Application Shell</td></tr><tr><td><strong>1.2</strong></td><td>Runtime PoC</td><td>Sidecar, Canonical Schema, DAG 검증·Scheduler 실행</td></tr><tr><td><strong>1.3</strong></td><td>Integration PoC</td><td>IPC, Provider, Tool, SQLite, Checkpoint 연결 검증</td></tr><tr><td><strong>1.4</strong></td><td>Platform PoC</td><td>Windows / macOS 기본 Platform Adapter 검증</td></tr><tr><td><strong>2.0</strong></td><td>Core Product Integration</td><td>Task부터 Result까지 Core UX와 Runtime 통합</td></tr><tr><td><strong>2.1</strong></td><td>Workflow UX</td><td>Task Input, Preview, Editor, Guidance</td></tr><tr><td><strong>2.2</strong></td><td>Workflow Runtime</td><td>Compiler, Sequential, Parallel, Fan-out, Fan-in</td></tr><tr><td><strong>2.3</strong></td><td>Execution UI</td><td>Run State, Node State, Result Workspace</td></tr><tr><td><strong>2.4</strong></td><td>Persistence</td><td>Workflow, Run, Run Snapshot, Artifact 기본 저장</td></tr><tr><td><strong>3.0</strong></td><td>Advanced MVP</td><td>Controlled / Advanced Capability 통합</td></tr><tr><td><strong>3.1</strong></td><td>Execution Control</td><td>Model, Agent, Tool, HITL, Approval</td></tr><tr><td><strong>3.2</strong></td><td>Recovery</td><td>Retry, Attempt, Partial Re-run, Checkpoint, Resume</td></tr><tr><td><strong>3.3</strong></td><td>Scheduler</td><td>Concurrency, Runtime Event, Failure Handling</td></tr><tr><td><strong>3.4</strong></td><td>Security</td><td>Tool Gateway, Policy, Permission, Secret, Audit</td></tr><tr><td><strong>4.0</strong></td><td>Cross-platform Stabilization</td><td>Windows/macOS Adapter, Build, E2E, UX 안정화</td></tr><tr><td><strong>5.0</strong></td><td>Cloud Expansion</td><td>Identity, Workflow Sync, Multi-device, Sharing</td></tr><tr><td><strong>6.0</strong></td><td>Final Validation</td><td>Scenario Test, Bug Fix, Performance, UX, Release 준비</td></tr></tbody></table>

***

### 4. 주요 Milestone

<table><thead><tr><th width="250">Milestone</th><th width="125">목표 시점</th><th>완료 기준</th></tr></thead><tbody><tr><td><strong>M1. Technical Foundation</strong></td><td>1개월차</td><td>React → Rust → Sidecar → Runtime → Persistence 최소 실행 경로 검증</td></tr><tr><td><strong>M2. Core End-to-End</strong></td><td>2개월차</td><td>Task 입력부터 Result 확인까지 주요 UX 흐름 연결</td></tr><tr><td><strong>M3. Advanced MVP</strong></td><td>4개월차 전반</td><td>실행 제어·복구·Security를 포함한 MVP 범위 완료</td></tr><tr><td><strong>M4. Cross-platform Ready</strong></td><td>4개월차</td><td>Windows/macOS 핵심 기능 및 Build 안정화</td></tr><tr><td><strong>M5. Cloud Expansion</strong></td><td>5개월차</td><td>Workflow Sync / Sharing의 Cloud 확장 경로 확보</td></tr><tr><td><strong>M6. Final Release Candidate</strong></td><td>6개월차</td><td>대표 Scenario 검증 및 최종 시연 가능한 상태</td></tr></tbody></table>

***

### 5. 일정 운영 원칙

* Phase 간 경계는 완전히 분리하지 않고 필요한 기능은 병렬 개발한다.
* 초기 1개월은 구현량보다 기술 위험 제거에 높은 비중을 둔다.
* Advanced MVP 범위를 축소하여 일정을 맞추는 방식은 기본 전략으로 사용하지 않는다.
* Windows와 macOS 차이는 가능한 한 Platform Adapter에서 조기에 검증한다.
* Cloud 작업은 Local Runtime의 안정성을 해치지 않는 독립 확장 계층으로 진행한다.
* 6개월차에는 대규모 신규 기능 추가보다 Integration, Test, Bug Fix, UX 개선을 우선한다.
