# 최종 산출물 / 성공 기준

Agent Workspace의 최종 평가는 단순히 기능 목록을 구현했는지가 아니라, **사용자가 업무 목적에서 시작해 Workflow를 이해·실행·제어하고 실패와 위험 작업을 처리한 뒤 추적 가능한 결과를 얻을 수 있는 제품을 실제로 구현했는지**를 기준으로 한다.

***

### 1. 최종 산출물

| 구분                   | 산출물                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------- |
| **Product**          | Windows/macOS Agent Workspace Desktop Application                                         |
| **Workflow UX**      | Task Input, Guidance, Workflow Editor, Run UI, Result Workspace                           |
| **Workflow Runtime** | Canonical Workflow Compiler, LangGraph.js Runtime, Scheduler, Retry / Resume / Checkpoint |
| **Agent Execution**  | Model / Agent / Tool 실행, Provider Adapter, Tool Adapter                                   |
| **Local Core**       | Tauri/Rust Core, Local Tool Gateway, SQLite, Local File Storage                           |
| **Security**         | Policy Engine, Permission / Scope, Approval, Secret 관리, Security Audit                    |
| **Cross-platform**   | Windows/macOS Platform Adapter 및 실행 Build                                                 |
| **Cloud Expansion**  | Account / Workflow Sync / Sharing 중심 Cloud 연동 결과                                          |
| **Guidance**         | Reference 기반 대표 Provided Guidance                                                         |
| **Documentation**    | GitBook 기획·Workflow·System Design·Engineering·Project Plan·Validation 문서                  |
| **Validation**       | Technical / Runtime / Cross-platform / Product Scenario 검증 결과                             |
| **Presentation**     | 최종 발표자료, Demo Scenario, 시연 환경                                                             |

핵심 제품 산출물:

```
Agent Workspace Desktop App
+
Workflow Runtime
+
Local Security / Tool Execution
+
Reference-grounded Guidance
+
Windows / macOS
```

***

### 2. Advanced MVP 완료 기준

MVP는 단순 AI Workflow Demo가 아니라 다음 End-to-End 흐름이 실제 Application 안에서 동작해야 한다.

```
Task / Guidance
↓
Workflow Preview
↓
Workflow Edit
↓
Validation
↓
Run
↓
Model / Agent / Tool Execution
↓
HITL / Error / Retry
↓
Result / Artifact / Source
↓
Save / Partial Re-run
```

다음 Advanced Capability를 포함해야 한다.

* Fan-out / Fan-in / Parallel Execution
* Retry / Attempt
* Partial Re-run
* Checkpoint / Resume
* Crash Recovery
* Permission / Approval
* Local Tool
* Security Policy
* Runtime State / Error Handling

Guided 단계의 기본 Workflow 실행만 가능한 상태는 본 프로젝트의 MVP 완료로 보지 않는다.

***

### 3. 제품 성공 기준

#### Task First

사용자는 Node, Agent, Tool 구조부터 설계하지 않고 자연어 Task 또는 Provided Guidance를 통해 업무를 시작할 수 있어야 한다.

#### Understandable Workflow

사용자는 생성·제공된 Workflow의 주요 Step, 연결 관계, 현재 실행 상태를 확인할 수 있어야 한다.

#### Progressive Control

동일한 Workflow 안에서 다음 수준으로 제어 범위를 확장할 수 있어야 한다.

```
Auto 중심 사용
→ 선택적 직접 제어
→ Advanced Control
```

별도의 초급 / 중급 / 고급 Mode를 요구하지 않는다.

#### Reliable Execution

Failure 또는 실행 중단 이후에도 Retry, Partial Re-run, Resume, Crash Recovery를 통해 업무를 이어갈 수 있어야 한다.

#### Safe Local Execution

File, Shell, Process 등 Local System에 영향을 주는 작업은 Rust Tool Gateway와 Policy Engine을 통해 통제되어야 한다.

#### Traceable Result

실행 결과는 일회성 Chat Log로 끝나지 않고 다음 정보와 연결되어야 한다.

```
Run
├─ Result
├─ Artifact
├─ Source
└─ Execution History
```

***

### 4. 기술 성공 기준

다음 구조가 실제 Desktop Application에서 안정적으로 동작해야 한다.

```
React + TypeScript
↓
Tauri / Rust Core
↓
Node.js Runtime Sidecar
↓
LangGraph.js Runtime
↓
Provider / Tool
```

기술적으로 다음 조건을 충족해야 한다.

* Canonical Workflow Schema가 LangGraph 내부 구조와 독립적으로 유지된다.
* React ↔ Rust ↔ Sidecar Contract가 명시적으로 관리된다.
* Workflow와 Run 상태가 SQLite / Local Storage에 정상적으로 영속화된다.
* Checkpoint / Resume / Crash Recovery가 실제 실행에서 동작한다.
* Local Tool 요청은 Rust Security Boundary를 우회하지 않는다.
* 동일 핵심 Workflow가 Windows와 macOS에서 동작한다.

***

### 5. Cross-platform 성공 기준

공식 MVP 대상은 Windows와 macOS다.

양쪽 환경에서 최소 다음 Scenario가 성공해야 한다.

* Application 설치 및 실행
* Workflow 생성 / 저장 / 불러오기
* Model / Agent 실행
* Local Tool 실행
* Artifact 생성 및 열람
* Permission / Approval
* Retry / Resume
* Application 재실행 후 Recovery

Linux는 최종 MVP 성공 기준에 포함하지 않는다.

***

### 6. Cloud Expansion 성공 기준

Cloud는 Advanced Local MVP의 Core Success와 분리한다.

```
Advanced Local MVP
= Core Success

Cloud
= Expansion Success
```

최소 Cloud 검증 목표:

```
Device A
↓
Workflow Definition / Metadata Sync
↓
Central Cloud
↓
Device B
```

Local Runtime을 유지한 상태에서 Workflow Metadata와 Definition을 다른 Device로 동기화할 수 있는 경로를 실제로 검증한다.

Workflow Sharing까지 구현하는 것을 우선 목표로 하며, Team / Organization, Shared Knowledge, Policy Sync, Artifact Sync는 구현 수준에 따라 확장 검증 범위로 관리한다.

***

### 7. 최종 성공 정의

> **본 프로젝트의 성공은 단순히 여러 AI Model을 연결하는 Desktop Application을 구현하는 것이 아니라, 사용자가 업무 목적에서 시작하여 Reference 기반 Guidance를 통해 Workflow를 이해하고, 필요한 수준까지 실행을 제어하며, 실패·중단·위험 작업을 안전하게 처리한 뒤 추적 가능한 결과를 얻을 수 있는 Windows/macOS 기반 Agent Workspace를 실제로 구현하고 검증하는 것으로 정의한다.**

Cloud Expansion은 Local-first Advanced MVP의 독립성을 유지한 상태에서 **Multi-device Sync와 Workflow Sharing 가능성을 검증하는 것**을 목표로 한다.
