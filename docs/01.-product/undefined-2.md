# 핵심 기능

Agent Workspace의 핵심 기능은 사용자의 업무 목적을 Workflow로 연결하고, 실행부터 결과물까지 하나의 Workspace에서 관리하기 위한 Product Capability를 기준으로 정의한다.

세부 동작 조건과 제어 범위는 `03. Requirements`에서 정의한다.

***

### 1. Workflow Guidance

업무 목적과 관련 Reference 및 Workflow Pattern을 바탕으로 사용자가 수행할 수 있는 Workflow 초안을 제안한다.

핵심 역할은 다음과 같다.

* 업무 목적과 필요한 수행 과정 연결
* 주요 Workflow Step 제안
* 필요한 조사·판단·검토 단계 포함
* 가능한 경우 Step과 Reference 간 근거 연결
* 사용자가 검토할 수 있는 형태로 Workflow 제시

***

### 2. Workflow Editing & Progressive Control

제안된 Workflow를 사용자가 자신의 상황에 맞게 조정할 수 있도록 한다.

Consumer는 필요한 단계와 흐름을 중심으로 간단하게 조정하고, Operator는 필요에 따라 더 깊은 실행 구성까지 접근한다.

세부 수정 범위와 실행 규칙은 `03. Requirements`와 `04. Workflow & Knowledge`에서 정의한다.

***

### 3. Agent·Model·Tool Orchestration

확정된 Workflow를 실제 실행으로 연결한다.

각 단계의 목적에 따라 필요한 Agent, Model, Tool을 연결하고 여러 실행을 하나의 업무 흐름으로 관리한다.

사용자에게 중요한 것은 개별 AI 호출 자체가 아니라 **전체 Workflow 안에서 어떤 작업이 수행되고 있는지 이해할 수 있는 것**이다.

***

### 4. Execution & Human Review

다단계 Workflow에서는 모든 단계를 완전 자동으로 실행하지 않는다.

사용자의 판단이 필요한 지점에서는 실행을 확인하거나 결과를 검토하고 이후 진행 방향에 개입할 수 있도록 한다.

대표적인 상황은 다음과 같다.

* 중요한 판단 전 결과 검토
* 추가 정보가 필요한 경우 사용자 입력
* 결과 승인 후 다음 단계 진행
* 실행 결과에 따라 Workflow 변경이 필요한 경우 변경안 검토

구체적인 Approval 정책과 개입 조건은 `03. Requirements`와 `05. System Design`에서 정의한다.

***

### 5. Workspace & Artifact Management

Workspace 단위에서 다음 정보를 하나의 업무 맥락으로 관리한다.

* 현재 Workflow
* 실행 상태
* 중간 결과
* Human Review 상태
* 최종 결과물

Workflow가 종료되면 결과를 실제 업무에 사용할 수 있는 Artifact로 연결한다.

***

### 6. Organization Extension

조직 적용 단계에서는 개인 수준의 Workflow에 다음 요소를 추가할 수 있는 방향을 검토한다.

* Organization Playbook
* Internal Knowledge
* Internal Tool
* Policy / Permission
* Approval Rule

이는 기본 사용을 위해 반드시 필요한 기능이 아니라 **조직 환경으로 확장하기 위한 Capability**로 본다.

Organization Extension은 `03. Requirements > MVP / 확장 범위`에서 확장 범위로 관리한다.

***

### 7. 핵심 기능의 연결

```mermaid
flowchart LR
    A[Workflow Guidance]
    --> B[Editing · Control]
    --> C[Orchestration]
    --> D[Execution · Human Review]
    --> E[Workspace · Artifact]
```

각 기능은 독립적인 도구가 아니라 **하나의 업무를 처음부터 결과까지 수행하기 위한 연속된 경험**으로 제공한다.
