# Guidance / 추천 구조

Agent Workspace의 Guidance는 사용자가 업무를 빠르게 시작할 수 있도록 제공하는 **Reference 기반 Sample Workflow**다. 핵심은 Sample 수를 늘리는 것이 아니라, 어떤 업무 Reference에서 어떤 수행 구조를 가져왔는지 확인 가능한 형태로 제공하는 것이다.

{% hint style="info" %}
**핵심 원칙**

* Provided Guidance는 신뢰 가능한 Reference를 분석해 제작한다.
* Reference의 역할과 Guidance의 근거를 명확히 연결한다.
* 사용자는 Guidance를 직접 탐색·선택하고, 필요하면 Custom Workflow로 자유롭게 확장한다.
* 자연어 Task 기반 Guidance 자동 매칭·추천은 초기 우선순위에서 제외한다.
{% endhint %}

### Reference와 Guidance 연결

Reference는 모두 같은 방식으로 사용하지 않는다. 기존 Research에서 정의한 역할에 따라 **업무 후보 탐색**, **범용 Pattern 추출**, **전문 Domain Workflow 검증**으로 구분한다.

<table><thead><tr><th width="229.96484375">Reference</th><th width="190.15625">역할</th><th>Guidance 적용</th></tr></thead><tbody><tr><td><strong>APQC PCF</strong></td><td>공통 업무 영역 탐색</td><td>직접적인 Workflow Sample이 아니라 추가 Guidance 후보 영역을 찾는 기준으로 활용</td></tr><tr><td><strong>Atlassian Team Playbook</strong></td><td>실제 업무 수행 단계 분석</td><td><code>Planning</code>, <code>Decision</code>, <code>Review / Improvement</code> 계열의 범용 Workflow Pattern 추출</td></tr><tr><td><strong>Double Diamond</strong></td><td>문제 해결 과정 분석</td><td><code>Research / Discovery</code> 계열의 범용 Workflow Pattern 추출</td></tr><tr><td><strong>AWS Well-Architected</strong></td><td>복합 평가 업무 검증</td><td><strong>Architecture Review</strong> Guidance 후보</td></tr><tr><td><strong>NIST SP 800-61 Rev.3 + Google SRE</strong></td><td>동적·협업 업무 검증</td><td><strong>Incident Response</strong> Guidance 후보</td></tr></tbody></table>

{% hint style="warning" %}
`경쟁사 분석`, `시장 조사`, `요구사항 분석` 등은 Custom Workflow 또는 시연 후보로 활용할 수 있다. 다만 현재 선정한 Reference만으로 해당 업무 절차를 직접 근거화하기 어렵기 때문에, Provided Guidance로 확정하려면 별도 Reference 선정과 분석이 필요하다.
{% endhint %}

### Guidance 제작 방식

Guidance는 Reference의 이름만 보고 임의로 Workflow를 만드는 방식이 아니라, 실제 시나리오와 수행 절차를 분석한 뒤 Agent Workspace 구조로 변환한다.

```mermaid
flowchart LR
    R[Reference 선정] --> S[업무 Scenario 분석]
    S --> P[반복 가능한 단계·판단 구조 추출]
    P --> W[Workflow Sample 설계]
    W --> V[검토·검증]
    V --> G[Provided Guidance]
```

Reference 분석에서는 다음 요소를 확인한다.

1. 실제 업무 절차와 순서
2. 필요한 Input과 주요 산출물
3. 반복 가능한 Work Step
4. 병렬화 가능한 작업과 Dependency
5. Human Decision / HITL 지점
6. Artifact로 보존할 결과
7. Node / Edge 구조로의 변환 가능성

세부 Step은 이 분석이 완료된 뒤 확정한다.

### 초기 Guidance 범위

초기에는 Reference와의 연결이 명확한 영역부터 검증한다.

<table><thead><tr><th width="179.71875">구분</th><th width="250.0078125">초기 대상</th><th>Reference</th></tr></thead><tbody><tr><td><strong>Generic Pattern</strong></td><td>Research / Discovery</td><td>Double Diamond</td></tr><tr><td><strong>Generic Pattern</strong></td><td>Planning / Decision / Review</td><td>Atlassian Team Playbook</td></tr><tr><td><strong>Domain Guidance</strong></td><td>Architecture Review</td><td>AWS Well-Architected</td></tr><tr><td><strong>Domain Guidance</strong></td><td>Incident Response</td><td>NIST SP 800-61 Rev.3 + Google SRE</td></tr></tbody></table>

`Generic Pattern`은 최종 사용자에게 그대로 노출할 Sample 이름을 의미하지 않는다. Reference 분석 결과를 바탕으로 실제 사용할 Guidance Sample을 구체화한다.

대표 사용자군 역시 Sample을 먼저 정한 뒤 Reference 시나리오에서 역으로 도출한다. 사용자군은 Sample 선정·검증을 위한 기준이며, 제품의 고정된 사용 모드나 분류 체계로 사용하지 않는다.

### 사용자 사용 흐름

사용자는 Provided Guidance를 직접 탐색하고 선택한다.

```mermaid
flowchart LR
    H[Provided Guidance 탐색] --> G[Guidance 선택]
    G --> P[Workflow Preview]
    P --> R[Run]
    P --> E[Edit / Customize]
    E --> C[Custom Workflow]
```

Guidance는 그대로 실행하거나 수정할 수 있다. 수정 시 원본을 변경하지 않고 Custom Workflow 복사본을 생성하며, 이후에는 원본 Guidance와 독립적으로 관리한다. 세부 실행·복제 규칙은 `Workflow 설계`의 공통 정책을 따른다.

### Custom Workflow 진입

Provided Guidance가 사용자의 목적을 다루지 않거나 처음부터 직접 구성하고 싶은 경우에는 Custom Workflow로 시작한다.

```mermaid
flowchart LR
    C[Custom Workflow] --> B[빈 Canvas에서 직접 제작]
    C --> N[자연어 Task 입력]
    N --> D[Workflow Draft 생성]
    D --> P[Preview]
    P --> R[Run]
    P --> E[Edit]
    P --> S[Save]
```

자연어 입력은 **Custom Workflow Draft 생성 경로**로 사용한다. Draft는 바로 실행하지 않고 Preview를 통해 확인·수정한 뒤 실행한다.

### 후순위 확장

초기 구현은 **Reference 기반 Provided Guidance 제공**과 **Custom Workflow 생성 경험**에 집중한다.

다음 기능은 후순위로 둔다.

* 자연어 Task와 기존 Guidance 자동 매칭
* 사용자 상황에 따른 Guidance 자동 추천
* AI 기반 Workflow 최적화 및 재구성

{% hint style="info" %}
초기 목표는 추천 알고리즘 자체가 아니라 **신뢰 가능한 업무 수행 방법을 실제 실행 가능한 Workflow로 연결하는 경험을 검증하는 것**이다.
{% endhint %}
