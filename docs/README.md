# 협업 하네스 문서 지도

이 문서는 상세 규칙을 복제하지 않고, 현재 목적에 맞는 문서부터 읽을 수 있도록 경로를 안내합니다. 문서 간 우선순위와 변경 전파의 기준은 [`00-layer-map.md`](00-layer-map.md), 최상위 운영 규칙은 [`../AGENTS.md`](../AGENTS.md)가 담당합니다.

## 목적별 읽기 순서

### 처음 방문한 사람

1. [`README.md`](../README.md) — 프로젝트의 목적, 핵심 구조, 자동화 범위와 한계
2. [`team-usage-guide.md`](team-usage-guide.md) — 팀원의 실제 사용 흐름, 사람·AI의 책임과 요청 예시
3. [`00-how-to-use-this-template.md`](../00-how-to-use-this-template.md) — 새 프로젝트와 기존 저장소에 적용하는 방법
4. [`00-layer-map.md`](00-layer-map.md) — 각 문서의 책임과 변경 출발점
5. [`08-development-workflow.md`](08-development-workflow.md) — 브랜치와 Phase 단위의 전체 작업 흐름

### 새 프로젝트에 적용하는 사람

1. [`00-how-to-use-this-template.md`](../00-how-to-use-this-template.md)의 새 프로젝트 적용 순서를 확인합니다.
2. [`team-usage-guide.md`](team-usage-guide.md)에서 사람·AI의 책임과 Git 승인 경계를 팀원과 맞춥니다.
3. [`01-product-planning.md`](01-product-planning.md)에서 범위·비범위·성공 기준을 정합니다.
4. [`02-architecture.md`](02-architecture.md), [`03-interface-reference.md`](03-interface-reference.md), [`04-development-guide.md`](04-development-guide.md)를 대상 프로젝트에 맞게 채웁니다.
5. [`05-acceptance-scenarios-and-checklist.md`](05-acceptance-scenarios-and-checklist.md), [`06-regression-and-failure-scenarios.md`](06-regression-and-failure-scenarios.md), [`07-manual-verification-playbook.md`](07-manual-verification-playbook.md)로 완료와 실패 기준을 연결합니다.
6. [`08-development-workflow.md`](08-development-workflow.md)와 [`workflows/README.md`](workflows/README.md)를 따라 첫 실제 작업 공간을 만듭니다.

`02-architecture.md`와 `03-interface-reference.md`는 이 하네스 자체의 완성된 설계 문서가 아니라 대상 프로젝트에서 채우는 범용 템플릿입니다.

### 기존 코드베이스에 적용하는 사람

1. [`16-existing-codebase-adoption.md`](16-existing-codebase-adoption.md)에서 baseline + next-change 방식을 확인합니다.
2. [`15-context-budget-rule.md`](15-context-budget-rule.md)의 Bounded Audit Read 범위로 현재 코드, 문서, 테스트, CI, Git 관례를 조사합니다.
3. [`04-development-guide.md`](04-development-guide.md), [`11-git-sync-policy.md`](11-git-sync-policy.md), [`12-quality-gates.md`](12-quality-gates.md)에 실제 명령과 정책을 연결합니다.
4. [`team-usage-guide.md`](team-usage-guide.md)의 책임과 확인 게이트를 현재 팀 방식에 맞춥니다.
5. 현재 상태와 gap을 baseline 보고서에 남긴 뒤, 다음 실제 변경부터 [`workflows/README.md`](workflows/README.md)의 브랜치 작업 공간을 사용합니다.

기존 기능마다 과거 작업 공간을 만들거나 모든 문서를 먼저 완성할 필요는 없습니다.

### AI 에이전트

1. [`../AGENTS.md`](../AGENTS.md)를 처음부터 끝까지 읽습니다.
2. 일반 사용법, 사람·AI의 책임 또는 요청 표현을 설명할 때는 [`team-usage-guide.md`](team-usage-guide.md)에서 시작합니다.
3. 실제 변경 작업은 [`00-layer-map.md`](00-layer-map.md)에서 현재 요청의 변경 출발점과 함께 확인할 문서를 찾습니다.
4. 현재 브랜치에 대응하는 작업 공간이 있으면 `scripts/status-workflow.sh docs/workflows/<type>/<name>`으로 상태를 요약해서 확인합니다. 아직 없다면 작업 범위와 사람의 승인을 확인한 뒤 생성 절차를 따릅니다.
5. 대응 작업 공간이 있을 때 `plan.md`, `report.md`, `confirmations.md`, `quality.md`, `decisions.md`, `sync.md`를 읽습니다.
6. [`15-context-budget-rule.md`](15-context-budget-rule.md)에 따라 Lite Read로 시작하고 위험 신호가 있을 때만 읽기 범위를 넓힙니다.
7. 관련 Source of Truth와 현재 Phase를 확인한 뒤 작업합니다. 과거 보고서는 근거로 사용하되 현재 규칙보다 우선하지 않습니다.
8. 영향이 큰 선택이나 범위 확장이 필요하면 구현 전에 사람의 확인을 요청합니다.

