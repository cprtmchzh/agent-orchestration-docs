# 기능 요구사항

Agent Workspace의 기능 요구사항은 사용자가 **업무를 시작하고, Workflow를 확인·수정·실행하며, 결과와 Artifact를 관리하고 다시 재사용하는 전체 흐름**을 기준으로 정의한다.

요구사항은 특정 UI Component나 구현 기술보다 **제품이 제공해야 하는 동작과 책임**을 중심으로 작성한다. 세부 우선순위와 MVP 포함 여부는 `MVP / 확장 범위`에서 별도로 확정한다.

{% hint style="info" %}
**기능 요구사항의 기준**

사용자는 Task에서 시작하고, 시스템은 이를 실행 가능한 Workflow로 연결한다. 사용자는 필요한 경우에만 Workflow 내부 구조와 Model·Tool·실행 설정까지 직접 제어한다.
{% endhint %}

### 요구사항 분류

<table><thead><tr><th width="199.74609375">구분</th><th>범위</th></tr></thead><tbody><tr><td>FR-TASK</td><td>업무 입력 및 Workflow 생성</td></tr><tr><td>FR-REC</td><td>추천 Workflow</td></tr><tr><td>FR-EDIT</td><td>Workflow 편집</td></tr><tr><td>FR-VAL</td><td>실행 전 검증</td></tr><tr><td>FR-RUN</td><td>Workflow 실행</td></tr><tr><td>FR-HITL</td><td>Approval 및 사용자 개입</td></tr><tr><td>FR-ERR</td><td>오류 처리 및 실행 복구</td></tr><tr><td>FR-RESULT</td><td>Result 및 Artifact</td></tr><tr><td>FR-RERUN</td><td>부분 재실행</td></tr><tr><td>FR-MGMT</td><td>Workflow 저장 및 관리</td></tr></tbody></table>

### 업무 입력 및 Workflow 생성

<table><thead><tr><th width="127.66015625">ID</th><th width="223.16796875">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-TASK-01</strong></td><td>자연어 업무 입력</td><td>사용자는 Home에서 자연어로 수행하려는 업무를 입력할 수 있어야 한다. 사용자가 Workflow 구조를 먼저 작성하도록 요구하지 않는다.</td></tr><tr><td><strong>FR-TASK-02</strong></td><td>파일 및 URL 입력</td><td>사용자는 업무 수행에 필요한 Local File 또는 URL을 입력 Resource로 추가할 수 있어야 한다. 외부 서비스 입력은 Integration 범위에서 확장한다.</td></tr><tr><td><strong>FR-TASK-03</strong></td><td>업무 의도 및 필수 정보 분석</td><td>시스템은 업무 목적, 대상, 주요 작업, 제약 조건, 예상 결과물을 파악하고 업무 수행에 필수적인 정보가 부족한지 판단해야 한다. 필수 정보가 부족한 경우에만 추가 입력을 요청한다.</td></tr><tr><td><strong>FR-TASK-04</strong></td><td>Workflow Draft 및 Preview</td><td>시스템은 입력을 기반으로 주요 Step, 실행 흐름, 예상 결과물을 포함한 Workflow Draft를 생성하고 실행 전에 사용자가 확인할 수 있도록 Preview를 제공해야 한다. 사용자는 Preview에서 실행 또는 수정을 선택할 수 있어야 한다.</td></tr></tbody></table>

### 추천 Workflow

<table><thead><tr><th width="118.03515625">ID</th><th width="210.21875">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-REC-01</strong></td><td>추천 Workflow 제공</td><td>Home은 반복적으로 활용할 수 있는 준비된 Workflow를 제공할 수 있어야 한다. 추천 Workflow는 단순 Prompt가 아니라 재사용 가능한 업무 수행 구조로 정의한다.</td></tr><tr><td><strong>FR-REC-02</strong></td><td>Workflow Input Mapping</td><td>추천 Workflow는 필요한 Input을 정의할 수 있어야 하며, 사용자의 자연어 입력에서 대상·범위·시장·결과 형식 등의 값을 추출해 해당 Input에 연결할 수 있어야 한다.</td></tr><tr><td><strong>FR-REC-03</strong></td><td>Guidance 원본 보호 및 Customize</td><td>추천 Workflow(Guidance) 원본은 Read-only로 유지해야 한다. 단순 실행에서는 복사본을 생성하지 않고 Run Input과 Run Snapshot을 사용하며, 구조를 수정하려는 경우에만 Customize를 통해 원본과 독립된 Custom Workflow를 생성해야 한다.</td></tr></tbody></table>

