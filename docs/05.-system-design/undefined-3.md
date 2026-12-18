# 보안 및 권한 설계

Agent Workspace의 보안 및 권한 설계는 **Agent가 행동을 요청하고, Rust Core가 정책을 판정하며, 필요한 경우 사용자가 승인하는 구조**를 기본으로 한다.

{% hint style="info" %}
**핵심 원칙**

* 로컬 시스템에 영향을 주는 실행은 Tauri / Rust Core의 보안 경계를 통과한다.
* LLM은 위험도를 최종 판단하지 않는다.
* Permission, Scope, Risk / Approval을 분리한다.
* Policy Engine은 deterministic rule 기반으로 동작한다.
* 승인 가능한 요청(ASK)과 절대 금지 요청(DENY)을 구분한다.
* Secret 원문은 Workflow, Run, Log, Artifact, Cloud에 저장하지 않는다.
* 로컬 파일 실행은 첫 범위(MVP)에서 Rust의 작업 폴더 경로 검사(앱 수준 경로 제한) 안에서 수행하며, Runtime 프로세스의 OS Sandbox와 Shell·Browser 도구는 선행 보안 조건을 갖춘 뒤 확장 범위에서 도입한다.
* 보안 정책의 의미는 Windows와 macOS에서 동일하게 유지하고, 실제 OS별 집행은 Rust Platform Adapter가 담당한다.
{% endhint %}

#### Security Decision Flow

```mermaid
flowchart LR
    RT[Node.js Workflow Runtime]
    TG[Rust Tool Gateway]
    PE[Policy Engine<br/>Capability · Scope · Risk]
    D{Decision}
    A[Approval]
    PA[Platform Security Adapter]
    W[Windows Local Executor<br/>경로 제한 · 향후 OS Sandbox]
    M[macOS Local Executor<br/>경로 제한 · 향후 OS Sandbox]
    X[Blocked]

    RT --> TG --> PE --> D
    D -->|ALLOW| PA
    D -->|ASK| A
    D -->|DENY| X
    A -->|Approved| PA
    A -->|Rejected| X
    PA --> W
    PA --> M
```

### Permission Model

권한은 세 단계로 구분한다.

<table><thead><tr><th width="169.921875">단계</th><th>역할</th></tr></thead><tbody><tr><td>Capability</td><td>해당 Tool / Action 자체를 사용할 수 있는가</td></tr><tr><td>Scope</td><td>허용된 대상과 범위 안에서 실행되는가</td></tr><tr><td>Risk / Approval</td><td>이번 실행을 자동 수행해도 되는가</td></tr></tbody></table>

```
Tool Request
   ↓
Capability
   ↓
Scope
   ↓
Risk / Approval
   ↓
ALLOW / ASK / DENY
```

### Policy Engine

보안 판단은 Rust Core 내부의 deterministic Policy Engine이 담당한다.

Policy Engine은 다음 정보를 기준으로 판정한다.

* Tool Registry
* Capability
* Scope
* Action Risk
* Target / Resource
* Runtime Context
* User / Workflow Policy

결과는 세 종류로 제한한다.

```
ALLOW
→ 바로 실행

ASK
→ 사용자 승인 필요

DENY
→ 승인 여부와 관계없이 실행 금지
```

명시적인 Deny Rule은 Allow보다 우선하며, System-level DENY는 사용자 승인으로 우회할 수 없다.

#### Tool Registry

모든 Tool Action은 사전에 Registry에 등록한다.

```
file.read
- capability: filesystem.read
- base_risk: LOW

file.create
- capability: filesystem.write
- base_risk: MEDIUM

file.overwrite
- capability: filesystem.write
- base_risk: HIGH

file.delete
- capability: filesystem.delete
- base_risk: HIGH

shell.execute  # 확장 범위 (OS Sandbox 또는 격리 실행 환경 확보 후 등록)
- capability: shell.execute
- base_risk: HIGH
```

첫 범위(MVP)에서는 파일 도구(`file.read`, `file.create`, `file.overwrite`, `file.delete`) 중심으로 Registry에 등록한다. Shell 도구는 OS Sandbox 또는 격리 실행 환경 확보 후, Browser 도구는 내부망 접근·세션 격리 설계 후 확장 범위에서 등록하며, 등록되지 않은 Action은 실행하지 않는다.