## 문서 계층과 역할

| 계층 | 문서 | 역할 |
| --- | --- | --- |
| 라우팅 | [`00-layer-map.md`](00-layer-map.md) | 문서 책임, 변경 전파 경로, 문맥 로딩 순서를 정의합니다. |
| 제품 | [`01-product-planning.md`](01-product-planning.md) | 문제, 사용자, 목표, 범위, 성공 기준을 정의합니다. |
| 구조 | [`02-architecture.md`](02-architecture.md) | 기술 선택, 시스템 구성, 데이터 구조, 외부 연동과 운영 설계를 기록하는 대상 프로젝트용 템플릿입니다. |
| 계약 | [`03-interface-reference.md`](03-interface-reference.md) | API·CLI·UI·내부 도구 등 경계의 입력, 출력, 오류와 권한을 기록하는 템플릿입니다. |
| 개발 운영 | [`04-development-guide.md`](04-development-guide.md) | 브랜치, Git 동기화, 커밋, 테스트, 실행, CI/CD 규칙을 연결합니다. |
| 수용 | [`05-acceptance-scenarios-and-checklist.md`](05-acceptance-scenarios-and-checklist.md) | 대표 성공 흐름과 기능 완료 기준을 정의합니다. |
| 회귀·실패 | [`06-regression-and-failure-scenarios.md`](06-regression-and-failure-scenarios.md) | 깨지면 안 되는 동작과 예상 실패 조건을 정의합니다. |
| 수동 검증 | [`07-manual-verification-playbook.md`](07-manual-verification-playbook.md) | 사람이 실행할 검증 순서와 증거 기록 방식을 안내합니다. |
| 작업 흐름 | [`08-development-workflow.md`](08-development-workflow.md) | 브랜치 작업 공간, Phase 시작·완료 관문, 통합 흐름을 정의합니다. |
| 협업 | [`09-collaboration-agreement.md`](09-collaboration-agreement.md) | 역할, 합의, 사람 확인, 자동화 안전 경계를 정의합니다. |
| 팀 사용 안내 | [`team-usage-guide.md`](team-usage-guide.md) | 운영 규칙을 팀원의 실제 흐름, 책임, 요청 예시와 체크리스트로 풀어 설명합니다. |
| 다음 행동 | [`10-next-action-menu.md`](10-next-action-menu.md) | 현재 상태별로 사용자에게 제시할 다음 선택과 AI 행동을 정리합니다. |
| Git 동기화 | [`11-git-sync-policy.md`](11-git-sync-policy.md) | 시작·작업 중·병합 전 동기화와 충돌 처리의 승인 경계를 정의합니다. |
| 품질 | [`12-quality-gates.md`](12-quality-gates.md) | TDD 적용 기준, 브랜치 검사, CI/CD 게이트와 기록 방식을 정의합니다. |
| 사람 명령 | [`13-human-command-flow.md`](13-human-command-flow.md) | 기능 시작, 검증, 통합, 감사 등 상황별 실제 명령 예시를 제공합니다. |
| 의사결정 | [`14-decision-option-brief.md`](14-decision-option-brief.md) | 고영향 선택의 후보, 근거, 위험, 추천안을 비교하는 형식을 제공합니다. |
| 문맥 예산 | [`15-context-budget-rule.md`](15-context-budget-rule.md) | Lite, Escalate, Audit Read의 선택 기준과 중단 지점을 정의합니다. |
| 기존 저장소 적용 | [`16-existing-codebase-adoption.md`](16-existing-codebase-adoption.md) | 기존 코드베이스를 baseline + next-change 방식으로 도입하는 절차를 제공합니다. |
| 실행 상태 | [`workflows/README.md`](workflows/README.md) | 브랜치별 계획, 기록, 결정, 검증, 동기화와 인수인계를 관리합니다. |
| 완료 근거 | [`reports/README.md`](reports/README.md) | 완료된 Phase의 변경, 검증, 한계와 다음 문맥을 보관합니다. |