### Workflow 편집

<table><thead><tr><th width="123.375">ID</th><th width="228.3046875">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-EDIT-01</strong></td><td>Graph 기반 Workflow 시각화</td><td>Workflow는 Node와 Edge 기반 Graph로 표현되어야 하며, 직렬 실행뿐 아니라 Fan-out, Fan-in, Dependency 및 병렬 실행 구조를 나타낼 수 있어야 한다.</td></tr><tr><td><strong>FR-EDIT-02</strong></td><td>Node / Edge 편집</td><td>사용자는 Node 추가·삭제·이동과 Node 간 연결 생성·변경·제거를 수행할 수 있어야 한다. Desktop 환경에서는 Drag &#x26; Drop과 기본 편집 단축키를 지원하는 방향을 따른다.</td></tr><tr><td><strong>FR-EDIT-03</strong></td><td>직접 편집과 자연어 편집</td><td>사용자는 Canvas를 직접 조작하거나 자연어로 Workflow 변경을 요청할 수 있어야 한다. 두 방식은 동일한 Workflow 정의를 수정한다. 자연어 편집은 수행 순서와 방법뿐 아니라 결과물의 형식과 구성까지 바꿀 수 있다. 기존과 전혀 다른 업무로 바꾸는 요청은 새 업무로 시작하도록 안내한다.</td></tr><tr><td><strong>FR-EDIT-04</strong></td><td>Progressive Control</td><td>Node의 Prompt, Execution, Model, Agent, Tool, Output 등 주요 설정을 확인·수정할 수 있어야 한다. Model과 Tool은 Auto를 기본으로 하고, 사용자가 원하는 경우에만 Manual 및 Advanced 설정을 노출한다.</td></tr><tr><td><strong>FR-EDIT-05</strong></td><td>AI 변경 Preview</td><td>AI가 Node 추가·삭제, 병렬화, 연결 변경 등 구조적으로 영향이 큰 변경을 제안하는 경우 적용 전에 Before / After 또는 영향 범위를 확인할 수 있어야 한다.</td></tr><tr><td><strong>FR-EDIT-06</strong></td><td>편집 복구 및 자동 저장</td><td>저장된 사용자 Workflow는 Auto Save를 기본으로 하며, 사용자는 최근 편집 작업을 Undo / Redo할 수 있어야 한다. Provided Workflow 원본은 사용자 편집으로 변경되지 않아야 한다.</td></tr></tbody></table>

### 실행 전 검증

<table><thead><tr><th width="127.453125">ID</th><th width="175.69921875">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-VAL-01</strong></td><td>Workflow Validation</td><td>실행 전 필수 Input, Node 연결, 필요한 Tool과 Provider의 사용 가능 여부, Permission, Output 설정 등을 검증해야 한다. 실행할 수 없는 경우 문제 위치와 원인을 사용자에게 알려야 한다. 사용자가 Step을 지워 요청의 조건을 맡은 Step이 없어진 경우에는 실행을 막지 않고 알리며, 그 조건은 최종 검토의 확인 대상에서도 뺀다.</td></tr><tr><td><strong>FR-VAL-02</strong></td><td>위험 작업 실행 확인</td><td>모든 실행에 Confirm 단계를 강제하지 않는다. 외부 서비스로 데이터 전달, Local File 수정·삭제, 메시지 전송, 민감 권한 또는 높은 비용이 예상되는 작업 등은 필요에 따라 추가 확인 대상으로 처리할 수 있어야 한다.</td></tr></tbody></table>

### Workflow 실행

