# 사용자 및 문제 정의

### 1. Primary User

Agent Workspace의 Primary User는 **Workflow Consumer**다.

Workflow Consumer는 업무의 목적은 이해하고 있지만, 해당 업무를 AI가 수행할 수 있는 단계와 구조로 설계하는 데 익숙하지 않은 사용자다.

초기에는 Research, Planning, Decision, Review처럼 **업무 과정을 구조화하고 결과를 검토할 수 있는 Knowledge Work를 수행하는 사용자**를 주요 대상으로 한다.

핵심 문제는 다음과 같다.

> **무엇을 해야 하는지는 알지만, 어떤 절차와 순서로 AI에게 맡겨야 하는지 판단하기 어렵다.**

***

### 2. 사용자 수준

Agent Workspace는 사용자를 서로 완전히 다른 Persona로 분리하기보다 **Workflow에 개입하는 깊이**에 따라 세 수준으로 구분한다.

<table><thead><tr><th width="140">사용자</th><th width="195">주요 상황</th><th>필요한 경험</th></tr></thead><tbody><tr><td><strong>Consumer</strong></td><td>Workflow 설계가 어려움</td><td>업무 목적에서 적절한 Workflow를 안내, 검토하고 실행</td></tr><tr><td><strong>Operator</strong></td><td>Workflow 활용에 익숙함</td><td>실행 구조와 Agent·Model·Tool 사용 방식을 더 깊게 조정</td></tr><tr><td><strong>Designer / FDE</strong></td><td>조직 업무 환경을 구성함</td><td>조직 Knowledge, Tool, Policy를 Workflow 환경에 연결</td></tr></tbody></table>

Consumer는 Primary User, Operator는 고급 사용자, Designer / FDE는 조직 확장 단계의 사용자로 본다.

***

### 3. 사용자가 겪는 핵심 문제

#### 수행 방법을 결정해야 한다

사용자가 원하는 결과를 알고 있더라도 이를 얻기 위해 필요한 조사, 분석, 판단, 검토 단계를 직접 설계해야 한다.

#### Workflow를 AI 실행 구조로 바꿔야 한다

업무 절차를 알고 있더라도 어떤 단계를 AI에게 맡기고, 어떤 Tool을 사용하며, 어디에서 사람이 검토할지 결정해야 한다.

#### 실행 과정을 계속 추적해야 한다

다단계 업무에서는 현재 진행 단계, 중간 결과, 실패 지점과 사용자 판단이 필요한 지점을 지속적으로 확인해야 한다.

#### 여러 결과를 다시 업무 결과물로 통합해야 한다

Agent나 Tool이 각각 결과를 생성해도 사용자가 이를 다시 모아 최종 문서나 의사결정 결과로 정리해야 하는 경우가 많다.

***

### 4. 같은 사용자의 제어 수준 변화

사용자는 항상 하나의 수준에 고정되지 않는다.

```mermaid
flowchart LR
    A[Consumer<br/>Guidance]
    --> B[Operator<br/>Execution Control]
    --> C[Designer / FDE<br/>Organization Control]
```

예를 들어 동일한 사용자도

* 처음 접하는 업무에서는 Consumer처럼 Guidance를 활용하고
* 익숙한 업무에서는 Operator처럼 Workflow를 직접 조정하며
* 조직 업무 환경을 구성할 때는 Designer 역할을 수행할 수 있다.

따라서 Agent Workspace는 사용자별로 별도의 Workflow를 제공하기보다 **동일한 Workflow를 서로 다른 제어 깊이에서 사용할 수 있도록 하는 것**을 기본 원칙으로 한다.

***

### 5. Product Problem

Agent Workspace가 해결하는 공통 문제는 다음과 같이 정의한다.

> **업무 목적을 실행 가능한 Workflow로 연결하고, 사용자가 자신의 숙련도와 업무 요구에 따라 해당 Workflow를 이해·검토·통제하면서 실제 결과물까지 완성할 수 있도록 하는 것**

이 문제 정의를 기준으로 이후 서비스 개념과 핵심 기능을 구성한다.
