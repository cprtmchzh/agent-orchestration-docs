# 시장 및 기술 동향

### 1. 조사 목적

앞서 정의한 Agent Workspace의 제품 방향이 현재 AI 업무 도구의 발전 흐름에서도 유효한지 확인한다.

특히 다음을 중심으로 살펴본다.

* AI 업무 도구가 단순 Assistant에서 어떤 방향으로 확장되고 있는가
* Workflow, Agent, Tool, Human Review가 어느 수준까지 일반화되고 있는가
* 이러한 변화 속에서 Agent Workspace가 집중해야 할 영역은 무엇인가

***

### 2. AI 업무 도구의 변화

AI 업무 도구의 중심은 단순한 질문·응답에서 **여러 단계를 수행하는 Agent와 Workflow**로 이동하고 있다.

```
Assistant
→ Agent
→ Multi-step Workflow
→ Tool / Knowledge 연계
→ Human Review
→ Organization Governance
```

최근 주요 제품은 하나의 AI가 답변을 생성하는 데서 그치지 않고, 여러 단계의 작업을 연결하고 외부 Tool과 데이터를 사용하며 필요할 경우 사용자의 검토를 거치는 방향으로 확장되고 있다.

***

### 3. Workflow 기능의 일반화

이러한 흐름을 보면 다음 Capability는 더 이상 특정 제품만의 독립적인 차별점으로 보기 어렵다.

* 자연어 기반 Workflow 생성
* Visual Workflow 편집
* Agent / Model / Tool 연결
* 외부 App 및 Data Source 연계
* Branch / Loop 등 Flow Control
* Human Review / Approval
* 실행 상태 및 Log 확인
* Workflow 공유와 Version 관리

특히 Gemini Enterprise는 자연어로 Workflow 초안을 생성한 뒤 Visual Editor에서 수정할 수 있으며, Human Review와 실행 Trace까지 하나의 Workflow 환경 안에서 제공한다.

따라서 Agent Workspace 역시 단순히

> “여러 AI를 연결해 Workflow를 만들고 실행할 수 있다.”

는 것만으로 제품 차별화를 설명하기 어렵다.

***

### 4. Reusable Workflow와 업무 지식의 구조화

반복 가능한 업무 방법을 AI가 재사용하도록 만드는 흐름도 확대되고 있다.

ChatGPT의 Skills는 특정 작업을 일관되게 수행하기 위한 Instructions, Examples, Code와 반복 Step을 하나의 재사용 가능한 Workflow 형태로 구성할 수 있도록 한다.

이는 AI 제품이 단순한 Prompt 저장을 넘어 **업무 수행 방식 자체를 재사용 가능한 구조로 관리하는 방향**으로 발전하고 있음을 보여준다.

따라서 Agent Workspace에서도 Knowledge를 단순한 검색 자료나 답변 Context로만 다루기보다, **Workflow Guidance의 근거가 되는 업무 방법과 연결하는 구조**가 중요하다.

***

### 5. Agent Workspace에 대한 시사점

시장 변화에서 다음 세 가지 시사점을 도출한다.

#### Workflow Builder 자체는 핵심 차별점이 아니다

Workflow 생성과 Agent·Tool 연결은 빠르게 일반적인 Capability가 되고 있다.

따라서 프로젝트의 중심을 Workflow Editor의 기능 수나 자동화 범위에 두지 않는다.

#### Progressive Control은 중요한 UX 원칙이다

자연어 기반의 쉬운 Workflow 생성과 Visual Editor를 통한 상세 제어가 결합되는 방향이 이미 나타나고 있다.

따라서 Consumer와 Operator를 연결하는 Progressive Control은 유지하되, 그 자체를 독립적인 시장 차별점으로 보지는 않는다.

#### 차별화 검증은 Workflow 이전 단계까지 확장해야 한다

Agent Workspace가 검증해야 하는 핵심 질문은 단순히

```
Workflow를 어떻게 쉽게 만들 것인가?
```

가 아니다.

다음 단계까지 포함해야 한다.

```
이 업무는 어떤 방법으로 수행해야 하는가?
↓
어떤 Reference와 업무 기준을 참고해야 하는가?
↓
어떤 단계가 필요한가?
↓
이를 어떻게 실행 가능한 Workflow로 연결할 것인가?
```

즉 제품의 핵심 가설을 **Workflow 생성 기능**보다 **업무 수행 방법과 Workflow 사이의 연결**에 둔다.

***

### 6. Research 방향

이러한 시장 흐름을 바탕으로 이후 조사에서는 다음 두 영역을 구체적으로 확인한다.

1. **경쟁 서비스 분석**\
   주요 제품이 Workflow Guidance, Control, Orchestration, Human Review를 어떤 방식으로 제공하는지 비교한다.
2. **업무 Reference 분석**\
   실제 Framework, Playbook, Guideline에서 반복되는 업무 수행 구조를 분석하고 Agent Workspace의 Workflow Guidance에 활용할 수 있는 근거를 찾는다.

이를 통해 현재 Product 단계에서 정의한 방향을 그대로 전제하지 않고,

> **어떤 부분은 이미 시장에서 일반화되었고, 무엇을 Agent Workspace의 핵심 가설로 남겨야 하는가**

를 검증한다.
