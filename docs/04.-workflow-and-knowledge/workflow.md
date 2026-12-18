# Workflow 설계

Agent Workspace의 Workflow는 사용자의 업무를 실행 가능한 단계로 구성한 **Node + Edge 기반 Graph**다. Guidance와 Custom은 동일한 Workflow 구조를 사용하며, 사용자는 필요한 수준까지만 실행 설정을 직접 제어한다.

{% hint style="info" %}
**핵심 원칙**

* 기본 Node는 `Input`, `Work Step`, `Output`으로 구성한다.
* Edge는 **데이터 전달 경로이자 실행 Dependency**다.
* 각 Step은 직접 연결된 선행 Node의 Output만 사용한다.
* 초기에는 순차 실행, Fan-out, Fan-in, 병렬 실행을 지원한다.
* Conditional, Loop, Cycle은 확장 범위로 둔다.
{% endhint %}

### Workflow 구조

```mermaid
flowchart LR
    I[Input]
    A[Work Step A]
    B[Work Step B]
    C[Work Step C]
    O[Output]

    I --> A
    I --> B
    A --> C
    B --> C
    C --> O
```

A와 B는 서로 의존하지 않으면 병렬 실행할 수 있다. C는 연결된 모든 선행 Step 완료 후 각 Output을 함께 사용한다.

#### Node Type

<table><thead><tr><th width="159.59375">Node Type</th><th>역할</th></tr></thead><tbody><tr><td><code>Input</code></td><td>Workflow 실행에 필요한 최초 입력 제공</td></tr><tr><td><code>Work Step</code></td><td>Prompt와 실행 설정을 기반으로 실제 업무 수행</td></tr><tr><td><code>Output</code></td><td>Workflow의 최종 결과 수집 및 전달</td></tr></tbody></table>

`Input`과 `Output`은 Workflow 전체의 시작과 종료를 나타내는 별도 Node로 유지한다. Work Step 간 데이터는 Input/Output Port와 Edge를 통해 전달한다.

#### Work Step

<table><thead><tr><th width="209.6953125">항목</th><th>정의</th></tr></thead><tbody><tr><td><code>Name</code></td><td>Canvas에서 Step 목적을 식별하는 이름</td></tr><tr><td><code>Prompt</code></td><td>Step이 수행할 작업과 지시를 정의하는 핵심 입력</td></tr><tr><td><code>Execution</code></td><td><code>Auto</code>, <code>Model</code>, <code>Agent</code> 중 실행 방식 선택</td></tr><tr><td><code>Model</code></td><td><code>Auto</code> 또는 사용자가 직접 선택</td></tr><tr><td><code>Agent</code></td><td>Agent 실행이 필요한 경우 선택하는 Optional 항목</td></tr><tr><td><code>Tools</code></td><td><code>Auto</code> 또는 사용할 Tool 직접 선택</td></tr><tr><td><code>HITL</code></td><td>사용자 확인·승인·개입 정책</td></tr><tr><td><code>Input / Output Port</code></td><td>선행·후속 Node와 데이터를 연결하는 지점</td></tr><tr><td><code>Output Persistence</code></td><td>실행 결과를 Temporary 또는 Artifact로 관리</td></tr></tbody></table>

사용자가 작성하는 업무 지시는 `Instruction + Prompt`로 나누지 않고 **Prompt 하나를 중심으로 구성**한다. System Context, Tool 정보, 선행 Output 등은 Runtime에서 필요한 형태로 조합한다.

`Execution`의 기본값은 `Auto`다. 필요한 경우에만 사용자가 Model, Agent, Tool을 직접 지정한다.

{% hint style="info" %}
Tool은 핵심 Local 기능을 직접 구현하고, 외부 기능은 API·MCP·SDK 등으로 연결한다. 실행 범위는 Permission과 Scope로 통제한다.
{% endhint %}

### 연결 및 데이터 전달

<table><thead><tr><th width="139.6796875">구조</th><th>실행 규칙</th></tr></thead><tbody><tr><td><code>1:1</code></td><td>선행 Node 완료 후 후속 Node 실행</td></tr><tr><td><code>Fan-out</code></td><td>하나의 Output을 여러 후속 Node에 전달하며 독립 Branch는 병렬 실행 가능</td></tr><tr><td><code>Fan-in</code></td><td>연결된 모든 선행 Node 완료 후 모든 결과를 함께 사용</td></tr></tbody></table>

각 Work Step은 **직접 연결된 선행 Node의 Output만 Input으로 받는다.** 이전 Workflow 전체 Context를 자동 상속하지 않는다.

여러 결과가 필요한 경우 Guidance에서는 필요한 Edge를 미리 구성하고, Custom에서는 사용자가 여러 Edge를 직접 연결한다.

> **Edge = 데이터 전달 + 실행 Dependency**

`A → B`는 A가 완료되어야 B를 실행할 수 있으며, A의 Output이 B의 Input으로 전달된다는 두 의미를 동시에 가진다.