### Risk Model

Risk는 Tool 자체에 고정하지 않고 **Action + Scope + Target / Context**를 함께 평가한다. 첫 범위(MVP)의 위험 기반 승인은 도구 동작에 등록된 위험도(Base Risk)와 결정적 문맥 보정(Context Modifier)으로만 판정하며, 단계 지시문 텍스트로 위험을 짐작하지 않는다.

```
Base Risk
   +
Context Modifier
   ↓
Final Risk
```

<table><thead><tr><th width="109.8125">Risk</th><th width="220.10546875">기본 처리</th><th>예</th></tr></thead><tbody><tr><td>LOW</td><td>자동 실행 가능</td><td>허용된 작업 폴더 내부 파일 읽기, 상태 조회</td></tr><tr><td>MEDIUM</td><td>정책에 따라 자동 또는 승인</td><td>새 파일 생성, 일반 외부 API 전송(확장 범위)</td></tr><tr><td>HIGH</td><td>사용자 승인 필요</td><td>파일 덮어쓰기 / 삭제, Shell(확장 범위), 민감 데이터 외부 전송(확장 범위)</td></tr></tbody></table>

Scope 밖 접근이나 시스템 금지 자원은 Risk 상향이 아니라 DENY로 처리할 수 있다.

### HITL과 Tool Approval

Work Step의 HITL Policy와 실제 Tool Approval은 분리한다.

```
HITL Policy
= Workflow 수준의 사용자 개입 정책

Tool Approval
= 특정 위험 행동의 실행 허가
```

장기적인 기본 HITL 정책은 Risk-based로 두되, 현재 단계에서는 사용자가 요청에 개입(확인받고 진행)을 명시한 경우에만 계획 생성기가 Step 실행 전 승인 지점을 붙인다. 위험을 시스템이 감지해 묻는 Risk-based 개입과 도구 승인(정책 ASK)은 정책 엔진·도구 승인 작업에서 다루며, 현재 단계에서는 대기 상태(`WAITING_APPROVAL`)와 승인 기록 이름만 함께 쓸 수 있도록 자리를 둔다. 도구 승인에서 Risk-based 판정의 첫 범위는 도구 동작에 등록된 위험도와 결정적 문맥 보정으로 수행하며, 단계 지시문으로 위험을 짐작하지 않는다.

장기적인 승인 범위는 다음 4단계를 지원할 수 있다.

```
이번 1회만 허용
이번 Run 동안 허용
이 Workflow에서 허용
거부
```

High Risk Action은 지속 허용 범위를 제한하고 기본적으로 1회 승인 중심으로 처리한다. 현재 단계의 Step 실행 전 승인에서는 같은 실행 사슬 동안 해당 Step 허용과 거부만 우선 적용하며(같은 실행 사슬에서는 한 Step에 한 번만 묻고 자동 수정으로 다시 실행할 때는 다시 묻지 않으며, 입력이 바뀌는 재실행에서는 다시 묻는다), 승인 시 수정 요청은 넣지 않고 같은 승인 대기에 대한 두 번째 결정은 거부한다. 1회·Run·Workflow 단위의 세분화된 승인 범위는 정책 엔진·도구 승인 작업에서 확장하며, 1회·Run 동안·Workflow 허가 기록의 판정 기준(Source of Truth)은 Rust가 직접 가지고 실행 기록의 승인 목록은 이력·표시용으로만 사용한다.

도구 승인 도입 시 Approval UI에는 최소 다음 정보를 표시한다.

* Tool
* Action
* Target / Resource
* 요청 이유
* Risk Level
* 영향 범위

### Scope Model

Scope는 다음 범주로 구분한다.

```
Scope
├─ File System (MVP: 계획별 작업 폴더 기본, 사용자 폴더는 확장 범위)
├─ Shell (확장 범위: OS Sandbox 또는 격리 실행 환경 확보 후)
├─ Browser (확장 범위: 내부망 접근·세션 격리 설계 후)
├─ Network (MVP: 공급자 주소 허용 목록 중심)
└─ Secret
```

