# 경쟁 서비스 분석

### 1. 분석 목적

경쟁 서비스 분석의 목적은 Agent Workspace가 더 많은 기능을 제공한다는 것을 주장하는 것이 아니다.

현재 주요 AI 제품이 이미 Workflow 생성, Agent·Tool 연결, Human Review, Knowledge 활용까지 확장되고 있기 때문에 다음 가설이 실제로 유효한지를 확인하는 데 목적이 있다.

> **사용자가 Workflow를 이미 알고 있다는 전제 없이, 업무 수행 방법을 이해하고 실행 가능한 Workflow로 연결하는 경험에 별도의 제품 가치가 존재하는가?**

이를 위해 다음 기준을 중심으로 비교한다.

* Workflow를 어떤 방식으로 시작하는가
* 업무 수행 방법에 대한 Guidance를 제공하는가
* Knowledge / Reference를 어떻게 활용하는가
* Workflow 구조와 실행 과정을 사용자가 이해할 수 있는가
* 초보 사용자와 숙련 사용자에게 어느 수준까지 제어권을 제공하는가
* Agent / Tool / Human Review를 어떻게 연결하는가
* 실행 결과가 실제 업무 결과물과 연결되는가

***

### 2. 주요 경쟁 서비스

#### ChatGPT

ChatGPT는 대화형 AI를 넘어 **Workspace Agents와 Skills를 활용한 반복 업무 및 Workflow 환경**으로 확장되고 있다.

Workspace Agents에서는 반복 업무를 위한 Agent를 구성하고 Model, Tool, App을 연결해 조직 내에서 공유할 수 있으며, Schedule이나 API Trigger를 통한 실행도 지원한다. Skills는 특정 업무를 수행하기 위한 Instructions, Examples, Code와 반복 Step을 재사용 가능한 형태로 관리할 수 있다.

따라서 다음 요소는 Agent Workspace만의 차별점으로 보기 어렵다.

* 반복 가능한 Agent
* Model / Tool / App 연결
* 공유 가능한 업무 방식
* 재사용 가능한 Workflow / Skill
* 조직 단위 관리

Agent Workspace에서 검증해야 할 차이는 **사용자가 업무 수행 방법을 충분히 알지 못할 때 어떤 절차를 따라야 하는지 안내하고, 그 근거를 Workflow와 연결하는 경험**이다.

***

#### Gemini Enterprise

Gemini Enterprise의 Workflow Builder는 Agent Workspace와 기능적으로 가장 직접적으로 겹치는 제품 중 하나다.

현재 다음과 같은 기능을 제공한다.

* 자연어 기반 Workflow 생성
* Visual Editor
* Deterministic / Non-deterministic Workflow
* Trigger, Step, Action 구성
* Agent 및 Tool 연결
* Data Source 연계
* Human Intervention
* Workflow Test 및 Simulation
* 조직 내 공유와 Schedule 실행

따라서

> “자연어로 Workflow를 만들고 필요하면 시각적으로 수정한다.”

는 것만으로는 충분한 차별점이 아니다.

비교의 중심은 Workflow Builder 자체보다 **Workflow가 만들어지기 전에 어떤 업무 방법을 선택해야 하는지를 지원하는가**에 둔다.

***

#### Microsoft Copilot Studio

Copilot Studio는 Agent와 Workflow를 결합하여 조직 업무를 자동화하는 환경을 제공한다.

Agent Flow에서는 자연어 또는 Visual Designer를 이용해 Workflow를 구성하고 다음 요소를 결합할 수 있다.

* AI Action
* Agent 호출
* Connector
* Branch / Loop
* Human-in-the-loop
* Trigger 기반 실행
* 실행 상태 확인

또한 Agent Flow를 Agent의 Tool로 연결하여 보다 큰 Agent 기반 Automation으로 확장할 수 있다.

Copilot Studio는 **정의된 업무 Process를 실제 조직 시스템과 연결하고 자동화하는 능력**이 강하다.

Agent Workspace에서는 그 이전 단계인

```
업무 목적
→ 수행 방법 Guidance
→ Workflow 구성
→ 실행
```

을 주요 검증 영역으로 설정한다.

***

#### Dify

Dify는 Visual Workflow 환경에서 Model, Knowledge Retrieval, Tool, Code, Branch, Trigger와 Human Review 등을 조합할 수 있는 AI Application / Workflow Platform이다.

최근에는 Agent를 독립적으로 관리하고 여러 Workflow에서 재사용할 수 있는 구조까지 확대하고 있다.

Dify의 강점은 사용자가 원하는 AI Workflow와 Application을 직접 구성하고 운영할 수 있다는 점이다.

