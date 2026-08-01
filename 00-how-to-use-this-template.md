# 협업 하네스 적용 방법

이 저장소는 다른 소프트웨어 프로젝트에 복사해서 쓰는 AI 협업 운영 템플릿입니다.

처음 방문했다면 [프로젝트 개요](README.md)를 확인하세요. 팀에서 실제로 사용하는 흐름은 [팀 사용 가이드](docs/team-usage-guide.md), 전체 문서의 위치는 [한국어 문서 지도](docs/README.md)에서 찾을 수 있습니다.

## 새 프로젝트에 적용

1. 필요한 문서와 `scripts/`, `tests/`, 선택한 `.github/` 템플릿을 새 프로젝트 루트로 복사한다.
2. 대상 프로젝트에 맞게 자리표시자를 바꾼다.
3. 팀원과 `docs/team-usage-guide.md`를 함께 읽고 사람·AI의 책임과 Git 승인 경계를 확인한다.
4. `docs/00-layer-map.md`에서 각 레이어가 실제 파일을 가리키게 한다.
5. `docs/01-product-planning.md`에 제품 범위, 비범위, 성공 기준을 먼저 적는다.
6. `docs/02-architecture.md`와 `docs/03-interface-reference.md`에 구조와 계약을 적는다.
7. `docs/04-development-guide.md`에 실행, 테스트, 브랜치, 환경 규칙을 적는다.
8. `docs/05-acceptance-scenarios-and-checklist.md`에 수용 시나리오를 정의한다.
9. `docs/06-regression-and-failure-scenarios.md`에 깨지면 안 되는 동작과 실패 조건을 정의한다.
10. `docs/07-manual-verification-playbook.md`와 `docs/manual-verification/`에 수동 검증 절차를 연결한다.
11. `docs/08-development-workflow.md`에 Phase queue를 만든다.
12. `docs/09-collaboration-agreement.md`에 팀 협의 기준을 확인하거나 필요한 만큼 줄인다.
13. `docs/11-git-sync-policy.md`에서 main 최신화, PR 통합, 충돌 확인 관문을 프로젝트 방식에 맞춘다.
14. `docs/12-quality-gates.md`에서 TDD 적용 기준과 CI/CD 품질 게이트를 프로젝트 방식에 맞춘다.
15. `docs/13-human-command-flow.md`에서 사람이 AI에게 줄 실제 명령 흐름을 확인한다.
16. `docs/14-decision-option-brief.md`에서 고영향 선택 후보 비교 형식을 확인한다.
17. `docs/15-context-budget-rule.md`에서 Lite/Escalate/Audit Read 기준을 확인한다.
18. 이미 코드베이스가 있는 repo라면 `docs/16-existing-codebase-adoption.md`로 baseline + next-change 적용을 먼저 한다.
19. 사람의 명시적인 브랜치·작업 공간 요청 또는 Git Sync Confirm 뒤에 `scripts/start-workflow.sh`를 실행해 브랜치와 `docs/workflows/` 작업 폴더를 함께 만든다.
20. 각 Phase 또는 Hotfix가 끝날 때 `docs/reports/_template.md`를 복사해 보고서를 남긴다.
21. 보고서가 많아지면 `docs/reports/README.md`의 Latest Report Index를 관리한다.

## 기존 코드베이스에 적용

저장소에 이미 코드, 설정, 테스트, 문서, CI, PR 또는 브랜치 관례가 있다면 이 방식을 사용합니다. 적용 기준은 프로젝트의 완성 여부가 아니라 기존 코드와 운영 관성이 존재하는지입니다.

처음부터 전체 마이그레이션을 시도하거나 기존의 모든 기능에 작업 공간을 소급 생성하지 않습니다.

대신 다음 순서로 진행합니다.

1. `docs/16-existing-codebase-adoption.md`의 절차를 따른다.
2. `docs/15-context-budget-rule.md`의 Bounded Audit Read를 사용한다.
3. 현재 저장소 상태를 baseline 보고서로 남긴다.
4. 기존 실행·빌드·테스트 명령과 CI·PR·브랜치 정책을 기록한다.
5. 낡았거나 없는 문서를 gap으로 표시한다.
6. 팀원과 `docs/team-usage-guide.md`의 책임·확인 게이트를 현재 팀 방식에 맞춘다.
7. 다음 실제 변경부터 일반 브랜치 작업 공간을 사용한다.