{% hint style="warning" %}
초기 Workflow는 Cycle이 없는 방향성 Graph를 기준으로 한다. `Conditional Branch`, `Loop`, `Cycle`, `Self Loop`는 초기 범위에서 지원하지 않는다.
{% endhint %}

#### Input / Output Type

초기에는 복잡한 Schema를 강제하지 않고 `Text`, `File`, `URL`, `Structured Data`의 기본 Type만 정의한다. 명백한 Type 불일치는 Validation에서 확인하며, 세부 Schema는 필요 시 확장한다.

### Output과 Artifact

`Output`은 Node 실행 결과이며, `Artifact`는 그 결과 중 **실행 이후에도 보존·추적·열람·재사용할 가치가 있는 객체**다.

```
Output
├─ Temporary
└─ Artifact
```

모든 Output을 Artifact로 저장하지 않는다. Guidance에서는 보존 대상을 미리 지정할 수 있고, Custom에서는 필요한 Output을 Artifact로 설정할 수 있다.

### Guidance와 Custom

```mermaid
flowchart LR
    G[Guidance Workflow]
    R[Run]
    C[Customize]
    W[Custom Workflow]

    G --> R
    G --> C
    C --> W
```

* Guidance 원본은 Read-only로 보호한다.
* 단순 실행에서는 별도 Workflow 복사본을 만들지 않는다.
* 실행별 입력은 `Run Input`, 실행 당시 구조는 `Run Snapshot`으로 보존한다.
* 구조를 수정하려는 경우에만 `Customize`를 통해 Custom Workflow를 생성한다.
* 생성된 Custom Workflow는 이후 원본 Guidance와 독립적으로 관리한다.

### 실행 정책과 Validation

HITL은 별도 Node가 아니라 **Work Step별 실행 정책**으로 두며, 승인 지점은 해당 Step을 실행하기 전이다. 장기적으로는 위험 작업을 시스템이 감지해 사용자 확인을 요청(Risk-based)하고 사용자가 특정 Step에 개입 지점을 설정할 수 있도록 하되, 현재 단계에서는 사용자가 요청에 개입(확인받고 진행)을 명시했을 때만 계획 생성기가 Step 실행 전 승인을 붙인다. 위험 기반(Risk-based) 개입과 도구 승인(정책 ASK)은 정책 엔진·도구 승인 작업에서 다룬다. 승인이 필요한 Step이 거절되면 해당 Step만 제외하고 확보된 결과로 계속 진행하며(후속 Step에는 아래 `Partial Input` 허용 규칙을 적용), 최종 검토까지 도달할 수 없으면 Run을 종료한다.

Fan-in은 기본적으로 모든 선행 Node의 성공을 요구한다. 일부 결과만으로도 의미 있는 Step(최종 검토 단계 포함)은 계획에 `Partial Input` 허용을 표시할 수 있으며, 실패로 Run이 끝난 뒤 사용자가 `Retry`, `확보된 결과로 계속`(실패한 노드를 제외하고 새 Run으로 이어서 실행), `Workflow 수정` 중 하나를 선택한다. `확보된 결과로 계속`은 실패로 끝난 Run에서 그 실행에서 실패한 Step만 제외할 수 있고 사용자가 직접 선택할 때만 수행하며, 특정 단계부터 다시 실행(`Partial Re-run`)과 한 번에 함께 사용할 수 없다. 또한 선택한 Step을 제외했을 때 최종 검토 단계까지 도달할 수 없는 경우는 실행 전에 알리고 허용하지 않는다. 제외한 Step 때문에 중간 후속 Step이 실행되지 못하고 막히더라도, 그 뒤의 Step이 `Partial Input`을 허용하고 받을 입력이 하나라도 남아 있으면 빠진 입력을 비운 채 실행한다. 이 경우 일부 입력으로 실행되는 Step과 검토 단계에 누락된 갈래와 이유를 알리고 실행 결과에 부분 결과임을 표시한다.

실행 전 Validation 결과는 다음과 같이 구분한다.

<table><thead><tr><th width="140.03515625">구분</th><th>처리</th></tr></thead><tbody><tr><td><code>Error</code></td><td>실행 자체가 불가능한 문제로 Run 차단</td></tr><tr><td><code>Warning</code></td><td>실행은 가능하지만 품질·비용·안정성 문제가 예상되는 경우 사용자에게 표시</td></tr></tbody></table>

Error에는 필수 Input 누락, 연결 오류, 지원하지 않는 Graph 구조, Tool·Provider 사용 불가, Permission 부족, 명백한 Type 불일치 등이 포함된다.

{% hint style="info" %}
`AI Suggest`는 Workflow 개선 기능의 진입점만 우선 제공한다. 병렬화, Step 통합, 순서 개선 등의 AI 기반 최적화는 초기 PoC의 우선순위에서 뒤로 둔다.
{% endhint %}
