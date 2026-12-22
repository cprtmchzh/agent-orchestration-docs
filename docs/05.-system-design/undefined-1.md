# 도메인 및 실행 모델

Agent Workspace의 실행 모델은 **Workflow 정의**와 **실제 실행 기록**을 분리한다. Workflow는 반복 가능한 실행 구조이고, Run은 특정 시점의 실제 실행 기록이다.

{% hint style="info" %}
**핵심 원칙**

* Node와 Edge는 Workflow Definition 내부에 포함한다.
* Run과 NodeRun은 Workflow 정의와 분리된 실행 객체로 관리한다.
* 각 Run은 실행 당시 구조를 Run Snapshot으로 보존한다.
* Checkpoint는 Resume / Crash Recovery를 위한 실행 상태를 저장한다.
* Retry와 Partial Re-run은 기존 실행 기록을 덮어쓰지 않는다.
{% endhint %}

#### Core Domain

```mermaid
flowchart TD
    W[Workflow]
    WD[Workflow Definition]
    N[Nodes]
    E[Edges]
    R[Run]
    RI[Run Input]
    RS[Run Snapshot]
    NR[NodeRun]
    AT[Attempt]
    CP[Checkpoint]
    AR[Artifact]
    SO[Source]
    RE[Result]

    W --> WD
    WD --> N
    WD --> E
    W --> R
    R --> RI
    R --> RS
    R --> NR
    NR --> AT
    R --> CP
    R --> AR
    R --> SO
    R --> RE
```

<table><thead><tr><th width="219.5390625">객체</th><th>역할</th></tr></thead><tbody><tr><td><code>Workflow</code></td><td>반복 가능한 실행 정의</td></tr><tr><td><code>Workflow Definition</code></td><td>Node, Edge 및 실행 설정</td></tr><tr><td><code>Run</code></td><td>특정 시점의 Workflow 실행 기록</td></tr><tr><td><code>NodeRun</code></td><td>특정 Run에서 개별 Node의 실행 기록</td></tr><tr><td><code>Attempt</code></td><td>Retry를 포함한 개별 실행 시도</td></tr><tr><td><code>Run Snapshot</code></td><td>실행 시점의 Workflow 구조</td></tr><tr><td><code>Checkpoint</code></td><td>중단 후 Resume를 위한 상태</td></tr><tr><td><code>Artifact</code></td><td>실행 이후에도 보존할 산출물</td></tr><tr><td><code>Source</code></td><td>조사·분석에 사용한 근거</td></tr><tr><td><code>Result</code></td><td>Run 수준의 최종 업무 결과</td></tr></tbody></table>

### Workflow Definition

Node와 Edge는 독립적인 최상위 객체가 아니라 Workflow Definition 내부에 포함한다.

```
Workflow
└─ definition
   ├─ nodes[]
   │  ├─ Input
   │  ├─ Work Step
   │  └─ Output
   └─ edges[]
```

Workflow의 생성 출처와 저장 상태는 구분한다.

```
origin
├─ guidance
├─ generated
└─ custom

lifecycle
├─ temporary
└─ saved
```

Guidance는 원본을 그대로 실행하며, 수정이 필요한 경우 `Customize`를 통해 독립된 Custom Workflow를 생성한다. Custom Workflow는 이후 Guidance와 자동 업데이트 관계를 갖지 않는다.

Saved Custom Workflow는 Auto Save를 기본으로 한다. 별도 Workflow Version 객체는 MVP 범위에 두지 않으며, 과거 실행 구조는 Run Snapshot으로 보존한다.

### Run과 NodeRun

하나의 Workflow는 여러 Run을 가질 수 있다.

```
Workflow
├─ Run #1
├─ Run #2
└─ Run #3
```

Run은 전체 실행 단위이고, NodeRun은 각 Node의 실행 단위다.