추가 예시는 [`examples/collaboration-flow-simulation.md`](examples/collaboration-flow-simulation.md), 세부 수동 검증 템플릿은 [`manual-verification/`](manual-verification/00-environment-setup.md)에서 확인할 수 있습니다.

## 변경 유형별 최초 확인 문서

| 변경 유형 | 먼저 확인 | 함께 확인할 가능성이 높은 문서 |
| --- | --- | --- |
| 제품 목표, 요구사항, 범위 | [`01-product-planning.md`](01-product-planning.md) | 수용 기준, 회귀 시나리오, 작업 흐름 |
| 아키텍처, 데이터 구조, 외부 연동 | [`02-architecture.md`](02-architecture.md) | 인터페이스, 개발 가이드, 검증 문서 |
| API·CLI·UI·도구 계약 | [`03-interface-reference.md`](03-interface-reference.md) | 아키텍처, 수용·회귀 기준, 수동 검증 |
| 실행 명령, 브랜치, 테스트, CI/CD | [`04-development-guide.md`](04-development-guide.md) | Git 동기화, 품질 게이트, 작업 흐름 |
| 기대 동작과 완료 조건 | [`05-acceptance-scenarios-and-checklist.md`](05-acceptance-scenarios-and-checklist.md) | 회귀·실패, 수동 검증, Phase 계획 |
| 장애, 실패 처리, 기존 동작 보호 | [`06-regression-and-failure-scenarios.md`](06-regression-and-failure-scenarios.md) | 수용 기준, 수동 검증, 품질 게이트 |
| 브랜치 작업의 범위·순서 | 현재 `docs/workflows/.../plan.md` | [`08-development-workflow.md`](08-development-workflow.md), 관련 Source of Truth |
| 협업 방식 또는 승인 경계 | [`09-collaboration-agreement.md`](09-collaboration-agreement.md) | 사람 명령, Git 동기화, 품질 게이트 |
| 팀 사용법, 사람·AI 책임, 요청 표현 | [`team-usage-guide.md`](team-usage-guide.md) | 협업 규칙, 사람 명령, Git 동기화, 현재 작업 공간 |
| merge, rebase, pull, push, PR | [`11-git-sync-policy.md`](11-git-sync-policy.md) | 현재 작업 공간의 `sync.md`, `confirmations.md` |
| 중요한 기술·제품 선택 | [`14-decision-option-brief.md`](14-decision-option-brief.md) | 현재 작업 공간의 `decisions.md`, 관련 Source of Truth |
| 읽을 문서가 너무 많거나 위험 범위가 불명확함 | [`15-context-budget-rule.md`](15-context-budget-rule.md) | [`00-layer-map.md`](00-layer-map.md), 현재 작업 공간 |
| 기존 저장소에 하네스 도입 | [`16-existing-codebase-adoption.md`](16-existing-codebase-adoption.md) | 개발 가이드, Git 정책, 품질 게이트, baseline 보고서 |

변경 유형이 둘 이상 겹치면 [`00-layer-map.md`](00-layer-map.md)의 전파 경로를 기준으로 확인 범위를 정합니다. 상세 문서를 전부 읽는 것이 아니라 현재 판단과 검증에 필요한 문맥을 선택하는 것이 원칙입니다.

## 자동화와 기록 위치

| 목적 | 위치 |
| --- | --- |
| 작업 공간 생성 | [`../scripts/start-workflow.sh`](../scripts/start-workflow.sh) |
| 현재 작업 상태 요약 | [`../scripts/status-workflow.sh`](../scripts/status-workflow.sh) |
| 기본·strict·integration 구조 검증 | [`../scripts/validate-harness.sh`](../scripts/validate-harness.sh) |
| 워크플로 회귀 테스트 | [`../tests/workflow-edge-cases.sh`](../tests/workflow-edge-cases.sh) |
| PR 검토 항목 | [`../.github/pull_request_template.md`](../.github/pull_request_template.md) |
| CI 예시 | [`../.github/workflows/harness-validation.example.yml`](../.github/workflows/harness-validation.example.yml) — 예시 파일이지만 현재 위치에서는 GitHub 워크플로로 인식 |

스크립트는 문서 구조와 상태를 보조하지만, 요구사항의 타당성이나 구현의 의미적 정확성을 대신 판단하지 않습니다.