<table><thead><tr><th width="119.00390625">ID</th><th width="222.40234375">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-RUN-01</strong></td><td>Workflow 실행</td><td>Validation을 통과한 Workflow를 Run으로 생성하고 실행할 수 있어야 한다. Workflow 정의와 특정 시점의 실제 실행 기록은 분리해서 관리한다.</td></tr><tr><td><strong>FR-RUN-02</strong></td><td>실행 상태 시각화</td><td>실행 중 각 Node의 Pending, Running, Completed, Attention, Failed, Skipped, Cancelled 등 사용자 중심 상태와 현재 실행 위치를 Workflow Graph 위에서 확인할 수 있어야 한다.</td></tr><tr><td><strong>FR-RUN-03</strong></td><td>Dependency 기반 병렬 실행</td><td>서로 의존하지 않는 Node는 동시에 실행할 수 있어야 하며, 여러 선행 결과가 필요한 Node는 필요한 Dependency가 완료된 이후 실행해야 한다.</td></tr><tr><td><strong>FR-RUN-04</strong></td><td>실행 상세 및 Activity</td><td>사용자는 Node별 현재 작업, Input, 사용 중인 Tool, 진행 정보, 주요 Activity와 필요 시 상세 로그를 확인할 수 있어야 한다. 기본 화면에서는 저수준 로그를 과도하게 노출하지 않는다.</td></tr><tr><td><strong>FR-RUN-05</strong></td><td>Artifact 생성 상태</td><td>실행 과정에서 생성 중이거나 완료된 Artifact의 상태를 확인할 수 있어야 한다.</td></tr></tbody></table>

### Approval 및 사용자 개입

<table><thead><tr><th width="120.84765625">ID</th><th width="176.6796875">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-HITL-01</strong></td><td>Approval</td><td>사용자 승인이 필요한 작업은 실행 전에 Approval을 요청할 수 있어야 하며, 사용자는 내용과 영향을 확인하고 승인 또는 거부할 수 있어야 한다. 현재 단계에서는 사용자가 요청에 개입(확인받고 진행)을 명시한 경우에만 계획 생성기가 Step 실행 전 승인 지점을 붙이며, 메시지 전송·파일 덮어쓰기·삭제·외부 데이터 전달·민감 권한·고비용 작업처럼 위험을 시스템이 감지해 묻는 방식(Risk-based)과 도구 승인(정책 ASK)은 정책 엔진·도구 승인 작업에서 다룬다. 승인 시 해당 Step을 실행하고, 거부 시 해당 Step만 제외하고 확보된 결과로 계속 진행하되 최종 검토까지 도달할 수 없으면 Run을 종료한다. 같은 실행 사슬에서는 한 Step에 한 번만 승인을 묻고(자동 수정으로 다시 실행할 때는 다시 묻지 않음), 입력이 바뀌는 재실행에서는 다시 묻는다. 승인하면서 고칠 점을 적는 수정 요청은 이번 범위에 넣지 않으며, 같은 승인 대기에 두 번째 결정이 오면 거부한다.</td></tr><tr><td><strong>FR-HITL-02</strong></td><td>독립 Branch 실행 유지</td><td>특정 Branch가 Approval을 기다리는 동안 해당 Branch와 Dependency가 없는 다른 Branch는 멈추지 않고 끝까지 실행해야 한다. 현재 단계에서는 승인이 필요한 Step 앞에서 독립 Branch가 모두 완료된 뒤 Run을 승인 대기 상태로 기록하고 종료하며, 승인하면 그 기록을 이어받는 새 Run이 남은 Step을 실행한다(원래 Run 기록은 변경하지 않음). 상주 Sidecar가 도입된 이후에는 같은 Run 안에서 대기하는 방식을 추가한다.</td></tr></tbody></table>

### 오류 처리 및 실행 복구