```mermaid
flowchart LR
    R[Run] --> A[NodeRun A]
    R --> B[NodeRun B]
    R --> C[NodeRun C]
```

같은 Workflow Node라도 Run마다 입력, 상태, 결과가 달라질 수 있으므로 NodeRun은 독립적인 실행 기록으로 관리한다.

### 실행 상태

Runtime 내부 상태와 사용자에게 표시하는 상태를 분리한다.

#### Run State

```
CREATED
  ↓
READY
  ↓
RUNNING
  ├─ WAITING_APPROVAL
  ├─ PAUSING → PAUSED → RUNNING
  ├─ COMPLETED
  ├─ FAILED
  └─ CANCELLED
```

#### NodeRun State

```
PENDING
  ↓
QUEUED
  ↓
RUNNING
  ├─ WAITING_APPROVAL
  ├─ COMPLETED
  ├─ FAILED
  └─ CANCELLED

Dependency 미충족
→ BLOCKED

정책상 실행하지 않음
→ SKIPPED
```

`FAILED`는 실행을 시도한 뒤 실패한 상태이고, `BLOCKED`는 선행 실패 또는 Dependency 때문에 실행되지 못한 상태다.

장기적으로는 상주 Sidecar 위에서 같은 Run(`RUNNING`) 안에서 `WAITING_APPROVAL`로 대기했다가 이어서 실행하는 방식을 함께 지원한다. 현재 단계의 Step 실행 전 승인에서는 승인 지점 Step이 실행할 준비가 되면 실행하지 않고 `NodeRun`을 `WAITING_APPROVAL`로 둔다(실행 Slot을 점유하지 않음). 승인과 관계없는 독립 Branch는 멈추지 않고 끝까지 실행하며, 더 실행할 Step이 없을 때 Run을 `WAITING_APPROVAL`로 기록하고 종료한다. 사용자가 승인하면 원래 Run 기록은 바꾸지 않고 그 기록을 이어받는 새 Run(`parent_run_id`로 원본 참조)이 나머지를 실행한다. 거절 시에는 해당 Step만 `SKIPPED`로 제외하고 확보된 결과로 계속 진행하며, 최종 검토까지 도달할 수 없으면 Run을 종료(`CANCELLED`)한다. 같은 실행 사슬에서는 한 Step에 한 번만 승인을 묻고(자동 수정으로 다시 실행할 때는 다시 묻지 않음), 입력이 바뀌는 재실행에서는 다시 묻는다. 승인하면서 고칠 점을 적는 수정 요청은 이번 범위에 넣지 않으며, 같은 승인 대기 Run에 두 번째 결정이 오면 거부한다. 도구 승인(정책 ASK)은 이번 범위가 아니며, 정책 엔진·도구 승인 작업에서 동일한 `WAITING_APPROVAL` 상태와 승인 기록 구조를 공유하도록 자리를 둔다.

UI 상태는 다음 수준으로 단순화한다.

```
Pending
Running
Completed
Attention
Failed
Skipped
Cancelled
```

선행 실패로 실행되지 못한 내부 `BLOCKED` 상태는 UI에서 `Skipped` 배지와 선행 실패 사유 문구로 표시해 직접 실패(`Failed`) 및 취소로 인한 `Skipped`와 구분한다. 승인을 기다리는 내부 `WAITING_APPROVAL` 상태는 UI에서 `Attention`에 속하되, 배지 문구와 아이콘을 「승인 대기」로 나누고 승인 사유를 함께 표시해 다른 확인 필요 상태와 구분한다.

### Run Snapshot과 Checkpoint

두 객체의 역할은 분리한다.

<table><thead><tr><th width="159.8203125">객체</th><th>역할</th></tr></thead><tbody><tr><td><code>Run Snapshot</code></td><td>어떤 Workflow 구조로 실행했는지 보존</td></tr><tr><td><code>Checkpoint</code></td><td>어디까지 실행했는지 저장하여 Resume 지원</td></tr></tbody></table>

