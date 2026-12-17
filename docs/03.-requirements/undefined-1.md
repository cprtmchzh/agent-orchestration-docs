# 비기능 요구사항

Agent Workspace의 비기능 요구사항은 기능이 **안정적이고 안전하며 일관된 품질로 동작하기 위한 조건**을 정의한다. 정량 기준은 구현 환경을 바탕으로 `08. Validation`에서 확정한다.

### 요구사항 분류

<table><thead><tr><th width="149.63671875">구분</th><th>범위</th></tr></thead><tbody><tr><td>NFR-PERF</td><td>성능 및 반응성</td></tr><tr><td>NFR-REL</td><td>신뢰성 및 실행 복구</td></tr><tr><td>NFR-DATA</td><td>상태 및 데이터 무결성</td></tr><tr><td>NFR-SEC</td><td>보안 및 권한</td></tr><tr><td>NFR-UX</td><td>사용성</td></tr><tr><td>NFR-COMP</td><td>호환성 및 이식성</td></tr><tr><td>NFR-EXT</td><td>확장성 및 유지보수성</td></tr><tr><td>NFR-OBS</td><td>관찰 가능성 및 진단</td></tr></tbody></table>

### 성능 및 반응성

<table><thead><tr><th width="134.84375">ID</th><th width="127.91015625">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-PERF-01</td><td>UI 반응성</td><td>장시간 실행 중에도 기본 UI 조작이 차단되지 않는다.</td></tr><tr><td>NFR-PERF-02</td><td>상태 갱신</td><td>주요 상태 변화가 적시에 표시되며 갱신 시 과도한 부하를 만들지 않는다.</td></tr><tr><td>NFR-PERF-03</td><td>병렬 부하 제어</td><td>병렬 실행이 UI와 시스템 안정성을 저해하지 않도록 동시성을 제어한다.</td></tr></tbody></table>

### 신뢰성 및 실행 복구

<table><thead><tr><th width="129.671875">ID</th><th width="145.3671875">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-REL-01</td><td>상태 영속성</td><td>복구에 필요한 Run 상태를 메모리에만 의존하지 않고 보존한다.</td></tr><tr><td>NFR-REL-02</td><td>Resume 일관성</td><td>완료 Node의 불필요한 중복 실행 없이 기존 상태와 Artifact 일관성을 유지한다.</td></tr><tr><td>NFR-REL-03</td><td>중단 시 상태 보존</td><td>비정상 중단에도 저장 완료된 상태와 Artifact가 손상되지 않는다.</td></tr><tr><td>NFR-REL-04</td><td>부분 실패 격리</td><td>한 Branch의 실패가 독립 Branch에 불필요하게 전파되지 않는다.</td></tr><tr><td>NFR-REL-05</td><td>외부 장애 격리</td><td>Provider·Tool 장애를 영향받는 실행 범위로 제한한다.</td></tr></tbody></table>

### 상태 및 데이터 무결성

<table><thead><tr><th width="134.94140625">ID</th><th width="150.1875">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-DATA-01</td><td>실행 데이터 격리</td><td>Run 데이터가 원본 Workflow나 다른 Run을 오염시키지 않는다.</td></tr><tr><td>NFR-DATA-02</td><td>Snapshot 일관성</td><td>과거 Run은 Workflow 수정 이후에도 실행 당시 의미를 유지한다.</td></tr><tr><td>NFR-DATA-03</td><td>Artifact 추적성</td><td>Artifact의 생성 Run·Node와 사용 관계를 추적할 수 있다.</td></tr><tr><td>NFR-DATA-04</td><td>저장 안정성</td><td>부분 저장으로 Workflow 또는 Run 상태가 손상되지 않는다.</td></tr></tbody></table>

### 보안 및 권한

