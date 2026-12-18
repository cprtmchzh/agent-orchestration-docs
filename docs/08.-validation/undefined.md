# 테스트 및 평가 계획

Agent Workspace의 검증은 단순한 기능 동작 확인에 그치지 않고, **Workflow Runtime의 신뢰성, Windows/macOS 간 일관성, 실제 사용자 경험과 제품 가설이 성립하는지**까지 확인하는 것을 목표로 한다.

검증은 크게 Technical Test, Runtime Validation, Cross-platform Validation, Product Validation의 네 영역으로 구성한다.

***

### 1. 검증 구조

| 구분                            | 주요 대상                                               | 목적                         |
| ----------------------------- | --------------------------------------------------- | -------------------------- |
| **Technical Test**            | Schema, Compiler, IPC, Adapter, Persistence, Policy | 개별 구현과 시스템 경계의 정확성 검증      |
| **Runtime Validation**        | Workflow 실행, 병렬 처리, Retry, Resume, HITL             | 실제 실행 상황에서 상태와 복구 동작 검증    |
| **Cross-platform Validation** | Windows / macOS                                     | 공식 지원 OS에서 동일한 핵심 기능 동작 검증 |
| **Product Validation**        | Guidance, Workflow 이해, Progressive Control          | 제품의 핵심 사용 경험과 가설 검증        |

***

### 2. Technical Test

기술 테스트는 Unit → Contract → Integration → E2E 순서로 구성한다.

```
Unit Test
↓
Contract Test
↓
Integration Test
↓
E2E Test
```

#### Unit Test

개별 Module의 입력과 출력, 상태 전이, Validation Logic을 검증한다.

주요 대상:

* Canonical Workflow Schema
* Workflow Compiler
* Scheduler
* Provider Adapter
* Tool Adapter
* Persistence Logic
* Policy Engine
* Platform Adapter

#### Contract Test

Agent Workspace는 여러 Runtime 경계를 가지므로 Interface Contract를 별도 검증한다.

```
React ↔ Rust
Rust ↔ Node.js Sidecar
Runtime ↔ Provider
Runtime ↔ Tool
Runtime ↔ Persistence
```

Contract Test에서는 Schema, Event Type, Error Type, Serialization / Deserialization이 양쪽 구현에서 동일하게 해석되는지 확인한다.

#### Integration Test

여러 Module이 결합된 실제 실행 경로를 검증한다.

* Canonical Workflow 검증 → DAG Scheduler Runtime
* Runtime → Provider
* Runtime → Rust Tool Gateway
* Runtime → Persistence
* Approval → Resume
* Checkpoint → Recovery

#### E2E Test

사용자의 실제 행동을 기준으로 Desktop Application 전체 흐름을 검증한다.

```
Task / Guidance
→ Workflow Preview
→ Edit
→ Run
→ Approval / Error
→ Result / Artifact
→ Retry / Re-run
```

***

### 3. Runtime Validation

Runtime 검증은 단순한 정상 실행보다 **실패·중단·병렬 실행과 같은 실제 운영 상황**을 중심으로 한다.

주요 Scenario:

* Sequential Execution
* Fan-out
* Fan-in
* Parallel Execution
* HITL / Approval
* Step Failure
* Retry
* Partial Re-run
* Partial Input
* Checkpoint / Resume
* Crash Recovery

대표 검증 Scenario:

> 병렬 실행 중 하나의 Work Step이 실패하더라도 독립 Branch는 정상적으로 실행되고, 실패 Step을 Retry한 뒤 의존 관계가 충족되면 후속 Fan-in이 정상적으로 이어져야 한다.

자동 Retry는 동일 NodeRun에 새로운 Attempt로 기록되는지, 사용자 Retry·Resume·Partial Re-run 및 현재 단계의 승인 대기 이후 재개는 이전 Run을 변경하지 않고 새로운 Run과 재사용 관계를 생성하며 Attempt 순번(`sequence`)을 이어가는지 확인한다. 또한 승인 대기 중 독립 Branch가 끝까지 실행되는지, 거절 시 해당 Step만 제외하고 확보된 결과로 계속(최종 검토 도달 불가 시 Run 종료)되는지, 같은 실행 사슬에서 자동 수정 시 재승인을 묻지 않고 입력이 바뀌는 재실행에서는 다시 묻는지, 중복 결정이 거부되는지를 확인한다(상주 Sidecar 도입 후 같은 Run 내 대기 검증을 추가).