<table><thead><tr><th width="135.00390625">Scope</th><th>관리 대상</th></tr></thead><tbody><tr><td>File System</td><td>허용 경로, Read / Write / Delete 범위 (MVP는 앱이 계획마다 만든 작업 폴더 기본, 사용자 폴더는 확장 범위)</td></tr><tr><td>Shell</td><td>실행 가능한 Command, Working Directory (확장 범위: OS Sandbox 또는 격리 실행 환경 확보 후 개방)</td></tr><tr><td>Browser</td><td>허용 Domain, Action (확장 범위: 내부망 접근·세션 격리 설계 후 개방)</td></tr><tr><td>Network</td><td>허용 Host, 외부 통신 범위 (MVP는 공급자 주소 허용 목록 중심)</td></tr><tr><td>Secret</td><td>접근 가능한 Secret Reference</td></tr></tbody></table>

Scope 밖 접근은 기본적으로 DENY한다.

Tool별 상세 Glob, Command Allowlist, Domain Pattern, Scope Schema는 Engineering 단계에서 정의한다.

### Platform Security Enforcement

Policy Engine은 OS와 무관한 공통 정책을 판정한다. Windows와 macOS에서 Policy 의미가 달라지지 않도록 Capability, Scope, Risk, Decision Contract는 공통으로 유지한다.

```
Tool Request
   ↓
Shared Policy Engine
   ↓
ALLOW / ASK / DENY
   ↓
Platform Security Adapter
   ├─ Windows Enforcement
   └─ macOS Enforcement
```

OS별 차이는 정책 자체가 아니라 집행 구현에서만 허용한다.

* Windows: 첫 범위(MVP)에서는 Windows 파일 경로 검사(앱 수준 경로 제한)와 Windows 자격 증명 관리자 연동을 집행하며, 프로세스·OS Sandbox 관련 API 집행은 확장 범위에서 적용
* macOS: 첫 범위(MVP)에서는 macOS 파일 경로 검사(앱 수준 경로 제한)와 macOS 키체인 연동을 집행하며, 프로세스·OS Sandbox 관련 API 집행은 확장 범위에서 적용

Platform-specific 코드는 Rust Platform Adapter 내부로 제한하고, Tool Registry와 Policy Rule은 공통 정의를 사용한다.

### Secret / API Key

Secret 원문은 일반 DB나 설정 파일에 저장하지 않는다. API 키와 Secret은 **OS 보안 저장소(macOS 키체인, Windows 자격 증명 관리자)**에 보관하며 Rust가 읽고 쓴다. 개발용 CLI에서는 `.env`를 계속 사용한다.

```
Workflow / Provider Config
        ↓
secret_ref
        ↓
Rust Secret Manager
        ↓
OS 보안 저장소 (macOS 키체인 / Windows 자격 증명 관리자)
```

```
Provider Config
├─ provider
├─ model
└─ secret_ref
```

키를 Runtime에 넘기는 시점은 현재(단발 실행 경로) Rust가 Runtime 프로세스를 띄울 때 허용 목록으로 좁힌 환경 변수로 전달하고, 상주 Sidecar가 도입된 뒤에는 요청할 때마다 Rust에서 받아 쓰는 방식으로 전환한다.

Secret 원문은 다음 위치에 저장하지 않는다.

* Workflow Snapshot
* Run / NodeRun
* Execution / Security Log
* Artifact
* Cloud Sync

Secret 접근은 Secret Scope와 Policy Engine을 통과하며, 로그와 오류 메시지에는 Redaction을 적용한다.

### Sandbox / Shell Isolation

첫 범위(MVP)에서는 Runtime 프로세스의 OS Sandbox와 Shell·Browser 도구를 제외하고, **Rust의 작업 폴더 경로 검사(앱 수준 경로 제한)**와 파일 도구를 적용한다. 작업 폴더는 **앱이 계획마다 만든 폴더**를 기본으로 하며, 사용자 폴더 지정은 다음 범위(Expansion)로 확장한다.