<table><thead><tr><th width="129.6796875">ID</th><th width="188.921875">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-SEC-01</td><td>최소 권한</td><td>Agent와 Tool은 필요한 범위의 권한만 사용한다.</td></tr><tr><td>NFR-SEC-02</td><td>승인 전 Side Effect 방지</td><td>승인이 필요한 작업은 승인 전 실제 변경을 발생시키지 않는다.</td></tr><tr><td>NFR-SEC-03</td><td>권한 가시성</td><td>사용자가 요구 권한의 목적과 범위를 이해할 수 있다.</td></tr><tr><td>NFR-SEC-04</td><td>민감정보 보호</td><td>인증 및 민감 데이터가 UI, Log 등에 불필요하게 노출되지 않는다.</td></tr><tr><td>NFR-SEC-05</td><td>외부 전달 통제</td><td>외부 데이터 전달은 허용된 연결과 Permission 범위를 벗어나지 않는다.</td></tr></tbody></table>

### 사용성

<table><thead><tr><th width="124.9140625">ID</th><th width="199.8125">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-UX-01</td><td>Task First</td><td>내부 기술 개념을 몰라도 업무에서 시작할 수 있다.</td></tr><tr><td>NFR-UX-02</td><td>Progressive Disclosure</td><td>고급 설정은 필요한 경우에만 단계적으로 노출한다.</td></tr><tr><td>NFR-UX-03</td><td>일관된 경험</td><td>사용자 수준별 별도 Mode 없이 동일한 기본 경험을 유지한다.</td></tr><tr><td>NFR-UX-04</td><td>상태 이해 가능성</td><td>상세 Log 없이 진행 상태와 개입 필요 여부를 이해할 수 있다.</td></tr><tr><td>NFR-UX-05</td><td>오류 대응 가능성</td><td>오류 원인과 영향, 다음 가능한 행동을 이해할 수 있다.</td></tr></tbody></table>

### 호환성 및 이식성

<table><thead><tr><th width="140.57421875">ID</th><th width="140.06640625">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-COMP-01</td><td>크로스플랫폼</td><td>지원 OS에서 핵심 Workflow 경험을 일관되게 유지한다.</td></tr><tr><td>NFR-COMP-02</td><td>Provider 독립성</td><td>특정 LLM Provider 변경이 Workflow 재설계를 요구하지 않는다.</td></tr><tr><td>NFR-COMP-03</td><td>Tool 교체 가능성</td><td>Tool 구현 변경이 상위 Workflow에 미치는 영향을 최소화한다.</td></tr></tbody></table>

### 확장성 및 유지보수성

<table><thead><tr><th width="130.08203125">ID</th><th width="159.9453125">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-EXT-01</td><td>Capability 확장</td><td>Model·Provider·Tool 추가의 변경 영향을 제한한다.</td></tr><tr><td>NFR-EXT-02</td><td>실행 모델 확장</td><td>향후 분기·반복·Sub Workflow 확장을 방해하지 않는다.</td></tr><tr><td>NFR-EXT-03</td><td>Integration 확장</td><td>외부 서비스 연동을 Runtime에 강하게 결합하지 않는다.</td></tr><tr><td>NFR-EXT-04</td><td>책임 분리</td><td>Workflow, Runtime, Provider, Tool, Permission, Artifact, Persistence 책임을 분리한다.</td></tr></tbody></table>

### 관찰 가능성 및 진단

<table><thead><tr><th width="126.2109375">ID</th><th width="149.66015625">요구사항</th><th>품질 기준</th></tr></thead><tbody><tr><td>NFR-OBS-01</td><td>Run 추적성</td><td>Workflow → Run → Node Run → Artifact/Error 관계를 추적한다.</td></tr><tr><td>NFR-OBS-02</td><td>Activity·Log 분리</td><td>사용자 Activity와 개발용 진단 Log의 목적을 구분한다.</td></tr><tr><td>NFR-OBS-03</td><td>오류 원인 추적</td><td>오류 범위와 원인을 식별하되 민감정보는 불필요하게 기록하지 않는다.</td></tr></tbody></table>

비기능 요구사항은 기능의 존재 여부가 아니라 **해당 기능이 지켜야 하는 시스템 품질 기준**으로 사용한다.