***

### 4. Security Validation

Security는 Runtime Validation과 함께 End-to-End로 검증한다.

주요 대상:

* Tool Registry (첫 범위는 파일 도구 중심)
* ALLOW / ASK / DENY
* File Scope (계획별 작업 폴더 기준 Rust 앱 수준 경로 제한; 사용자 폴더·OS Sandbox는 확장 범위)
* Shell / Browser Execution (확장 범위: Shell은 OS Sandbox 또는 격리 실행 환경 확보 후, Browser는 내부망 접근·세션 격리 설계 후 검증)
* Secret 보호 (OS 보안 저장소 보관, 실행 시 허용 목록 환경 변수 전달 및 상주 Sidecar 도입 후 요청 시 조회, 원문 미저장·Redaction)
* External Data Egress (첫 범위: 공급자 주소 허용 목록, 앱에 등록된 키 값, 개인키·잘 알려진 토큰 모양 검출; 4단계 데이터 분류는 확장 범위)
* Approval (등록 위험도·결정적 문맥 보정 판정, Rust 허가 판정 기준 확인)
* Security Audit Log

대표 흐름:

```
High-risk Tool Request
↓
Rust Tool Gateway
↓
Policy Engine
↓
WAITING_APPROVAL
↓
User Approve
↓
Resume
```

거부 또는 DENY된 작업은 실행되지 않아야 하며, 관련 Security Event는 일반 실행 Log와 구분하여 기록해야 한다.

***

### 5. Cross-platform Validation

MVP 공식 지원 대상은 **Windows와 macOS**다.

동일한 대표 Scenario를 두 운영체제에서 반복 실행하여 공통 Runtime과 Platform Adapter의 경계를 검증한다.

주요 항목:

* Application 설치 및 실행
* Workflow Load / Save
* Node.js Sidecar 실행
* Provider / Agent 실행
* Local File Tool 및 작업 폴더 경로 제한·OS 보안 저장소 (Shell / Browser Tool은 확장 범위)
* Permission / Approval
* Artifact 생성 및 Open
* Retry / Resume
* Crash Recovery
* Build / Package

Linux는 본 검증의 공식 대상에서 제외하고 이후 확장 범위로 유지한다.

***

### 6. Product Validation

Product Validation은 다음 질문을 기준으로 수행한다.

#### Q1. Task First

Workflow에 익숙하지 않은 사용자가 Node나 Agent 구조를 먼저 학습하지 않고 Task 또는 Guidance에서 업무를 시작할 수 있는가?

#### Q2. Workflow Understandability

사용자가 생성·제공된 Workflow의 주요 Step과 현재 실행 상태를 이해할 수 있는가?

#### Q3. Progressive Control

사용자가 동일한 Workflow에서 Auto 중심 사용부터 Model / Agent / Tool / HITL 등의 세부 제어까지 필요에 따라 확장할 수 있는가?

#### Q4. Reliable Continuation

Failure, Approval, Retry, Partial Re-run, Resume 상황에서도 업무 Context를 잃지 않고 실행을 계속할 수 있는가?

검증에는 기본 Planning / Research Workflow뿐 아니라 Reference 기반 Architecture Review와 Incident Response와 같은 복합 Workflow도 활용한다.

***

### 7. 평가 기준

정량 Benchmark를 과도하게 확대하지 않고 Scenario별 Acceptance Criteria를 중심으로 평가한다.

| 평가 영역              | 주요 기준                                            |
| ------------------ | ------------------------------------------------ |
| **실행 성공성**         | 정상 Workflow가 기대한 상태 전이와 결과로 완료되는가                |
| **복구 가능성**         | Retry / Resume / Crash Recovery가 상태 손실 없이 수행되는가  |
| **상태 이해**          | 사용자가 현재 실행 단계와 Attention / Failure 지점을 식별할 수 있는가 |
| **Workflow 이해**    | 주요 Step과 연결 관계를 사용자가 이해할 수 있는가                   |
| **Guidance 유용성**   | Reference 기반 Guidance가 업무 시작과 수행 구조 이해에 도움이 되는가  |
| **Cross-platform** | 동일 핵심 Scenario가 Windows/macOS에서 일관되게 동작하는가       |

최종 평가는 단일 수치보다 **대표 Scenario가 정의된 Acceptance Criteria를 충족하는지**를 중심으로 판단한다.
