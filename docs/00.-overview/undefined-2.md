# 목표 및 범위

### 1. 프로젝트 목표

Agent Workspace의 목표는 사용자의 업무 목적을 **이해 가능한 Workflow와 실제 AI 실행 과정으로 연결하는 업무 환경**을 구현하고 검증하는 것이다.

이를 위해 다음을 주요 목표로 한다.

1. **Reference 기반 Workflow Guidance**\
   검증 가능한 업무 Reference가 존재하는 경우 이를 활용해 사용자가 수행 절차를 이해하고 Workflow를 시작할 수 있도록 한다.
2. **사용자가 확인하고 수정할 수 있는 Workflow**\
   AI가 생성한 수행 과정을 그대로 숨겨 실행하지 않고, 사용자가 주요 단계와 흐름을 이해하고 필요한 부분을 조정할 수 있도록 한다.
3. **Progressive Workflow Control**\
   동일한 Workflow를 Consumer의 Guidance 중심 경험부터 Operator의 고급 제어까지 연결한다.
4. **Agent·Model·Tool 실행의 Orchestration**\
   하나의 업무 안에서 필요한 AI와 Tool의 실행을 Workflow에 따라 연결한다.
5. **Workspace와 Artifact 중심의 업무 관리**\
   실행 과정과 중간 결과를 하나의 업무 맥락에서 관리하고, 최종적으로 활용 가능한 결과물과 연결한다.

***

### 2. 초기 대상 사용자

Primary User는 **업무 목적은 이해하고 있지만 이를 AI Workflow로 구조화하는 데 익숙하지 않은 Knowledge Worker**다.

초기에는 다음과 같이 절차를 구조화하고 결과를 검토할 수 있는 업무를 중심으로 한다.

* 프로젝트 문제 정의
* Research / Discovery
* Planning / Validation
* Decision
* Review / Improvement

특정 직업 전체를 지원하는 것이 아니라, 여러 직무에서 반복적으로 나타나는 **업무 유형**을 기준으로 범위를 선정한다.

***

### 3. 프로젝트 범위

#### 포함 범위

* 업무 목적에서 Workflow로 연결되는 Guidance
* Workflow의 확인 및 사용자 조정
* Agent, Model, Tool을 활용한 다단계 실행
* Human Review가 포함된 실행 흐름
* Workflow와 실행 상태를 확인할 수 있는 Workspace
* 업무 결과의 Artifact화
* 동일 Workflow에서의 단계적인 제어 수준 확장

#### 현재 범위에서 제외

* 여러 LLM을 한 화면에 배치하는 Multi-LLM UI
* ChatGPT와 같은 범용 AI Assistant 자체의 대체
* n8n과 같은 범용 Automation Platform
* Dify와 같은 범용 AI App Builder
* LangGraph와 같은 Agent Development Framework
* 모든 직업의 업무 절차를 사전에 정의하는 시스템
* 모든 전문 Domain Workflow를 하나의 Generic Workflow로 정규화하는 시스템

***

### 4. 크로스플랫폼 Desktop Workspace

Agent Workspace는 일회성 대화보다 **여러 단계에 걸쳐 지속되는 업무 실행**을 중심으로 한다.

따라서 다음과 같은 경험을 하나의 지속적인 작업 환경에서 제공할 필요가 있다.

* 장시간 또는 다단계 Workflow의 실행 상태 확인
* 사용자 검토와 개입이 필요한 지점의 관리
* 업무에 사용하는 Local File 및 Artifact와의 연계
* 여러 실행 결과와 이력의 지속적인 관리
* 업무 진행 중 Workflow와 결과물을 함께 확인하는 작업 공간

이러한 특성을 고려하여 본 프로젝트는 **Cross-platform Desktop Workspace**를 기본 제품 형태로 설정한다.

세부적인 Desktop Framework, Runtime 구조와 Local Resource 접근 방식은 `05. System Design`과 `06. Engineering`에서 정의한다.

***

### 5. 확장 범위

초기 Workflow가 검증된 이후에는 보다 높은 난이도의 업무를 통해 제품 구조의 확장성을 검증한다.

대표 후보는 다음과 같다.

* Architecture Review
* Incident Response
* 조직 내부 Knowledge / Tool / Policy와 결합된 Workflow

이 영역은 초기 핵심 사용 경험과 분리하여 **확장 가능성을 검증하는 대상으로 관리**한다.

> **프로젝트의 목표는 많은 기능을 구현하는 것이 아니라, 제한된 Workflow에서 Guidance부터 실행·검토·Artifact까지 완결된 경험을 검증하는 것이다.**
