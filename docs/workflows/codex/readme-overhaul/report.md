# README and Korean documentation navigation overhaul Report

## Short Report

- Type: docs
- Branch/work location: `codex/readme-overhaul`, `docs/workflows/codex/readme-overhaul`
- Date: 2026-08-01
- Workspace state: ready-for-review
- Context Budget mode: Audit Read
- Primary context read: `README.md`, `AGENTS.md`, `00-how-to-use-this-template.md`, `docs/README.md`, `docs/00-layer-map.md`, `docs/08-development-workflow.md`, `docs/09-collaboration-agreement.md`, `docs/12-quality-gates.md`~`docs/16-existing-codebase-adoption.md`, `/Users/tail1/Documents/나만무 프로젝트/docs/reports/collaboration-harness-team-usage-guide.md`
- Escalated context read: 적용·검증 주장을 대조하기 위해 `docs/01-product-planning.md`~`docs/07-manual-verification-playbook.md`, `docs/11-git-sync-policy.md`, `docs/workflows/`, 관련 `docs/reports/`, `scripts/`, `tests/`, `.github/`, `LICENSE`를 확인했다.
- Context omitted intentionally: 개별 과거 Phase 보고서 전체 본문과 현재 변경에 직접 관련 없는 템플릿 세부 항목은 읽지 않았다.
- Changed: `README.md`를 외부 소개·핵심 흐름·지원 도구·적용 경로·검증 근거·한계 중심으로 개편했다. `docs/README.md` 한국어 색인과 `docs/team-usage-guide.md` 범용 실사용 가이드를 추가하고, `00-how-to-use-this-template.md`, `AGENTS.md`, `docs/00-layer-map.md`, `docs/04-development-guide.md`, `docs/08-development-workflow.md`, `docs/09-collaboration-agreement.md`, `docs/11-git-sync-policy.md`, `docs/13-human-command-flow.md`에서 읽기 순서와 정책 위계를 연결했다. 최상위 프로젝트 정체성을 범용 하네스로 정리하고 브랜치 생성·전환까지 Git 승인 경계를 일관되게 명시했으며, 적용 안내의 라이선스 표기는 실제 `LICENSE`에 맞춰 MIT로 정정했다. PR CI에서 확인된 runner의 `rg` 누락을 해결하기 위해 workflow에 조건부 `ripgrep` 설치 단계를 추가했다.
- Verified: 저장소의 Markdown 102개에서 구체적인 상대 링크를 확인했고, README 명령어 dry run, workflow YAML, 셸 구문, default/strict/integration 하네스 검증과 workflow edge-case 테스트가 통과했다. 독립 문서 검토에서 발견한 프로젝트 정체성, 브랜치 승인, 최소 구성, 변경 전파와 PR 환경 조건 불일치를 수정하고 재검증했다. 최소 구성에는 validator가 직접 참조하는 `README.md`, 적용 가이드와 `docs/reports/README.md`를 모두 포함했으며, 그 구성만 임시 디렉터리에 복사해 과거 보고서 색인을 비운 상태에서도 `validate-harness.sh` 통과를 재현했다. 새 가이드에서 AskLake 전용 용어·후대 기능·자동 PR 정책이 유입되지 않았음을 확인했으며, 공개 `JUNGLE-TEAM1/NMM_team1` 적용 구조와 원격 `main` 기준 커밋도 다시 확인했다.
- Remaining: CI 의존성 수정 push 후 draft PR #1의 재실행 결과를 확인하고 사용자에게 merge 승인을 요청한다. PR merge·저장소명 변경·로컬 정리는 각각 후속 승인 관문을 따른다.
- Next context: `README.md`, `docs/README.md`, `docs/team-usage-guide.md`, `quality.md`, `confirmations.md`, `sync.md`, https://github.com/tail1887/-_-/pull/1
- Risk: 이전 PR CI는 runner의 `rg` 누락으로 실패했으며 수정 후 재실행 확인이 필요하다. 기존 Notion 동기화 워크플로도 필요한 secret이 없어 현재 실패한다. 이 항목들은 하네스 핵심 기능의 검증 결과로 주장하지 않는다.
