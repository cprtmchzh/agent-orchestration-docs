# 단계별 개발 계획

Agent Workspace의 개발은 **6개의 Phase**로 구분한다.

각 Phase는 별도의 제품 버전을 의미하지 않으며, 최종적으로 Advanced 수준의 MVP와 이후 Cloud 확장까지 연결하기 위한 구현 순서를 나타낸다.

```mermaid
flowchart LR
    P1["Phase 1<br/>Foundation & Intensive PoC"]
    P2["Phase 2<br/>Core Product Integration"]
    P3["Phase 3<br/>Advanced MVP Completion"]
    P4["Phase 4<br/>Cross-platform Stabilization"]
    P5["Phase 5<br/>Cloud & Multi-device Expansion"]
    P6["Phase 6<br/>Final Validation & Refinement"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6
```

***

### Phase 1. Foundation & Intensive PoC

핵심 Architecture와 기술 연결부를 작은 단위로 검증한다.

이 단계에서는 UI 완성도보다 **전체 기술 경로가 실제 Desktop Application에서 동작할 수 있는지 확인하는 것**을 우선한다.

주요 범위:

* Tauri 2 + React + TypeScript 기본 Desktop Shell
* Rust Core 기본 구조
* Node.js Runtime Sidecar 실행
* Rust ↔ Sidecar IPC
* Canonical Workflow Schema 검증
* 자체 DAG Scheduler 기반 최소 Workflow 실행
* Provider 호출
* Local Tool 요청 경로
* SQLite Persistence 연결
* Checkpoint 기본 구조
* Windows / macOS Platform Adapter 검증

대표 최소 실행 경로:

```
React UI
→ Rust Core
→ Node.js Sidecar
→ Workflow Runtime (DAG Scheduler)
→ Provider / Tool
→ Persistence
```

**완료 기준**

핵심 기술 요소가 개별 Demo가 아니라 하나의 최소 End-to-End 실행 경로에서 연결된다.

***

### Phase 2. Core Product Integration

Phase 1의 PoC 결과를 실제 제품 구조로 통합한다.

사용자가 업무를 입력하고 Workflow를 실행한 뒤 결과를 확인할 수 있는 **Core Product Flow**를 구현한다.

```
Task Input
→ Workflow Draft / Guidance
→ Preview
→ Workflow Editor
→ Validation
→ Run
→ Runtime Status
→ Result Workspace
```

주요 범위:

* Home / Task Input
* Workflow Draft / Preview
* Provided Guidance 실행
* Input / Work Step / Output
* Visual Workflow Editor
* Canonical Workflow Schema
* Workflow Compiler
* Sequential Execution
* Fan-out / Fan-in
* 기본 Parallel Execution
* Model / Agent / Tool 실행
* Run / NodeRun
* Runtime 상태 표시
* 기본 Result / Artifact
* Workflow Save / Reuse
* Run Input / Run Snapshot
* 기본 Validation

**완료 기준**

주요 사용자 시나리오가 UI부터 Runtime, Result까지 하나의 Application 안에서 End-to-End로 수행된다.

***

### Phase 3. Advanced MVP Completion

Core Product 위에 고급 실행 제어, 복구, 보안 기능을 통합하여 **최종 MVP 범위**를 완성한다.

주요 범위:

#### Execution Control

* Execution Auto / Model / Agent
* Model / Agent / Tool 직접 선택
* HITL Policy (현재 단계는 요청에 개입을 명시한 Step 실행 전 승인 우선, Risk-based 개입은 Security 단계에서 확장)
* Approval (Step 실행 전 승인: 승인 대기 기록 후 새 Run으로 이어서 실행, 상주 Sidecar 도입 후 같은 Run 내 대기 추가)
* Partial Input

#### Runtime Reliability

* Retry
* Attempt History
* Partial Re-run
* Checkpoint / Resume
* Crash Recovery
* Scheduler / Concurrency
* Runtime Event
* Error Handling

#### Result / Traceability

* Artifact 관리
* Source / Evidence
* Run Detail
* 이전 Output 재사용 관계

#### Security