```
Read Only
→ 읽기 중심

Workspace Write (앱 수준 경로 제한)
→ 앱이 계획마다 만든 작업 폴더 내부 읽기 / 쓰기
→ MVP 기본 (OS Sandbox 미적용)

사용자 폴더 / OS Sandbox / Shell · Browser
→ 선행 보안 조건 확보 후 확장 범위

Full Access
→ 제한 완화
→ 확장 범위
```

첫 범위 기본 정책(작업 폴더 기준):

```
작업 폴더 내부 Read
→ 허용 가능

작업 폴더 내부 Write
→ 정책에 따라 허용

Delete / Overwrite
→ Approval

작업 폴더 밖 접근 / Write
→ DENY (사용자 폴더 Scope 확장은 다음 범위)
```

Runtime 프로세스의 OS Sandbox와 Shell·Browser 도구는 다음 선행 조건을 갖춘 뒤 확장 범위(Expansion)에서 연다.

* **OS Sandbox**: macOS / Windows OS 수준 프로세스 격리 적용
* **Shell 도구**: OS Sandbox 또는 격리 실행 환경 확보 후 개방 (Command Allowlist만으로는 충분하지 않으므로 File / Network Sandbox를 함께 적용)
* **Browser 도구**: 내부망 접근·세션 격리 설계 후 개방

### Security Audit Log

일반 실행 로그와 보안 이벤트를 분리한다.

```
Execution Log
= Workflow 실행 흐름

Security Audit Log
= 권한 요청 / 정책 판단 / 승인 결과
```

```
SecurityEvent
├─ timestamp
├─ run_id
├─ node_run_id
├─ tool_id
├─ action
├─ target / resource
├─ policy_decision
├─ risk_level
├─ approval_result
└─ reason_code
```

Secret 원문, 파일 전체 내용, 민감 Request Body는 Security Audit Log에 기록하지 않는다. 현재 단계의 Step 실행 전 승인에서는 승인자를 기록하지 않고 결정과 시각만 실행 기록에 남기며, Security Audit Log는 정책 엔진·도구 승인 작업에서 함께 도입한다.

### Security Policy Layer

정책은 계층적으로 적용한다.

```
System Policy
   ↓
User / Workspace Policy
   ↓
Workflow / Step Policy
```

<table><thead><tr><th width="230.296875">계층</th><th>역할</th></tr></thead><tbody><tr><td>System Policy</td><td>앱이 절대 넘지 못하는 강제 보안 규칙</td></tr><tr><td>User / Workspace Policy</td><td>사용자의 기본 권한과 Workspace 범위</td></tr><tr><td>Workflow / Step Policy</td><td>특정 Workflow / Step의 HITL 및 Tool 제한</td></tr></tbody></table>

하위 정책은 상위 정책을 완화할 수 없고 더 엄격하게만 만들 수 있다.

향후 Team / Organization 기능에서는 Organization Policy를 상위 계층으로 확장할 수 있다.

### Network / External Data Policy

Network 접근 권한과 데이터 외부 전송 권한을 분리한다.

```
Network Request
   ↓
Destination Check (공급자 주소 허용 목록)
   ↓
Secret / Token Inspection (등록된 키 값 · 개인키 / 잘 알려진 토큰 모양 검출)
   ↓
[확장 범위] Data Classification (PUBLIC · INTERNAL · SENSITIVE · SECRET)
   ↓
Scope / Policy
   ↓
Risk Evaluation
   ↓
ALLOW / ASK / DENY
```

**첫 범위(MVP) 외부 전송 전 검사:**

* **공급자 주소 허용 목록**: 허용된 공급자 Host 외 요청 차단
* **앱에 등록된 키 값 검출**: 등록된 Secret 원문이 외부 전송 본문에 포함되면 차단
* **개인키·잘 알려진 토큰 모양 검출**: 외부 전송 본문에 개인키 블록이나 잘 알려진 API 토큰 모양이 있는지 검출해 정책 판정에 넘김

**확장 범위(다음 범위) 4단계 데이터 분류:**

```
PUBLIC
INTERNAL
SENSITIVE
SECRET
```