<table><thead><tr><th width="114.69921875">ID</th><th width="247.109375">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-ERR-01</strong></td><td>Node 단위 오류 및 선행 실패 구분 표시</td><td>오류가 발생한 Node와 그 영향으로 실행되지 못한 후속 Node를 구분해 표시해야 한다. 내부 NodeRun 상태는 <code>BLOCKED</code>로 기록하되, Runtime 이벤트와 UI에서는 별도 <code>Blocked</code> 배지를 두지 않고 <code>Skipped</code>(건너뜀) 상태에 선행 실패 사유(<code>upstream_failed</code>)를 함께 표시해 직접 실패(<code>Failed</code>) 및 취소로 인한 건너뜀과 구분한다.</td></tr><tr><td><strong>FR-ERR-02</strong></td><td>Retry</td><td>실패한 실행은 현재 Step, 현재 Step 이후 또는 전체 Workflow 등 적절한 범위에서 다시 실행할 수 있어야 한다. 초기 UI에서는 단순한 Retry를 우선 제공한다.</td></tr><tr><td><strong>FR-ERR-03</strong></td><td>부분 실패 처리</td><td>병렬 Branch 일부가 실패하더라도 Workflow가 반드시 즉시 전체 실패하지 않아야 한다. 실패로 끝난 실행에서 사용자가 직접 선택하면 실패 Branch를 재시도하거나, 그 실행에서 실패한 Step만 제외하고 확보된 결과로 계속 진행할 수 있어야 한다. 확보된 결과로 계속은 특정 단계부터 다시 실행(Partial Re-run)과 한 번에 함께 사용할 수 없으며, 제외했을 때 최종 검토까지 도달할 수 없는 경우는 실행 전에 알리고 허용하지 않는다. 제외한 Step 때문에 중간 Step이 막히더라도 그 뒤 Step이 일부 입력을 허용하고 받을 입력이 하나라도 남아 있으면 빠진 입력을 비운 채 실행하며, 최종 결과는 부분 결과로 표시한다.</td></tr><tr><td><strong>FR-ERR-04</strong></td><td>Pause / Stop / Resume</td><td>사용자는 실행을 일시 중지하거나 중단할 수 있어야 하며, 가능한 경우 완료된 Step과 Artifact를 유지한 상태에서 남은 실행을 Resume할 수 있어야 한다.</td></tr><tr><td><strong>FR-ERR-05</strong></td><td>Crash Recovery</td><td>앱 종료 또는 비정상 종료로 중단된 Stateful Run을 식별하고, 복구 가능한 경우 기존 완료 상태를 이용해 이어서 실행할 수 있어야 한다.</td></tr></tbody></table>

### Result 및 Artifact

<table><thead><tr><th width="143.453125">ID</th><th width="197.6484375">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-RESULT-01</strong></td><td>Result Workspace</td><td>Workflow 완료 후 결과를 일회성 Chat 메시지로 끝내지 않고 Workspace의 지속 가능한 상태로 제공해야 한다. 사용자는 Result, Artifacts, Sources, Run Details를 확인할 수 있어야 한다.</td></tr><tr><td><strong>FR-RESULT-02</strong></td><td>Artifact 관리</td><td>Workflow가 생성한 Document, File, Data, Message, Task, Record, Structured Result 등을 Artifact로 관리할 수 있어야 한다. 지원되는 Artifact는 Preview 또는 Open할 수 있어야 한다.</td></tr><tr><td><strong>FR-RESULT-03</strong></td><td>Artifact 관계 관리</td><td>Artifact가 어떤 Run·Node에서 생성되거나 사용되었는지 관계를 추적할 수 있어야 한다. Step 간 데이터 전달은 Edge를 통해 Output으로 수행하며, Artifact는 실행 이후에도 보존·열람·재사용할 가치가 있는 별도 객체로 관리해야 한다.</td></tr><tr><td><strong>FR-RESULT-04</strong></td><td>Source / Evidence 관리</td><td>Research 성격의 Workflow는 사용된 Source를 별도로 관리할 수 있어야 하며, 가능한 경우 Result 또는 Artifact의 주요 내용과 근거 Source를 연결할 수 있어야 한다.</td></tr><tr><td><strong>FR-RESULT-05</strong></td><td>Run Detail 및 Export</td><td>사용자는 Run의 시작·종료 시각, 실행 시간, Step, 생성 Artifact 등 주요 실행 정보를 확인할 수 있어야 하며, 결과 또는 Artifact를 Local 환경으로 내보낼 수 있어야 한다.</td></tr><tr><td><strong>FR-RESULT-06</strong></td><td>실패 Run의 중간 결과 보존</td><td>전체 Workflow가 실패하더라도 이미 완료된 Step에서 생성된 사용 가능한 Artifact는 유지해야 한다.</td></tr></tbody></table>