반면 Agent Workspace는 사용자가 Workflow 설계 자체에 익숙하지 않을 가능성을 주요 전제로 한다.

```
Dify 중심 경험

구현할 Workflow 정의
→ Node / Agent 구성
→ 실행


Agent Workspace 가설

업무 목적
→ 수행 방법 Guidance
→ Workflow 검토
→ 실행
```

***

#### n8n

n8n은 다양한 Service와 API를 연결해 Workflow를 구축하는 범용 Automation Platform으로, AI 기능 역시 기존 Automation 구조 안에서 활용할 수 있다.

Agent Workspace는 이러한 범용 Automation Platform을 대체하지 않는다.

핵심 차이는 **사용자가 Automation Logic을 직접 설계하는 환경**보다 업무 목적을 바탕으로 적절한 수행 Workflow를 안내받는 경험에 있다.

따라서 외부 Service Integration의 규모나 Node 수를 직접적인 경쟁 기준으로 삼지 않는다.

***

### 3. 경쟁 환경에서 일반화되고 있는 Capability

현재 주요 제품을 비교하면 다음 기능은 이미 시장에서 일반화되고 있거나 빠르게 확대되고 있다.

<table><thead><tr><th width="230">영역</th><th>시장 상태</th></tr></thead><tbody><tr><td>자연어 Workflow 생성</td><td>주요 제품에서 제공</td></tr><tr><td>Visual Workflow Editing</td><td>일반화</td></tr><tr><td>Agent / Tool 연결</td><td>핵심 기본 기능으로 확대</td></tr><tr><td>Knowledge 활용</td><td>일반화</td></tr><tr><td>Human Review</td><td>Enterprise Workflow에서 확대</td></tr><tr><td>Branch / Loop</td><td>Workflow Builder의 기본 Control</td></tr><tr><td>실행 Trace / Monitoring</td><td>점차 기본 기능화</td></tr><tr><td>Agent / Workflow 재사용</td><td>조직 단위 기능으로 확대</td></tr></tbody></table>

따라서 Agent Workspace는 이러한 Capability의 존재 자체를 핵심 차별점으로 정의하지 않는다.

***

### 4. Agent Workspace의 비교 관점

경쟁 서비스 분석 결과, Agent Workspace는 다음 세 영역을 중심으로 검증해야 한다.

#### 1. Workflow 이전 단계의 Guidance

기존 Workflow Builder는 사용자가 원하는 Process를 어느 정도 알고 있다는 상황에서 강점을 가진다.

Agent Workspace는

> **“이 업무를 어떤 절차로 수행해야 하는가?”**

부터 지원하는 경험을 검증한다.

***

#### 2. Reference와 Workflow의 연결

Knowledge를 단순 답변 Context로 사용하는 것과, 실제 업무 수행 절차를 결정하는 근거로 사용하는 것은 구분할 필요가 있다.

Agent Workspace에서는 가능할 경우

```
Reference
→ 업무 수행 방법
→ Workflow Step
```

의 연결을 사용자가 이해할 수 있도록 하는 방향을 검증한다.

***

#### 3. 동일 Workflow의 Progressive Control

Consumer와 Operator에게 완전히 다른 제품 경험을 제공하지 않는다.

Consumer에게는 업무 단계와 결과 중심의 Guidance를 제공하고, 필요할 경우 동일한 Workflow에서 Agent·Model·Tool과 실행 구조까지 더 깊게 확인할 수 있도록 한다.

Progressive Control 자체보다 **Reference 기반 Guidance에서 고급 실행 제어까지 하나의 Workflow 경험으로 이어지는가**를 핵심으로 본다.

***

### 5. 경쟁 분석 결과

현재 시장에서 Agent Workspace가 단순히

* Multi-Agent를 지원한다
* Workflow를 생성한다
* Tool을 연결한다
* Human Review를 제공한다
* 자연어와 Visual Editor를 함께 제공한다

는 이유만으로 차별화되기는 어렵다.

따라서 이후 제품 방향에서는 다음 질문을 중심으로 차별화를 검증한다.

1. 사용자가 수행 방법을 모르는 업무에서도 적절한 Workflow를 시작할 수 있는가?
2. Workflow의 주요 단계가 어떤 Reference 또는 업무 근거에서 도출되었는지 이해할 수 있는가?
3. Guidance 중심 사용과 상세 실행 제어를 동일한 Workflow에서 제공할 수 있는가?
4. 단순 업무에서 복합적인 전문 Workflow까지 같은 제품 구조로 확장할 수 있는가?
5. 실행 결과를 단순 Chat Log가 아니라 실제 업무 Artifact와 연결할 수 있는가?

이 질문을 기준으로 다음 페이지에서 **Agent Workspace의 최종 차별화 방향**을 정리한다.
