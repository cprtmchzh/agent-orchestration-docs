# 사용자 시나리오

Agent Workspace의 사용자 시나리오는 사용자가 실제로 업무를 시작하고, Workflow를 확인·수정·실행하며, 결과와 Artifact를 관리하고 다시 재사용하는 전체 흐름을 기준으로 구성한다.

{% hint style="info" %}
**Task First → Workflow Second → Agent / Tool / Model Third**

사용자는 Workflow 내부 구조를 먼저 배울 필요 없이 업무에서 시작하며, 필요한 경우에만 세부 제어 수준을 확장한다.
{% endhint %}

### 핵심 사용자 경험

<table><thead><tr><th width="200.34765625">단계</th><th>사용자 경험</th></tr></thead><tbody><tr><td><strong>Start</strong></td><td>자연어로 업무를 입력하거나 추천 Workflow를 선택</td></tr><tr><td><strong>Preview &#x26; Edit</strong></td><td>생성·선택된 Workflow를 확인하고 필요한 경우 수정</td></tr><tr><td><strong>Run</strong></td><td>실행 상태, 병렬 작업, Approval, 오류를 확인</td></tr><tr><td><strong>Result</strong></td><td>Result, Artifact, Source를 확인하고 필요한 부분만 재실행</td></tr><tr><td><strong>Reuse</strong></td><td>유용한 Workflow를 저장하고 새로운 Input으로 반복 실행</td></tr></tbody></table>

### 전체 Core UX Flow

```mermaid
flowchart LR
    H[Home]

    H -->|자연어 입력| N[Task 분석]
    H -->|추천 Workflow| R[Workflow 선택]

    N --> P[Workflow Preview]
    R --> P

    P -->|바로 실행| V[Validation]
    P -->|수정| E[Workflow Editor]

    E --> V
    V --> RUN[Workflow Run]

    RUN --> A{실행 상태}
    A -->|Normal| RESULT[Result Workspace]
    A -->|Approval| RUN
    A -->|Error / Retry| RUN

    RESULT --> ART[Result · Artifact · Sources]
    ART -->|Partial Re-run| RUN
    ART -->|Workflow 수정| E
    ART -->|저장| SAVE[My Workflow]

    SAVE -->|재사용| P
```

이 구조는 단순한 직선형 과정이 아니라, 결과 확인 이후 수정·재실행·저장으로 다시 연결되는 반복 가능한 흐름이다.

***

### 1. 업무 시작

사용자는 두 가지 방식으로 업무를 시작한다.

* 자연어로 새로운 업무를 설명한다.
* 준비된 추천 Workflow에서 시작한다.

두 방식 모두 최종적으로는 `Workflow Preview`로 연결된다.

```mermaid
flowchart LR
    H[Home]

    H --> N[자연어 업무 입력]
    H --> W[추천 Workflow]

    N --> IA[업무 의도 분석]
    IA --> Q{필수 정보 충분?}

    Q -->|No| MORE[추가 정보 요청]
    MORE --> IA
    Q -->|Yes| D[Workflow Draft]

    W --> INPUT[필수 Input 입력]

    D --> P[Workflow Preview]
    INPUT --> P

    P --> RUN[실행]
    P --> EDIT[Workflow 수정]
```

#### 자연어로 새 업무 시작

사용자는 Workflow 구조를 직접 설계하지 않고 수행하려는 업무를 자연어로 설명할 수 있다.

예:

> ChatGPT, Claude, Gemini의 기능과 가격을 조사하고 장단점을 비교한 보고서를 만들어줘.

또는 파일을 첨부한 뒤 다음과 같이 요청할 수 있다.

> 이 두 문서의 변경점과 충돌되는 요구사항을 찾아줘.

시스템은 업무 의도와 필요한 입력, 제약, 결과물을 파악한 뒤 Workflow Draft를 생성한다.

업무 수행에 반드시 필요한 정보가 부족한 경우에만 사용자에게 추가 정보를 요청하고, AI가 합리적으로 결정할 수 있는 항목은 기본값을 사용한다.

생성된 Workflow는 바로 실행하지 않고 사용자가 먼저 확인할 수 있도록 Preview를 제공한다.

#### 추천 Workflow에서 시작

사용자는 준비된 Workflow를 선택해 빠르게 업무를 시작할 수 있다.

추천 Workflow는 단순한 빈 Template이 아니라 반복적으로 활용할 수 있는 업무 수행 구조다.

사용자는 전체 구조를 다시 작성하기보다 다음과 같이 업무별로 달라지는 값만 입력한다.

* 비교 대상
* 시장 또는 범위
* 조사 조건
* 결과 형식
* 추가 요구사항

추천 Workflow(Guidance) 원본은 Read-only로 보호한다. 단순 실행에서는 별도 Workflow 복사본을 만들지 않고, 사용자가 입력한 값은 `Run Input`, 실행 당시 Workflow 구조는 `Run Snapshot`으로 보존한다.

