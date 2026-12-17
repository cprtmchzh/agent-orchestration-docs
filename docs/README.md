# 프로젝트 개요

{% file src=".gitbook/assets/Agent_Workspace_1차 발표 자료.pdf" %}

{% file src=".gitbook/assets/Agent_Workspace_2차 발표 자료.pdf" %}

### 1. 프로젝트 소개

**Agent Workspace**는 사용자의 업무 목적을 바탕으로 적절한 AI Workflow를 안내하고, 사용자가 이를 확인·수정하면서 여러 AI Agent, Model, Tool의 실행 과정과 결과물을 하나의 환경에서 관리할 수 있도록 하는 **크로스플랫폼 AI 업무 Workspace**이다.

본 프로젝트는 여러 AI를 한 화면에서 호출하거나 사용자가 Workflow를 처음부터 직접 설계하도록 하는 것을 목표로 하지 않는다.

가능한 경우 **신뢰할 수 있는 업무 Reference, Playbook, Guideline을 활용해 수행 방법을 안내하고 이를 실행 가능한 Workflow로 연결하는 것**을 핵심 방향으로 한다.

```
업무 목적
→ Workflow Guidance
→ 사용자 검토·수정
→ Orchestration
→ Artifact
```

***

### 2. 프로젝트 핵심 구조

Agent Workspace는 **Guidance, Orchestration, Workspace**의 세 영역을 중심으로 구성된다.

<table><thead><tr><th width="150">구성</th><th>역할</th></tr></thead><tbody><tr><td><strong>Guidance</strong></td><td>업무 목적과 관련 Reference를 바탕으로 수행할 Workflow를 안내</td></tr><tr><td><strong>Orchestration</strong></td><td>Workflow에 따라 Agent, Model, Tool의 실행과 사용자 개입을 연결</td></tr><tr><td><strong>Workspace</strong></td><td>Workflow, 실행 상태, 중간 결과와 최종 Artifact를 하나의 업무 맥락에서 관리</td></tr></tbody></table>

전체적인 사용 흐름은 다음과 같다.

```mermaid
flowchart LR
    A[업무 목적] --> B[Workflow Guidance]
    B --> C[사용자 검토 · 수정]
    C --> D[Orchestration]
    D --> E[Agent · Model · Tool 실행]
    E --> F[Human Review]
    F --> G[Artifact]
```

사용자는 개별 Prompt나 Chat이 아니라

**업무 목적 → Workflow → 실행 → 검토 → 결과물**

이라는 업무 흐름을 중심으로 AI를 활용한다.

***

### 3. 핵심 제품 원칙

#### Reference-grounded Guidance

업무 Knowledge는 단순히 AI 답변의 Context로만 사용하지 않는다.

검증 가능한 Reference가 존재하는 업무에서는 **어떤 절차를 따라야 하는지를 판단하고 Workflow를 구성하는 근거**로 활용한다.

#### Progressive Control

초보 사용자와 숙련 사용자를 별개의 시스템으로 나누지 않는다.

동일한 Workflow를 기반으로 사용자의 필요에 따라 정보와 제어 범위를 단계적으로 확장한다.

```mermaid
flowchart LR
    A[Consumer<br/>Guided Usage]
    --> B[Operator<br/>Advanced Control]
    --> C[Designer / FDE<br/>Organization Extension]
```

<table><thead><tr><th width="160">사용 형태</th><th>주요 경험</th></tr></thead><tbody><tr><td><strong>Consumer</strong></td><td>Workflow를 안내받고 검토·수정하여 사용</td></tr><tr><td><strong>Operator</strong></td><td>Workflow의 실행 방식을 더 깊게 제어</td></tr><tr><td><strong>Designer / FDE</strong></td><td>조직의 Knowledge, Tool, Policy를 Workflow에 반영</td></tr></tbody></table>

사용자는 특정 역할에 고정되지 않는다. 익숙하지 않은 업무에서는 Guidance를 중심으로 사용하고, 익숙한 업무에서는 동일한 Workflow에 더 깊게 개입할 수 있다.

***

### 4. 프로젝트 방향

Agent Workspace는 모든 직업과 업무를 포괄하는 범용 업무 AI를 목표로 하지 않는다.

초기에는 **절차를 구조화할 수 있고 결과를 검토할 수 있는 지식 업무**를 중심으로 실제 Workflow를 충분한 깊이로 지원한다.

이후 검증된 구조를 기반으로 복합적인 분석·평가 업무와 전문 Domain Workflow까지 단계적으로 확장한다.

Designer / FDE 역시 기본 사용을 위한 필수 역할이 아니라, 조직별 Playbook, Knowledge, Tool, Policy와의 연계가 필요한 경우 활용하는 확장 역할로 본다.

> **넓은 업무를 얕게 지원하기보다, 제한된 Workflow를 충분한 깊이로 지원하고 검증된 구조를 점진적으로 확장한다.**