### 부분 재실행

<table><thead><tr><th width="140.8359375">ID</th><th width="213.55859375">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-RERUN-01</strong></td><td>결과 수정 요청</td><td>Result Workspace에서 자연어로 결과 수정을 요청할 수 있어야 한다. 시스템은 요청이 Result 수정, Artifact 수정 또는 Workflow 변경 및 재실행 중 어떤 범주인지 판단할 수 있어야 한다.</td></tr><tr><td><strong>FR-RERUN-02</strong></td><td>Partial Re-run 및 영향 계산</td><td>전체 Workflow를 다시 실행하지 않고 필요한 Step만 재실행할 수 있어야 한다. 변경된 Output을 사용하는 후속 Node를 식별하고, 함께 다시 생성되는 결과가 있다면 실행 전에 영향 범위를 사용자에게 알려야 한다. 다시 실행하지 않는 완료 Step은 마지막으로 완료한 결과(자동 수정이 있었으면 수정된 결과, 사용자가 본 그대로)를 재사용하고, 최종 검토는 새로 실행한다.</td></tr></tbody></table>

### Workflow 저장 및 관리

<table><thead><tr><th width="139.23046875">ID</th><th width="274.20703125">요구사항</th><th>정의</th></tr></thead><tbody><tr><td><strong>FR-MGMT-01</strong></td><td>Temporary Workflow 및 저장</td><td>자연어로 생성한 일회성 Workflow는 기본적으로 Temporary 상태로 실행할 수 있어야 하며, 반복 사용하려는 경우에만 사용자 Workflow로 저장할 수 있어야 한다.</td></tr><tr><td><strong>FR-MGMT-02</strong></td><td>Workflow / Run / Run Input 분리</td><td>Workflow는 반복 가능한 실행 정의, Run은 특정 시점의 실행 기록, Run Input은 해당 실행에 적용된 입력값으로 서로 분리해 관리해야 한다. 특정 Run의 Input이 Workflow 정의 자체를 변경해서는 안 된다.</td></tr><tr><td><strong>FR-MGMT-03</strong></td><td>Workflow 재사용 및 관리</td><td>저장된 Workflow는 새로운 Input으로 다시 실행할 수 있어야 하며, Duplicate, 이름 변경, 삭제와 Run History 확인을 지원해야 한다. 삭제할 때는 실행 기록과 결과물을 함께 지울지 사용자가 고르며, 기본은 Workflow만 지우고 기록과 결과물은 남긴다. 지운 Workflow는 30일 동안 되돌릴 수 있다.</td></tr><tr><td><strong>FR-MGMT-04</strong></td><td>실행 당시 Workflow Snapshot 보존</td><td>Workflow가 이후 수정되더라도 과거 Run은 실행 당시 사용한 Workflow 구조를 기준으로 확인할 수 있어야 한다.</td></tr></tbody></table>

### 기능 요구사항의 연결

```mermaid
flowchart LR
    A[Task 입력]
    --> B[Workflow 생성 / 선택]
    --> C[Preview & Edit]
    --> D[Validation]
    --> E[Run]
    --> F[Result Workspace]

    E --> G[Approval / Error]
    G --> E

    F --> H[Partial Re-run]
    H --> E

    F --> I[Workflow 저장]
    I --> J[새 Input으로 재사용]
    J --> E
```

각 기능은 독립적인 메뉴의 집합이 아니라 **Task를 실행 가능한 Workflow로 연결하고, 결과를 확인·수정·재실행·재사용하는 하나의 연속된 제품 경험**을 구성한다.