* Rust Tool Gateway (첫 범위는 계획별 작업 폴더 내 파일 도구 중심; Shell·Browser 도구는 선행 보안 조건 확보 후 확장 범위)
* Deterministic Policy Engine
* Capability / Scope / Risk (도구 동작에 등록된 위험도 + 결정적 문맥 보정; 단계 지시문으로 위험을 짐작하지 않음)
* Permission / Approval (도구 승인·정책 ASK, Risk-based 개입, 4단계 승인 범위 확장 — 1회·Run 동안·Workflow 허가 기준은 Rust 보유, 실행 기록 승인 목록은 이력·표시용; Step 승인과 대기 상태·기록 구조 공유)
* Secret 관리 (OS 보안 저장소 — macOS 키체인·Windows 자격 증명 관리자, Rust 읽기/쓰기, 개발용 CLI는 `.env` 유지; 현재는 실행 시 허용 목록 환경 변수 전달, 상주 Sidecar 도입 후 요청 시 조회로 전환)
* 작업 폴더 경로 제한 (계획별 작업 폴더에 대한 Rust 앱 수준 경로 검사; 사용자 폴더, Runtime 프로세스 OS Sandbox, Shell·Browser 도구는 확장 범위)
* External Data Policy (첫 범위: 공급자 주소 허용 목록, 앱에 등록된 키 값, 개인키·잘 알려진 토큰 모양 검출; `PUBLIC`·`INTERNAL`·`SENSITIVE`·`SECRET` 4단계 분류는 확장 범위)
* Security Audit (정책 판단·도구 승인 감사 로그; 현재 Step 승인 단계에서는 승인자 없이 결정·시각만 실행 기록에 저장)

**완료 기준**

Guided 기능뿐 아니라 Controlled 및 Advanced 기능까지 하나의 Workflow 경험에서 동작하며, 실패·중단·위험 작업까지 복구 및 통제 가능한 MVP가 완성된다.

***

### Phase 4. Cross-platform Stabilization

Advanced MVP를 Windows와 macOS의 공식 지원 환경에서 안정화한다.

공통 Product / Runtime 구조는 유지하고 OS 차이는 Platform Adapter에 격리한다.

```
Shared Product / Runtime
        ↓
Platform Adapter
├─ Windows
└─ macOS
```

주요 범위:

* Windows Platform Adapter
* macOS Platform Adapter
* OS별 File / 작업 폴더 경로 제한 / OS 보안 저장소 차이 (Process·Shell 격리는 확장 범위)
* Window / Shortcut / Native Menu
* Platform Permission 차이
* Windows/macOS Build
* Contract / Integration / E2E Test
* Crash Recovery 검증
* Performance 및 UI/UX 안정화

Linux는 MVP 공식 지원 대상이 아니라 이후 확장 대상으로 유지한다.

**완료 기준**

동일한 Workflow 정의와 Runtime Contract를 사용하여 Windows와 macOS에서 핵심 기능이 일관되게 동작한다.

***

### Phase 5. Cloud & Multi-device Expansion

Local-first 구조를 유지하면서 Central Cloud를 연결한다.

Cloud는 Agent Runtime을 대체하지 않고 **Sync, Sharing, Organization Capability**를 제공한다.

우선 확장 순서는 다음과 같다.

```
Account / Device Identity
↓
Workflow Metadata Sync
↓
Workflow Definition Sync
↓
Multi-device Sync
↓
Workflow Sharing
↓
Team / Organization
↓
Shared Knowledge / Policy
↓
Optional Artifact Sync
```

주요 범위:

* Account / Identity
* Device 식별
* Workflow Metadata Sync
* Workflow Definition Sync
* Multi-device 상태 동기화
* Workflow Sharing
* Team / Organization 기반 구조
* Shared Knowledge / Policy 확장 기반
* Optional Artifact Sync

Artifact는 용량과 민감정보 문제를 고려하여 전체 자동 동기화를 기본값으로 하지 않는다.

**완료 기준**

Local Workflow Runtime을 유지하면서 여러 기기 또는 사용자 간 Workflow 관리가 가능한 Cloud 확장 경로를 검증한다.

***

### Phase 6. Final Validation & Refinement

전체 시스템을 실제 Workflow Scenario로 검증하고 제품 완성도를 높인다.

주요 검증 대상:

* Provided Guidance
* Generated Workflow
* Custom Workflow
* Parallel / Fan-in Workflow
* HITL / Approval
* Failure / Retry
* Partial Re-run
* Resume / Crash Recovery
* Local Tool / Permission
* Windows / macOS
* Cloud Sync

대표 고난도 Scenario로 Architecture Review, Incident Response 등 Reference 기반 Workflow를 활용하여 제품 구조가 복잡한 업무에도 유지되는지 확인한다.

최종적으로 다음 영역을 개선한다.

* 주요 Bug 수정
* UX 일관성
* Runtime 안정성
* 성능
* 오류 메시지
* 설치 및 실행 과정
* 문서와 실제 구현 간 일치성

**완료 기준**

핵심 사용자 시나리오, Advanced Runtime, Local Security, Cross-platform, Cloud 확장 경로가 통합된 상태에서 최종 시연 및 평가가 가능하다.