구조를 수정하려는 경우에만 `Customize`를 통해 원본과 독립된 Custom Workflow를 생성한다.

```
Guidance
├─ Run → Run Input + Run Snapshot
└─ Customize → Custom Workflow
```

핵심 원칙은 다음과 같다.

> **Workflow는 업무 수행 구조를 제공하고, 자연어는 해당 Workflow에 필요한 값을 채운다.**

***

### 2. Workflow 확인 및 수정

사용자는 생성되거나 제공된 Workflow를 Visual Editor에서 확인하고 직접 수정할 수 있다.

Workflow는 단순한 직렬 Chain이 아니라 Node와 Edge를 기반으로 한 Graph 구조를 사용한다.

```mermaid
flowchart LR
    I[Input] --> P[Plan]

    P --> F[Feature Research]
    P --> PR[Price Research]
    P --> U[User Research]

    F --> C[Compare]
    PR --> C
    U --> C

    C --> R[Generate Report]
```

Graph 구조를 통해 다음을 지원한다.

* 서로 의존하지 않는 Step의 병렬 실행
* 하나의 Output을 여러 Step에서 재사용하는 Fan-out
* 여러 Step 결과를 하나의 Step에서 결합하는 Fan-in
* Dependency 기반 실행 및 재실행

사용자는 Canvas를 직접 편집하거나 자연어로 Workflow 변경을 요청할 수 있다.

예:

> 가격 조사와 기능 조사를 병렬로 실행해줘.

구조적으로 영향이 큰 AI 변경은 즉시 적용하지 않고 변경 Preview를 제공한다.

Workflow 실행 전에는 필수 Input, Node 연결 상태, Tool 및 Provider 사용 가능 여부, Permission, Output 설정 등을 검증한다.

#### Progressive Control

사용자 숙련도별로 별도 Mode를 만들지 않는다.

같은 Workflow에서 사용자가 원하는 만큼 제어 수준을 확장한다.

```
기본 사용
AI가 대부분 자동 결정
↓
선택적 직접 제어
Node / Tool / Model 직접 수정
↓
고급 제어
Retry / Timeout / Permission / Output 설정
```

기본적으로 Model과 Tool은 `Auto`로 두고, 사용자가 직접 제어하려는 경우에만 세부 설정을 노출한다.

***

### 3. Workflow 실행

Workflow 실행 중 사용자는 현재 어떤 단계가 실행 중인지, 무엇이 완료됐는지, 어떤 작업이 동시에 실행되고 있는지 확인할 수 있어야 한다.

실행 화면은 Editor와 별개의 제품처럼 분리하지 않고 동일한 Workflow Graph 위에 실행 상태를 표시하는 방식을 기본으로 한다.

```mermaid
flowchart LR
    INPUT["✓ Input"] --> PLAN["✓ Plan"]

    PLAN --> A["✓ ChatGPT 조사"]
    PLAN --> B["◉ Claude 조사"]
    PLAN --> C["! Gemini 조사"]

    A --> COMP["○ 비교 분석"]
    B --> COMP
    C --> COMP

    COMP --> REPORT["○ Report"]
```

사용자에게는 복잡한 내부 상태보다 다음과 같이 단순화된 상태를 우선 제공한다.

* `○ Pending`
* `◉ Running`
* `✓ Completed`
* `! Attention`
* `× Failed`
* `– Skipped`
* `⊘ Cancelled`

이 가운데 사용자의 승인을 기다리는 단계(`WAITING_APPROVAL`)는 `! Attention`에 속하지만 「승인 대기」 문구와 전용 아이콘으로 구분해 표시한다.

#### Approval과 오류 처리

메일 전송, 파일 덮어쓰기, 외부 서비스로 데이터 전달처럼 사용자 확인이 필요한 행동에는 Approval을 요청할 수 있다.

오류가 발생한 경우 전체 Workflow 실패로만 표현하지 않고 문제가 발생한 Step을 기준으로 표시한다.

```mermaid
flowchart LR
    RUN[Running] --> CHECK{사용자 개입 필요?}

    CHECK -->|No| NEXT[다음 Step]
    CHECK -->|Approval| APPROVAL[사용자 승인]
    CHECK -->|Error| ERROR[오류 확인]

    APPROVAL -->|승인| NEXT
    APPROVAL -->|거부| STOP[해당 Branch 중단]

    ERROR -->|Retry| RUN
    ERROR -->|수정| EDIT[Workflow 수정]
```

승인이 필요한 Branch가 대기 중이더라도 독립적으로 실행 가능한 다른 Branch는 계속 진행할 수 있다.

#### Retry / Resume

실패하거나 중단된 경우 전체 Workflow를 처음부터 다시 실행하지 않고 필요한 범위부터 재실행할 수 있도록 한다.

* This step
* From this step
* Entire workflow

