# 조사 결과 및 차별화 방향

### 1. 조사 결과

시장·기술 동향과 경쟁 서비스를 검토한 결과, Agent Workspace의 초기 가설 중 일부는 유지할 수 있지만 일부는 차별화 관점을 조정할 필요가 있다.

#### Workflow 기능 자체는 빠르게 일반화되고 있다

자연어 Workflow 생성, Visual Builder, Agent / Tool 연결, Knowledge 활용, Human Review와 실행 Trace는 이미 주요 제품에서 제공되거나 빠르게 확대되고 있다.

따라서 이러한 기능을 제공한다는 사실 자체를 Agent Workspace의 핵심 차별점으로 정의하지 않는다.

#### Workflow 이전 단계의 지원이 중요하다

현재 제품 가설은 다음 질문으로 좁혀진다.

> **사용자가 업무 수행 방법을 충분히 알지 못하는 상태에서도 신뢰 가능한 Reference를 바탕으로 수행 절차를 이해하고, 이를 실제 AI Workflow까지 연결할 수 있는가?**

즉 경쟁 지점을 `Workflow Builder` 자체보다 **업무 수행 방법과 실행 Workflow 사이의 연결**에 둔다.

#### Progressive Control은 차별점보다 핵심 UX 원칙이다

Guidance 중심의 쉬운 시작과 상세 Workflow Control을 연결하는 경험은 여전히 중요하다.

다만 경쟁 제품 역시 자연어 기반 생성과 상세 Workflow 편집을 함께 제공하고 있으므로 Progressive Control 하나만을 독립적인 차별점으로 보지는 않는다.

Agent Workspace에서는 이를 **Reference 기반 Guidance와 고급 실행 제어를 하나의 Workflow에서 연결하는 UX 원칙**으로 활용한다.

***

### 2. Workflow Knowledge 전략

모든 업무의 Workflow를 프로젝트에서 직접 정의하지 않는다.

대신 여러 신뢰 가능한 Framework와 Playbook에서 반복되는 구조를 분석해 **재사용 가능한 Workflow Pattern**을 도출하고, 실제 업무 Reference와 Context를 결합하여 Workflow Guidance에 활용한다.

```
업무 유형 탐색
↓
실제 Reference Workflow 분석
↓
반복되는 Pattern 식별
↓
Generic Workflow Pattern
↓
Reference + 업무 Context 결합
↓
실제 Workflow Guidance
```

초기에는 다음과 같은 업무 유형을 중심으로 검토한다.

* Research / Discovery
* Planning / Validation
* Decision
* Review / Improvement

Generic Workflow Pattern은 산업 표준이나 외부 차별점이 아니라 **여러 업무 Workflow를 구성하기 위한 내부 기반**으로 본다.

세부 Pattern 종류와 구조, 조합 방식은 `04. Workflow & Knowledge`에서 정의한다.

***

### 3. Reference의 역할

모든 Reference를 동일한 목적으로 사용하지 않는다.

각 자료는 제품 설계에서 다음과 같이 활용한다.

<table><thead><tr><th width="230">Reference</th><th width="190">활용 목적</th><th>제품 적용</th></tr></thead><tbody><tr><td><strong>APQC PCF</strong></td><td>공통 업무 영역 탐색</td><td>Workflow 후보 영역 발견</td></tr><tr><td><strong>Atlassian Team Playbook</strong></td><td>실제 업무 수행 단계 분석</td><td>Planning, Decision, Review Pattern 분석</td></tr><tr><td><strong>Double Diamond</strong></td><td>문제 해결 과정 분석</td><td>Research / Discovery Pattern 분석</td></tr><tr><td><strong>AWS Well-Architected</strong></td><td>복합 평가 업무 검증</td><td>Architecture Review Workflow</td></tr><tr><td><strong>NIST / Google SRE</strong></td><td>동적·협업 업무 검증</td><td>Incident Response Workflow</td></tr></tbody></table>

APQC PCF는 실제 Workflow Step을 그대로 가져오기보다 **어떤 업무 영역을 대상으로 조사할 것인지 찾는 분류 기준**으로 활용한다.

Atlassian과 Double Diamond에서는 실제 업무에서 반복되는 수행 구조를 분석한다.

AWS Well-Architected, NIST, Google SRE와 같은 전문 Reference는 Generic Pattern에 억지로 포함하지 않고 **고난도 Domain Workflow에서 제품 구조가 유지되는지를 검증하는 기준**으로 활용한다.

***

### 4. 고난도 Workflow 검증 방향

#### Architecture Review

Architecture Review는 **AWS Well-Architected Framework**를 주요 Reference로 활용한다.

단순한 단계 실행이 아니라 여러 기준을 조사·평가하고, Risk와 개선 방향을 도출한 뒤 사람이 판단하는 복합 Workflow의 검증 대상으로 사용한다.

```
Architecture Context
→ 기준별 Review
→ Risk / Issue 식별
→ 추가 Research
→ 개선안 도출
→ Human Review
→ Improvement Action
```

이를 통해 Research, Review, Decision과 Human Review가 결합된 Workflow를 검증한다.

#### Incident Response

Incident Response는 **NIST SP 800-61 Rev.3**와 Google SRE Incident Management를 주요 Reference로 활용한다.

다음과 같은 특성을 가진 Workflow의 검증 대상으로 사용한다.

* 여러 Task의 병렬 진행
* 역할 분담
* 상태 변화
* 새로운 정보에 따른 재판단
* Human Decision
* 대응 이후 결과 정리