## 브랜치 작업 공간 자동화

```bash
scripts/start-workflow.sh feature task-board "Task board MVP"
```

생성 항목:

- Git branch: `feature/task-board`
- Workspace: `docs/workflows/feature/task-board/`
- `plan.md`
- `notes.md`
- `report.md`
- `quality.md`
- `decisions.md`
- `shared-docs.md`
- `sources.md`
- `confirmations.md`
- `next-actions.md`
- `sync.md`

파일을 만들기 전에 미리 확인:

```bash
scripts/start-workflow.sh --dry-run feature task-board "Task board MVP"
```

## 자리표시자 교체

- `[TARGET_PROJECT_NAME]`
- `[ONE_LINE_PROJECT_DESCRIPTION]`
- `[REQUIREMENTS_DOC]`
- `[PRIMARY_STACK]`
- `[RUNTIME_OR_PLATFORM]`
- `[DATA_LAYER]`
- `[EXTERNAL_SERVICES]`
- `[INFRA_APPROACH]`
- `[RUN_COMMANDS]`
- `[FEATURE_OR_DOMAIN]`
- `[INTERFACE_NAME]`
- `[PHASE_NAME]`

## 최소 구성

작은 프로젝트라면 아래 파일만 유지해도 됩니다.

- `README.md`
- `00-how-to-use-this-template.md`
- `LICENSE`
- `AGENTS.md`
- `docs/team-usage-guide.md`
- `docs/00-layer-map.md`
- `docs/04-development-guide.md`
- `docs/05-acceptance-scenarios-and-checklist.md`
- `docs/06-regression-and-failure-scenarios.md`
- `docs/07-manual-verification-playbook.md`
- `docs/08-development-workflow.md`
- `docs/09-collaboration-agreement.md`
- `docs/10-next-action-menu.md`
- `docs/11-git-sync-policy.md`
- `docs/12-quality-gates.md`
- `docs/13-human-command-flow.md`
- `docs/14-decision-option-brief.md`
- `docs/15-context-budget-rule.md`
- `docs/16-existing-codebase-adoption.md`
- `docs/workflows/README.md`
- `docs/reports/README.md`
- `docs/reports/_template.md`
- `scripts/start-workflow.sh`
- `scripts/status-workflow.sh`
- `scripts/validate-harness.sh`
- `tests/workflow-edge-cases.sh`
- `.github/pull_request_template.md`
- `.github/workflows/harness-validation.example.yml`

새 대상 프로젝트에서는 현재 저장소의 과거 보고서 링크를 그대로 가져오지 않습니다. `docs/reports/README.md`의 역할과 규칙은 유지하되, `Optional: Latest Report Index` 표의 데이터 행은 비운 상태로 시작하고 실제 보고서가 생길 때만 추가하세요. 색인에 적힌 보고서 파일이 없으면 `validate-harness.sh`가 실패합니다.

스크립트 자동화를 사용하지 않는다면 대응하는 작업 공간과 검증 기록을 수동으로 만들어야 합니다. `validate-harness.sh`를 그대로 사용할 경우 위 파일과 스크립트가 기대하는 필수 문서 구조를 함께 유지하세요.

## 전체 구성

요구사항, 아키텍처, 인터페이스 계약, 수동 검증, 실행 보고서, AI 문맥 라우팅이 모두 필요한 프로젝트에서는 전체 폴더를 사용합니다.

## 라이선스

이 저장소는 MIT License를 사용합니다. 사용, 복사, 수정, 배포 조건은 [`LICENSE`](LICENSE)를 확인하세요.

## 너무 무겁게 느껴질 때

- Source of Truth 구조는 유지하되 각 문서의 활성 섹션만 채운다.
- 문서명이 달라도 `docs/00-layer-map.md`를 작은 라우팅 지도처럼 유지한다.
- 보고서는 짧게 쓴다: changed, verified, remaining, next context.
- Latest Report Index는 영역별 최신 보고서만 둔다.
- 전문 도구나 플러그인은 작업에 분명히 도움이 될 때만 사용한다.
- 새 문서는 기존 문서로 표현할 수 없을 때만 추가한다.
- 기본은 Lite Read로 시작하고, 위험 신호가 있으면 Escalate Read로 확장한다.
