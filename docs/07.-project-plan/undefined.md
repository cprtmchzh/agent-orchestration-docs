# 개발 방법론

Agent Workspace는 **Agile 기반 Iterative Development**를 적용한다.

본 프로젝트는 일반적인 CRUD 애플리케이션보다 Workflow Runtime, Agent 실행, Local Tool, Security Boundary, Cross-platform 동작처럼 실제 구현 과정에서 검증이 필요한 기술 요소가 많다. 따라서 전체 설계를 한 번에 고정한 뒤 구현하는 방식보다, 확정된 Architecture를 기준으로 핵심 기술을 먼저 검증하고 통합하면서 반복적으로 안정화하는 방식을 사용한다.

{% hint style="info" %}
**핵심 원칙**

MVP는 Guided 수준에서 종료하지 않고 **Advanced 수준의 실행·복구·보안 기능까지 포함한 하나의 MVP**로 정의한다.

Guided → Controlled → Advanced는 별도 제품 버전이나 사용자 Mode가 아니라 **구현과 검증의 순서**를 의미한다.
{% endhint %}

***

### 1. Iterative Development

개발은 기능을 한 번에 완성하는 방식보다 다음 Cycle을 반복하는 형태로 진행한다.

```
Plan
↓
Technical Validation / PoC
↓
Implementation
↓
Integration
↓
Test
↓
Review
↓
Next Iteration
```

각 단계에서는 이전 단계의 결과를 실제 제품 구조에 통합하고, 통합 과정에서 확인된 문제를 다음 반복에 반영한다.

이미 확정된 Product, Workflow, System Design을 기본 기준으로 사용하며, 실제 구현 결과가 기존 가정을 깨는 경우에만 관련 설계를 수정한다.

***

### 2. PoC 중심의 초기 기술 검증

PoC는 전체 개발 기간에 동일한 비중으로 수행하지 않는다.

**Foundation 단계에서 가장 많은 PoC를 수행**하여 이후 MVP 통합 과정에서 발생할 수 있는 구조적 위험을 조기에 줄인다.

초기 주요 검증 대상은 다음과 같다.

* Tauri + React + Rust 기본 실행 구조
* Node.js Runtime Sidecar
* Rust ↔ Sidecar IPC
* Canonical Workflow 검증 → 자체 DAG Scheduler 실행기
* Fan-out / Fan-in / Parallel Execution
* Provider / Tool Adapter
* SQLite Persistence 및 Checkpoint
* Retry / Resume / Crash Recovery 기반 구조
* Rust Tool Gateway와 Permission / Policy
* Windows / macOS Platform Adapter

이후 단계에서도 새로운 기술 위험이 발견되면 소규모 PoC를 수행하지만, 개발 후반으로 갈수록 PoC보다 Integration, Test, Stabilization의 비중을 높인다.

***

### 3. Advanced MVP 원칙

MVP는 단순한 Workflow 실행 Demo가 아니라 실제 제품의 핵심 구조를 검증할 수 있는 수준까지 포함한다.

MVP 범위는 다음 세 수준을 하나의 제품 안에서 단계적으로 구현한다.

```
Guided
업무 입력 → Workflow 확인 → 실행 → 결과 확인
        ↓
Controlled
Model / Agent / Tool / HITL 등 선택적 직접 제어
        ↓
Advanced
Retry / Partial Re-run / Checkpoint / Resume /
Security / Permission / Concurrency / Recovery
        ↓
Advanced MVP
```

따라서 초기 Guided 구현이 완료되더라도 이를 별도 MVP 완료 시점으로 보지 않는다.

***

### 4. Local-first 후 Cloud 확장

MVP의 실제 Workflow Runtime은 Local Desktop을 중심으로 한다.

```
Windows / macOS Desktop
├─ Workflow Runtime
├─ Local Tool
├─ SQLite
├─ Local File / Artifact
├─ Local Security
└─ Checkpoint / Recovery
```

Advanced MVP와 Cross-platform 구조를 안정화한 이후 Central Cloud를 연결한다.

Cloud는 초기 단계에서 Workflow Runtime을 서버로 이전하기 위한 구조가 아니라 다음 기능을 확장하기 위한 계층으로 사용한다.

* Account / Identity
* Device Sync
* Workflow Sync
* Workflow Sharing
* Team / Organization
* Shared Knowledge
* Policy Sync
* Metadata Sync
* Optional Artifact Sync

즉 기본 원칙은 다음과 같다.

> **Workflow Execution은 Local Desktop, Cloud는 Sync · Sharing · Organization을 담당한다.**

***

### 5. 개발 및 변경 관리

구현 작업은 GitHub 기반으로 관리한다.

* 기능 단위 Issue 관리
* Branch 기반 개발
* Pull Request를 통한 Integration
* 핵심 Contract와 Architecture 변경 시 Cross Review
* 자동화 가능한 Unit / Contract / Integration Test 수행
* 주요 Product / Architecture 결정 변경 시 GitBook 동기화

GitBook은 제품 및 기술 결정의 기준 문서로 사용하고, 실제 구현 세부사항은 Source Code와 Engineering 문서에서 관리한다.

***

### 6. 개발 우선순위

개발 우선순위는 기능 수보다 **전체 실행 경로의 완결성과 신뢰성**을 기준으로 한다.

```
기술 위험 제거
↓
End-to-End Workflow 확보
↓
Advanced MVP 완성
↓
Windows / macOS 안정화
↓
Cloud 확장
↓
최종 검증 및 개선
```

초기 PoC에 충분한 검증 비중을 두되, 프로젝트의 최종 목표는 PoC 자체가 아니라 **Advanced 수준의 기능을 포함한 실행 가능한 Cross-platform Agent Workspace를 완성하는 것**이다.