```
Incident 발생
→ 상황 / 영향 파악
→ 역할 및 Task 분배
→ 병렬 조사·대응
→ 상태 갱신
→ 대응 방향 재판단
→ Human Decision
→ 복구
→ Postmortem
```

초기 단계부터 완전히 자율적인 Adaptive Workflow를 목표로 하지는 않는다.

실행 결과에 따라 Workflow 변경이 필요한 경우에는 우선 다음과 같은 사용자 검토 중심 구조를 검증한다.

```
새로운 정보
→ Workflow 변경안 제안
→ Human Review
→ 적용
```

***

### 5. 최종 차별화 가설

Research 결과를 바탕으로 Agent Workspace의 제품 가설을 다음 세 축으로 정리한다.

#### 1. Reference-grounded Method Guidance

신뢰 가능한 Framework, Playbook, Guideline을 단순 Knowledge Context로 사용하는 데 그치지 않고 **어떤 절차로 업무를 수행할 것인지 판단하는 근거**로 활용한다.

가능한 경우 주요 Workflow Step과 Reference 간의 관계를 사용자가 이해할 수 있도록 한다.

```
업무 목적
→ Reference / 업무 Pattern
→ 수행 방법 Guidance
→ 실행 가능한 Workflow
```

핵심은 AI가 답을 생성하는 것보다 **사용자가 업무를 어떤 방식으로 수행해야 하는지 이해하고 시작할 수 있도록 돕는 것**이다.

***

#### 2. Progressive Workflow Control

Guidance 중심의 쉬운 시작과 상세 Workflow Control을 서로 다른 제품으로 분리하지 않는다.

```
Consumer
Guidance 중심
↓
Operator
Execution Control
↓
Designer / FDE
Organization Extension
```

동일한 Workflow를 사용자의 필요와 숙련도에 따라 서로 다른 깊이에서 다룰 수 있도록 한다.

Progressive Control 자체보다는 **Reference 기반 Guidance에서 고급 실행 제어까지 하나의 경험으로 연결하는 것**을 핵심으로 본다.

***

#### 3. Complex Workflow Extensibility

모든 전문 Workflow를 제품에 미리 정의하지 않는다.

```
Generic Workflow Pattern
+
Domain Reference
+
업무 Context
↓
Custom High-complexity Workflow
```

이 구조를 통해 단순한 Planning Workflow에서 Architecture Review, Incident Response와 같은 복합 Workflow까지 확장 가능한지를 검증한다.

향후 조직 적용 단계에서는 여기에 Internal Knowledge, Tool, Policy를 추가할 수 있다.

***

### 6. 최종 제품 방향

조사 결과를 반영하면 Agent Workspace의 제품 구조는 다음과 같이 정리된다.

```
신뢰 가능한 업무 Reference
↓
Workflow Pattern
↓
Reference-grounded Guidance
↓
사용자 검토·수정
↓
Progressive Control
↓
Agent · Model · Tool Orchestration
↓
Human Review
↓
Artifact
```

따라서 Agent Workspace의 핵심 가치는

> **Workflow를 만들 수 있다는 것 자체가 아니라, 사용자의 업무 목적과 신뢰 가능한 수행 방법을 실제 실행 가능한 AI Workflow로 연결하는 것**

으로 정의한다.

***

### 7. 후속 설계로 이어진 주요 결정

Research 단계에서 다음 사항을 후속 설계의 기준으로 확정했다.

* Primary User는 Workflow Consumer다.
* 초기 대상은 구조화 가능한 Knowledge Work다.
* 사용자에게 Workflow를 숨기지 않고 확인 가능한 형태로 제공한다.
* Workflow Guidance에서는 가능한 경우 검증 가능한 업무 Reference를 활용한다.
* Consumer와 Operator는 별도의 Workflow가 아니라 동일한 Workflow를 서로 다른 깊이에서 사용한다.
* 여러 Agent·Model·Tool은 Workflow Step에 필요한 Capability를 수행하기 위해 사용한다.
* 중요한 판단 지점에는 Human Review가 포함될 수 있어야 한다.
* 실행 과정은 Workspace에서 업무 단위로 관리한다.
* 최종 결과는 Chat Log가 아니라 활용 가능한 Artifact로 연결한다.
* Organization Extension과 고난도 Adaptive Workflow는 초기 핵심 범위와 구분한다.

당시 후속 설계 대상으로 남긴 항목은 현재 다음 문서에서 구체화되어 있다.

* Consumer / Operator의 제어 범위, Workflow 수정 범위, Approval·Retry UX → `03. Requirements`
* Workflow 구조, Guidance, Reference와 Step 연결 → `04. Workflow & Knowledge`
* Runtime State, Domain Model, Agent·Tool·데이터 Interface, Security Boundary → `05. System Design`
* Runtime Host, IPC, Persistence, Adapter, Platform 구현 구조 → `06. Engineering`

***

### 8. 최종 제품 정의

> **Agent Workspace는 신뢰 가능한 업무 Reference를 기반으로 사용자가 수행 방법을 이해하고 실행 가능한 Workflow를 구성하도록 돕고, 동일한 Workflow에서 Guidance 중심 사용부터 고급 제어까지 확장하며, 여러 AI Capability의 실행 과정과 Artifact를 하나의 업무 Workspace에서 관리할 수 있도록 하는 크로스플랫폼 AI 업무 환경이다.**
