# README and Korean documentation navigation overhaul Quality Gates

Use this file to record TDD and CI/CD evidence for this branch.

- Quality gate status: passed

## TDD Plan

- Applies: no
- Reason: 문서와 CI 의존성 설정만 변경하며 하네스 실행 로직은 바꾸지 않는다. 링크, 명령어, workflow 구문, 저장소 검증 스크립트와 회귀 테스트로 확인한다.
- Failing test first: 해당 없음
- Expected failure command/result: 해당 없음
- Pass command/result: 새 가이드와 공유 문서 연결, 독립 검토 지적 사항과 CI 의존성 수정 후 workflow YAML 구문, 셸 구문, 링크, default/strict/integration 검증, edge-case 회귀 테스트와 README dry run이 모두 통과했다.
- Refactor notes: 기능·스크립트·테스트는 수정하지 않는다.

## Branch Checks

| Check | Command | Result | Evidence |
| --- | --- | --- | --- |
| shell syntax | `bash -n scripts/start-workflow.sh scripts/status-workflow.sh scripts/validate-harness.sh tests/workflow-edge-cases.sh` | passed | 종료 코드 0 |
| relative link check | 저장소 Markdown 102개의 구체적인 로컬 상대 링크를 실제 경로와 대조 | passed | `PASS: 102 Markdown files; all concrete relative links resolve` |
| unit/focused test | 해당 없음 | skipped | 실행 코드 변경 없음 |
| integration/contract test | `tests/workflow-edge-cases.sh` | passed | `workflow edge case tests passed` |
| build/typecheck | 해당 없음 | skipped | 빌드 대상 애플리케이션이 아닌 문서 중심 템플릿 |
| harness validation | `scripts/validate-harness.sh` | passed | `Harness validation passed.` |
| strict harness validation | `scripts/validate-harness.sh --strict` | passed | ready-for-review workspace의 completion semantic checks 포함 통과 |
| integration harness validation | `scripts/validate-harness.sh --integration` | passed | ready-for-review workspace의 통합 구조·semantic checks 통과 |
| README dry run | `scripts/start-workflow.sh --dry-run feature task-board "Task board MVP"` | passed | 파일·브랜치 생성 없이 예상 경로 출력 |
| minimal package validation | 적용 가이드의 최소 구성만 임시 디렉터리에 복사하고 보고서 색인을 빈 상태로 초기화한 뒤 `scripts/validate-harness.sh` 실행 | passed | `Harness validation passed.` |
| workflow YAML | Ruby `YAML.load_file`로 `.github/workflows/harness-validation.example.yml` 파싱 | passed | `workflow yaml parsed` |
| CI dependency | `.github/workflows/harness-validation.example.yml`에서 `rg`가 없을 때 `apt-get`으로 `ripgrep` 설치 | passed locally | 실패 로그의 `rg: command not found` 원인에 한정한 최소 수정; Actions 재실행 대기 |
| workspace status | `scripts/status-workflow.sh docs/workflows/codex/readme-overhaul` | passed | 파일 누락·pending confirmation 0, 품질·결정·PR checklist 상태 정상 |
| diff hygiene | `git diff --check`; `git status --short --branch` | passed | 공백 오류 없음; 문서와 현재 작업 공간만 변경됨 |

## CI/CD Gate

- CI required: yes, after PR
- CI result: passed on commit `a32d022`; `Install ripgrep`, shell syntax, and harness validation completed successfully. 성공 실행: https://github.com/tail1887/-_-/actions/runs/30702840900/job/91376743679
- Deploy/publish required: no
- Deployment confirmation: 해당 없음
- Rollback/smoke notes: 하네스 기능 파일·스크립트·테스트는 수정하지 않았다. CI 변경은 `ripgrep` 조건부 설치 단계 하나이며, 문제가 생기면 해당 step만 되돌릴 수 있다.

## Skipped Checks

| Check | Reason | Human Confirmed |
| --- | --- | --- |
| TDD | 실행 로직을 변경하지 않는 문서 전용 작업 | 2026-08-01 사용자 목표에서 문서 범위와 검증 절차 확인 |
| build/typecheck | 빌드 가능한 애플리케이션 코드 변경 없음 | 2026-08-01 사용자 목표에서 범위 확인 |