Workflow 구조가 이후 변경되더라도 과거 Run은 자신의 Snapshot을 기준으로 확인한다.

```
현재 Workflow
A → B → D → C

Run #1 Snapshot
A → B → C

Run #2 Snapshot
A → B → D → C
```

Checkpoint는 완료된 Node, 대기 상태 등 복구에 필요한 실행 상태를 저장하여 앱 종료나 중단 이후 이어서 실행할 수 있게 한다. Resume 및 현재 단계의 승인 대기 이후 재개 시 기존 Run을 수정하지 않고 새 Run(`parent_run_id`로 원본 참조)을 생성하며, 원래 완료된 Node의 출력은 노드 ID 기준으로 재사용한다.

### Retry와 Attempt

Retry는 기존 실행·실패 기록을 덮어쓰지 않는다. 같은 Run 안에서 일어나는 일시적 API 오류(429·5xx) 자동 Retry와 단계 재실행은 동일 NodeRun 아래 새 Attempt로 기록한다.

```
NodeRun
├─ Attempt #1 → FAILED
└─ Attempt #2 → COMPLETED
```

사용자가 실패한 단계를 다시 실행하는 Retry는 원본 Run을 수정하지 않고 새 Run(`parent_run_id`로 원본 참조)을 생성하며, 완료된 단계의 결과를 재사용하고 다시 실행하는 노드의 Attempt 번호(`sequence`)를 원래 기록에서 이어 세어 실패 원인·재시도 횟수·최종 성공 여부를 추적한다.

### Partial Re-run

Partial Re-run은 기존 Run을 수정하지 않고 **새 Run을 생성**한다.

```
Run #12
A ✓
B ✓
C ✓
D ✓

B부터 Partial Re-run
        ↓

Run #13
parent_run_id = Run #12

A → 기존 결과 재사용
B → 재실행
C → Dependency 영향으로 재실행
D → Dependency 영향으로 재실행
```

새 Run은 `parent_run_id`로 원본 Run을 참조한다. 이전 결과를 재사용한 NodeRun은 원본 NodeRun / Output을 참조하여 출처를 추적한다. 이때 다시 실행하지 않는 완료 Step은 마지막으로 완료한 결과(자동 수정이 있었다면 수정된 결과, 사용자가 본 그대로)를 재사용한다.

재실행 범위는 변경되거나 선택한 Step과 Dependency 영향을 받는 후속 Step으로 제한하며, 최종 검토 단계는 새로 실행한다. 특정 단계부터 다시 실행하는 Partial Re-run은 실패한 Step을 제외하고 이어가는 `확보된 결과로 계속`과 한 번에 함께 사용할 수 없다.

### Result, Artifact, Source

Run의 결과 정보는 역할에 따라 분리한다.

```
Run
├─ Result
├─ Artifacts
└─ Sources
```

<table><thead><tr><th width="140.2421875">객체</th><th>의미</th></tr></thead><tbody><tr><td><code>Result</code></td><td>사용자에게 제시하는 최종 해석 또는 업무 결과</td></tr><tr><td><code>Artifact</code></td><td>실행 이후에도 보존·열람·재사용할 산출물</td></tr><tr><td><code>Source</code></td><td>조사·분석에 사용한 근거</td></tr></tbody></table>

Artifact와 Source는 Run 수준에서 관리하며, NodeRun은 생성·사용 관계를 참조한다.

```mermaid
flowchart LR
    R[Run] --> RE[Result]
    R --> A[Artifact]
    R --> S[Source]
    S -->|used by| N[NodeRun]
    N -->|generates| A
    N -->|produces| O[Output]
```

```
NodeRun
├─ used_sources[]
├─ outputs[]
└─ generated_artifacts[]
```

Workflow 수정 이력 UI, Artifact Versioning, Run Diff와 같은 고급 이력 기능은 확장 범위로 둔다.