<table><thead><tr><th width="149.55078125">Data Class</th><th>기본 처리</th></tr></thead><tbody><tr><td>PUBLIC</td><td>허용 가능</td></tr><tr><td>INTERNAL</td><td>정책에 따라 허용</td></tr><tr><td>SENSITIVE</td><td>Approval 필요</td></tr><tr><td>SECRET</td><td>외부 전송 금지</td></tr></tbody></table>

Provider 호출도 외부 데이터 전송으로 간주하므로 Outbound Policy 적용 대상이다.

### Security Failure Handling

```
ALLOW
→ 실행

ASK
→ NodeRun = WAITING_APPROVAL

사용자 승인
→ 실행 계속

사용자 거부
→ 해당 Tool Call 중단

DENY
→ 즉시 차단
```

위 정책 `ASK`에 따른 도구 승인은 정책 엔진·도구 승인 작업 범위에서 다루며, 현재 단계의 Step 실행 전 승인과 동일한 `WAITING_APPROVAL` 대기 상태 및 승인 기록 구조를 공유하도록 자리를 둔다. 보안 차단은 해당 NodeRun에서 처리하고 이후 Dependency를 평가한다. `Partial Input`을 허용하지 않는 후속 Step은 `BLOCKED`로 처리한다. 실패로 끝난 실행에서 사용자가 해당 실패 Step을 제외하고 확보된 결과로 계속 실행할 때, 중간 Step이 `BLOCKED`로 막히더라도 그 뒤 Step이 `Partial Input`을 허용하고 받을 입력이 하나라도 남아 있으면 빠진 입력을 비운 채 실행한다. 다만 제외했을 때 최종 검토까지 도달할 수 없는 경우는 실행 전에 알리고 허용하지 않는다.

```
Security Block
   ↓
NodeRun 중지
   ↓
후속 Dependency 확인
   ↓
사용자 선택
├─ Retry
├─ Workflow 수정
├─ Scope 수정 후 재시도
└─ Partial Input 허용 시 가능한 결과로 계속
```

`SECURITY_BLOCKED`, `DENIED_BY_USER` 같은 값은 내부 Reason Code로 관리하고, UI에서는 기존 `Attention` 또는 `Failed` 상태와 사유를 표시한다.

### MVP / Expansion Boundary

#### MVP

* Rust Custom Policy Engine
* Tool Registry (첫 범위는 파일 도구 중심)
* Capability / Scope / Risk 분리
* ALLOW / ASK / DENY Decision
* Risk-based Approval (도구 동작에 등록된 위험도 + 결정적 문맥 보정; 1회·Run 동안·Workflow 허가 판정 기준은 Rust 보유, 실행 기록의 승인 목록은 이력·표시용)
* 앱 수준 작업 폴더 경로 제한 (계획별 작업 폴더 기본, Rust 경로 검사; Runtime 프로세스 OS Sandbox 미적용)
* OS 보안 저장소(macOS 키체인, Windows 자격 증명 관리자) + `secret_ref` (Rust 읽기/쓰기, 개발용 CLI는 `.env` 유지; 현재는 실행 시 허용 목록 환경 변수 전달, 상주 Sidecar 도입 후 요청 시 조회로 전환)
* Security Audit Log
* 외부 전송 전 검사 기본 범위 (공급자 주소 허용 목록, 앱에 등록된 키 값, 개인키·잘 알려진 토큰 모양 검출)
* Windows / macOS Platform Security Adapter (앱 수준 경로 제한 및 OS 보안 저장소 연동)

#### Expansion

* Runtime 프로세스 OS Sandbox (Windows / macOS OS 수준 격리)
* Shell 도구 (OS Sandbox 또는 격리 실행 환경 확보 후 개방)
* Browser 도구 (내부망 접근·세션 격리 설계 후 개방)
* 사용자 지정 작업 폴더 Scope 확장
* 4단계 Data Classification (`PUBLIC`·`INTERNAL`·`SENSITIVE`·`SECRET`) 및 고급 Data Classification
* Tool별 상세 Scope Rule Set
* Organization Policy
* External Policy Engine / Policy Language
* Full Access Sandbox Mode
* Cloud Policy Sync

조직별 세부 권한과 정책 규모가 커지는 시점에는 외부 Authorization Policy Engine 도입을 검토할 수 있다.
