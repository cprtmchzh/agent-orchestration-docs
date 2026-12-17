# 위험요소 및 대응

Agent Workspace는 Workflow Runtime, Local Tool, Security, Cross-platform, Cloud Expansion이 결합된 프로젝트이므로 기술적 불확실성과 Integration Risk를 초기부터 관리해야 한다.

위험요소는 기능 수 자체보다 **6개월 일정과 Advanced MVP 완료 가능성에 영향을 주는 항목**을 우선 관리한다.

***

### 1. 주요 위험요소

| 위험요소                          | 영향 | 대응 방향                                                                      |
| ----------------------------- | -- | -------------------------------------------------------------------------- |
| **Runtime 통합 복잡도**            | 높음 | Phase 1에서 IPC / Runtime / Persistence PoC 집중, Contract 우선 정의               |
| **Advanced MVP 범위 압박**        | 높음 | Critical Path 우선 구현, 비핵심 UI와 부가기능 후순위, End-to-End 기준 관리                    |
| **개발 역량 편차**                  | 높음 | Architecture / Runtime Lead + 영역 Owner, Contract 기반 병렬 개발과 Cross Review    |
| **Cross-platform 차이**         | 높음 | Platform Adapter로 격리하고 Phase 1부터 Windows/macOS 기본 PoC 수행                   |
| **Agent / Provider 불안정성**     | 중간 | Provider Adapter, Structured Output, Error Category, Provider별 Retry 정책 분리 |
| **Local Tool 보안 위험**          | 높음 | Rust Tool Gateway, Deterministic Policy Engine, Scope, Approval, Audit 적용  |
| **Checkpoint / Recovery 복잡도** | 높음 | Stable Boundary에서 Checkpoint, mutating Tool의 불확실한 재실행 금지                   |
| **Cloud 확장 일정 초과**            | 중간 | Cloud를 Phase 5로 분리하고 Local Runtime과 독립된 Sync 계층으로 구현                       |
| **Workflow UX 복잡도**           | 중간 | Progressive Disclosure, Auto 기본값, Advanced 설정 선택 노출                        |
| **통합 테스트 부족**                 | 높음 | 개별 기능 완료보다 Scenario 기반 Integration / E2E를 Milestone 기준으로 사용                |

***

### 2. Top Risk

프로젝트 일정과 구조에 가장 큰 영향을 줄 수 있는 위험은 다음 네 항목으로 관리한다.

```
1. Runtime Integration
2. Advanced MVP Scope
3. Cross-platform Difference
4. Team Skill Imbalance
```

#### Runtime Integration

React, Rust Core, Node.js Sidecar, Workflow Runtime(DAG Scheduler), Persistence가 여러 경계를 통해 연결되므로 후반에 통합할 경우 구조적 재작업 가능성이 높다.

따라서 Phase 1부터 최소 End-to-End Path를 구성하고 Contract Test를 우선한다.

#### Advanced MVP Scope

MVP에 Retry, Resume, Security, Concurrency까지 포함하므로 일반적인 기능 Demo보다 구현 범위가 크다.

기능을 무작정 제거하여 일정을 맞추기보다 Core Runtime과 신뢰성 기능을 우선하고, 시각적 부가기능이나 확장 기능을 후순위로 조정한다.

#### Cross-platform Difference

Windows/macOS의 File, Process, Shell, Permission 동작 차이가 개발 후반에 발견되면 재작업이 커질 수 있다.

공통 Product Logic에 OS 분기를 확산시키지 않고 Platform Adapter에서 차이를 관리한다.

#### Team Skill Imbalance

가장 숙련된 개발자에게 핵심 구현과 Integration이 모두 집중되면 팀 전체의 Critical Path가 한 명에게 의존할 수 있다.

Lead는 Architecture와 핵심 Runtime을 담당하되 Contract와 Boundary를 먼저 정의하여 다른 Owner가 병렬 개발할 수 있도록 한다.

***

### 3. 위험 관리 절차

위험은 발견 후 문서에 기록하는 것만으로 끝내지 않고 실제 개발 Task와 연결한다.

```
Risk 발견
↓
Impact / Probability 확인
↓
Owner 지정
↓
PoC / Mitigation Task
↓
Integration Test
↓
Review
↓
RESOLVED / ACCEPTED
```

Risk 상태:

* OPEN
* MITIGATING
* RESOLVED
* ACCEPTED

프로젝트에 직접 영향을 주는 Critical Risk는 일반 기능 Issue보다 우선 처리한다.

***

### 4. Cloud Risk 분리

Cloud Expansion은 Local-first Advanced MVP의 완료 여부와 분리한다.

```
Advanced Local MVP
= Core Success

Cloud Expansion
= Expansion Success
```

Phase 5의 Cloud 개발이 예상보다 지연되더라도 Windows/macOS Local Runtime과 Advanced MVP는 독립적으로 완료 가능한 구조를 유지한다.

Cloud 기능이 Local Runtime의 안정성을 침해하거나 MVP 일정에 영향을 주는 경우에는 Sync / Sharing의 핵심 경로 검증을 우선하고 Organization 확장 기능은 후속 범위로 조정한다.

***

### 5. 대응 원칙

> **핵심 위험은 개발 후반에 발견하지 않고 초기 PoC와 Contract 검증을 통해 조기에 확인하며, 기능 영역 간 의존성은 명시적인 Interface와 Adapter로 분리한다.**

이를 통해 6개월 일정 안에서 기술적 불확실성을 통제하면서 Advanced MVP의 핵심 범위를 유지하는 것을 목표로 한다.
