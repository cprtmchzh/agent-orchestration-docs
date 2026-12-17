# MVP / 확장 범위

Agent Workspace의 MVP는 **Task 입력부터 실행, 결과 확인, 재사용까지 End-to-End 경험이 완성된 하나의 제품 범위**로 정의한다.

### MVP 정의

Guided, Controlled, Advanced는 별도 제품이나 사용자 Mode가 아니다. 동일한 Workspace에서 필요한 제어 기능을 점진적으로 노출한다.

<table><thead><tr><th width="139.6875">수준</th><th>목표</th></tr></thead><tbody><tr><td>Guided</td><td>Workflow 구조를 몰라도 업무를 끝까지 수행한다.</td></tr><tr><td>Controlled</td><td>Workflow 구조와 Model·Tool 설정을 직접 조정한다.</td></tr><tr><td>Advanced</td><td>복잡한 실행을 제어하고 실패·중단 이후 복구한다.</td></tr></tbody></table>

### MVP 기능 범위

<table><thead><tr><th width="145.02734375">영역</th><th width="344.734375">범위</th><th>관련 FR</th></tr></thead><tbody><tr><td>업무 시작</td><td>Task, File·URL, 추천 Workflow 입력</td><td>FR-TASK-01–03, FR-REC-01–03</td></tr><tr><td>Workflow 생성</td><td>Draft와 Preview 제공</td><td>FR-TASK-04</td></tr><tr><td>Workflow 편집</td><td>자연어·Visual Editor 기반 수정</td><td>FR-EDIT-01–06</td></tr><tr><td>실행 전 검증</td><td>Input, 연결, Provider·Tool, Permission 확인</td><td>FR-VAL-01–02</td></tr><tr><td>Graph 실행</td><td>Dependency 기반 실행과 병렬 처리</td><td>FR-RUN-01, FR-RUN-03</td></tr><tr><td>실행 상태</td><td>Step, Activity, Artifact 상태 확인</td><td>FR-RUN-02, FR-RUN-04–05</td></tr><tr><td>사용자 개입</td><td>중요 행동의 Approval 처리</td><td>FR-HITL-01–02</td></tr><tr><td>실행 복구</td><td>Retry, Resume, Crash Recovery</td><td>FR-ERR-01–05</td></tr><tr><td>결과 관리</td><td>Result, Artifact, Source, Run 관리</td><td>FR-RESULT-01–06</td></tr><tr><td>부분 재실행</td><td>필요한 Step과 후속 영향 범위 재실행</td><td>FR-RERUN-01–02</td></tr><tr><td>Workflow 관리</td><td>저장, 재사용, Run, Snapshot 관리</td><td>FR-MGMT-01–04</td></tr></tbody></table>

### MVP 완료 기준

1. 초보 사용자가 Workflow 구조를 몰라도 Task에서 Result까지 업무를 완료한다.
2. 필요한 사용자는 같은 화면에서 Workflow와 Model·Tool을 직접 조정한다.
3. 실행 상태와 오류 위치를 이해하고 필요한 조치를 선택한다.
4. 중단·일부 실패 시 가능한 경우 전체 재실행 없이 복구한다.
5. Result와 Artifact가 Run에 연결되고 Workflow를 새로운 Input으로 재사용한다.

### 개발 및 검증 방향

반복적인 PoC를 수행하되 초기에는 **Guided 수준의 완성도와 초보 사용자 사용 가능성**을 우선 검증한다. PoC 단계와 일정은 `07. Project Plan`, 검증 방법과 성공 기준은 `08. Validation`에서 정의한다.

### 확장 범위

<table><thead><tr><th width="190.1953125">영역</th><th>방향</th></tr></thead><tbody><tr><td>Workflow 구조</td><td>조건 분기, 반복 실행, Sub Workflow 지원</td></tr><tr><td>사용자 정의</td><td>Custom Agent·Tool·Script 연결</td></tr><tr><td>실행 운영</td><td>Schedule, 우선순위, Resource·비용 관리</td></tr><tr><td>개발 도구</td><td>Debugger와 단계별 실행 기능</td></tr><tr><td>Artifact</td><td>Version과 실행 결과 비교</td></tr><tr><td>협업</td><td>Review와 Comment 기반 공동 검토</td></tr><tr><td>Cloud / Organization</td><td>기기 간 동기화, Team Sharing, Organization Workspace 중앙 관리</td></tr><tr><td>Integration</td><td>외부 업무 서비스 연결 확대</td></tr></tbody></table>

확장 범위는 MVP 필수 구현에 포함하지 않으며 MVP 검증 이후 우선순위를 결정한다.