앱 종료나 실행 중단 이후에도 가능한 경우 완료된 Step을 유지하고 남은 Step부터 이어서 실행할 수 있도록 한다.

***

### 4. Result Workspace

Workflow 완료 후 결과를 단순한 Chat 응답으로 끝내지 않는다.

Result는 Workspace에 지속적으로 남으며, 사용자는 결과와 함께 생성된 Artifact, Source, 실행 정보를 확인할 수 있다.

```mermaid
flowchart LR
    RUN[Workflow Run] --> RESULT[Result Workspace]

    RESULT --> R[Result]
    RESULT --> A[Artifacts]
    RESULT --> S[Sources]
    RESULT --> D[Run Details]

    RESULT -->|Partial Re-run| RUN
    RESULT -->|Workflow 수정| EDIT[Workflow Editor]
    EDIT --> RUN

    RESULT -->|저장| W[Saved Workflow]
    W -->|새 Input| RUN
```

#### Result

Result는 사용자가 최종적으로 확인하는 분석, 판단 또는 업무 결과다.

#### Artifact

Artifact는 특정 Run에서 생성되거나 사용된 데이터 중 Workflow 실행 이후에도 보존·추적·열람·재사용할 가치가 있는 객체다.

Artifact는 File에만 한정하지 않는다.

* Document
* File
* Data
* Message
* Task
* Record
* Structured Result

Step 사이의 데이터 전달은 Edge를 통해 `Output`으로 수행한다. Artifact는 해당 Output 또는 외부 입력 중 실행 이후에도 보존할 가치가 있는 데이터를 별도 객체로 관리한다.

```
[Research] → research_result (Output) → [Compare]
                                      ↓
                           research.json (Artifact)

[Compare] → comparison_result (Output) → [Generate Report]
                                             ↓
                                  comparison.xlsx (Artifact)

[Generate Report]
        ↓
report.docx (Artifact)
```

#### Source

Research Workflow에서는 조사에 사용된 Source를 별도로 관리하며, 가능한 경우 주요 결과와 해당 결과의 근거가 되는 Source를 연결한다.

#### Partial Re-run

일부 정보만 갱신해야 하는 경우 전체 Workflow를 다시 실행하지 않고 영향받는 Step만 재실행한다.

예:

> 가격 정보만 최신 기준으로 다시 조사해줘.

```
✓ Input
✓ Feature Research
↻ Price Research
○ Compare
○ Report
```

후속 Step이 변경된 결과에 의존하는 경우 재실행 영향 범위를 사용자에게 먼저 보여준다.

***

### 5. Workflow 저장 및 재사용

Workflow와 실제 실행 기록은 서로 다른 개념으로 관리한다.

```
Workflow
│
├─ Run #1
├─ Run #2
├─ Run #3
└─ Run #4
```

Workflow는 반복 가능한 실행 정의이고, Run은 특정 시점에 수행된 실제 실행 기록이다.

자연어로 생성한 일회성 Workflow를 모두 자동으로 Library에 저장하지 않는다.

```
Generated Workflow
↓
Temporary Workflow
↓
Run
↓
Result
↓
저장 여부 선택
```

사용자가 반복적으로 활용하려는 경우에만 My Workflow로 저장한다.

저장된 Workflow는 새로운 Input으로 다시 실행할 수 있다.

```
Workflow
+
Run Input
↓
Run
└─ Run Snapshot
```

특정 실행의 Input은 Workflow 정의 자체를 변경하지 않는다.

Workflow가 수정된 이후에도 과거 Run은 각 실행 시점에 저장된 `Run Snapshot`을 기준으로 확인할 수 있어야 한다.

```
Current Workflow
A → B → C
   ↓
Run #1 Snapshot
A → B → C

Workflow 수정
A → B → D → C
   ↓
Run #2 Snapshot
A → B → D → C
```

***

### 6. 사용자 시나리오 설계 원칙

Agent Workspace의 사용자 시나리오는 다음 원칙을 따른다.

1. 사용자는 업무 목적에서 시작한다.
2. Workflow는 실행 전에 확인할 수 있어야 한다.
3. 자연어 수정과 직접 Canvas 편집을 함께 지원한다.
4. 사용자가 Agent, Model, Tool 구조를 반드시 이해하도록 요구하지 않는다.
5. Workflow는 Graph 기반으로 구성하고 병렬 실행을 지원한다.
6. 실행 상태와 오류는 Step 단위로 이해할 수 있어야 한다.
7. 중요한 외부 행동에는 사용자 Approval을 요구할 수 있다.
8. 필요한 경우 전체 Workflow가 아니라 일부 Step만 재실행한다.
9. Result와 Artifact를 구분하여 관리한다.
10. 유용한 Workflow는 저장하고 반복적으로 재사용할 수 있어야 한다.

이 사용자 시나리오는 `03. Requirements`, `04. Workflow & Knowledge`, `05. System Design`의 상세 정의와 일관되게 유지한다.
