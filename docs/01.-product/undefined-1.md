# 서비스 개념

### 1. 기본 서비스 경험

Agent Workspace는 사용자의 업무 목적을 바로 하나의 AI 요청으로 처리하기보다, **업무를 수행하는 과정 자체를 Workflow로 구성하고 실행하는 환경**을 제공한다.

```mermaid
flowchart LR
    A[업무 목적]
    --> B[Reference · 업무 Pattern]
    --> C[Workflow Guidance]
    --> D[사용자 검토 · 수정]
    --> E[Orchestration]
    --> F[Human Review]
    --> G[Artifact]
```

사용자는 먼저 어떤 과정을 거쳐 업무를 수행할 것인지 확인하고, 필요한 부분을 조정한 뒤 실행한다.

***

### 2. Reference-grounded Guidance

Guidance는 LLM이 임의로 Workflow를 만들어 주는 기능만을 의미하지 않는다.

검증 가능한 업무 Framework, Playbook, Guideline이 존재하는 경우 이를 참고해 **해당 업무에서 어떤 절차를 따라야 하는지 판단하는 근거**로 활용한다.

```
업무 목적
↓
관련 Reference / Workflow Pattern
↓
권장 수행 단계
↓
사용자 검토
↓
실행 가능한 Workflow
```

가능한 경우 사용자는 주요 Workflow Step이 어떤 Reference 또는 업무 기준을 바탕으로 제안되었는지 확인할 수 있어야 한다.

구체적인 Reference 관리 방식과 Step 연결 방식은 `04. Workflow & Knowledge`에서 정의한다.

***

### 3. Workspace 중심 경험

제품의 중심 단위는 개별 Prompt나 Chat Thread가 아니라 **하나의 업무를 수행하기 위한 Workspace**다.

Workspace는 다음 흐름을 하나의 맥락으로 유지한다.

```
업무 정의
→ Workflow
→ 실행
→ 중간 결과
→ 사용자 검토
→ Artifact
```

따라서 사용자는 AI가 생성한 각각의 응답을 직접 연결하는 대신, 전체 업무가 현재 어떤 상태인지 중심으로 작업한다.

***

### 4. 여러 Agent·Model·Tool을 사용하는 이유

모든 업무 단계를 하나의 Model이나 Agent가 가장 잘 수행한다고 가정하지 않는다.

업무에 따라 다음과 같은 서로 다른 Capability가 필요할 수 있다.

* 외부 정보 조사
* 자료 분석
* 문서 또는 파일 처리
* 여러 대안 비교
* 특정 Tool을 통한 데이터 조회 또는 작업 수행
* 결과 검토와 종합

Agent Workspace에서 여러 Agent, Model, Tool을 사용하는 목적은 선택지를 많이 제공하는 것이 아니라 **Workflow의 각 단계에 필요한 Capability를 연결하는 것**이다.

Consumer에게는 복잡한 내부 구성을 불필요하게 노출하지 않고, Operator가 필요할 때 더 깊은 실행 구성을 확인하고 조정할 수 있도록 한다.

***

### 5. Progressive Control

Consumer와 Operator는 서로 다른 제품을 사용하는 것이 아니다.

```
동일한 Workflow

Consumer
→ 필요한 단계와 결과 중심으로 사용

Operator
→ 실행 구성과 세부 제어까지 확장

Designer / FDE
→ 조직 Knowledge · Tool · Policy까지 확장
```

기본적으로 필요한 정보부터 제공하고, 사용자가 더 깊은 제어를 원하는 경우 같은 Workflow의 상세 구성을 단계적으로 노출한다.

***

### 6. 결과 중심 경험

Workflow의 최종 결과는 단순한 Chat Log가 아니다.

업무에 따라 실제 활용 가능한 형태의 Artifact로 연결한다.

예:

* Project Brief
* Research Result
* Decision Record
* Review Report
* Meeting Summary

Agent Workspace는 **AI와 대화한 기록보다 업무를 수행한 과정과 결과물을 관리하는 Workspace**를 지향한다.
