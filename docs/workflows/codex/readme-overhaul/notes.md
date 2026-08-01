# README and Korean documentation navigation overhaul Notes

## Running Notes

- 저장소를 `/Users/tail1/Documents/ai-collaboration-harness`에 클론하고 `0673bd8`에서 `codex/readme-overhaul` 브랜치를 생성했다.
- 작업 공간 생성기는 `docs|feature|fix|test|chore|hotfix` 접두사만 지원한다. 사용자 지정 브랜치명을 유지하기 위해 `docs/readme-overhaul` 작업 공간을 `--no-checkout`으로 생성한 뒤 현재 브랜치와 일치하는 `docs/workflows/codex/readme-overhaul`로 옮겼다.
- 사용자 요청이 저장소 전반의 문서·스크립트·테스트 대조를 요구하므로 Context Budget을 Audit Read로 확장했다.
- `00-how-to-use-this-template.md`의 라이선스 안내가 현재 `LICENSE`의 MIT 조건과 불일치함을 확인했다.
- `.github/workflows/harness-validation.example.yml`은 예시라는 이름과 주석에도 불구하고 GitHub에서 활성 워크플로로 인식된다. PR 생성 후 CI 결과를 별도로 확인해야 한다.
- `Notion Issue Sync`는 현재 원격에서 `NOTION_TOKEN`과 `NOTION_DATABASE_ID`가 없어 실패한다. 구현 파일의 존재와 실제 사용 가능 상태를 구분해 소개한다.
- 공개 `JUNGLE-TEAM1/NMM_team1` 저장소에서 `AGENTS.md`, Layer Map, Development Workflow, 작업 공간, 보고서와 관련 스크립트가 함께 사용된 구조를 확인했다. 생산성·품질·팀 반응은 확인 가능한 근거가 없어 주장하지 않는다.
- 새 가이드는 AskLake 전용 용어와 자동 PR·후대 lifecycle 정책을 제외하고, 현재 독립 하네스의 9개 확인 게이트와 Git 사전 승인 규칙으로 재작성했다.
- 문서 수정 후 저장소 Markdown 102개의 구체적인 상대 링크, 셸 구문, 기본·strict·integration 검증, edge-case 테스트와 README 예시 명령을 확인했다.
- 원격 `main`은 작업 기준 커밋 `0673bd8`과 동일하고 원격 `codex/readme-overhaul` 브랜치는 아직 없다.
- 독립 문서 검토에서 `AGENTS.md`의 NMM 전용 프로젝트 정체성, 브랜치 생성·전환 승인 누락, 최소 구성의 validator 참조 파일 누락, Change Propagation 요약 누락과 PR 실행 환경 조건이 발견되어 모두 수정했다.
- 적용 가이드의 최소 구성만 임시 디렉터리에 복사해 검증했다. 현재 저장소의 과거 보고서 색인을 그대로 복사하면 누락된 보고서 링크로 실패하므로, 새 프로젝트에서는 색인 데이터 행을 비우도록 안내했고 그 상태에서 `Harness validation passed.`를 확인했다.
- draft PR #1의 `Harness Validation Example / harness`는 GitHub runner에 `rg`가 없어 실패했다. 문서 내용이나 validator 결과의 실패가 아니라 CI 환경 의존성 누락이 원인이며, 사용자 승인 후 `rg`가 없을 때만 `ripgrep`을 설치하는 단계로 보완했다.
- CI 수정 커밋 `a32d022`에서 `Install ripgrep`, 셸 구문과 하네스 검증이 모두 통과했다. `actions/checkout@v4`의 Node.js 20 deprecation 경고는 남았지만 검사 결과에는 영향을 주지 않았다.

## Decisions

- README는 상세 규칙의 복사본이 아니라 외부 소개와 문서 탐색의 진입점으로 작성한다.
- README 제목은 `Document-Driven AI Collaboration Harness`를 사용한다.
- 원격 저장소명 변경 후보는 `ai-collaboration-harness`로만 기록하고 이번 브랜치에서 원격 설정은 변경하지 않는다.
- 상세 문서의 일괄 번역은 하지 않고, 한국어 문서 색인에서 읽기 순서와 역할을 안내한다.

## Open Questions

- PR 병합 방식: CI 통과 확인 후 사용자 지시 필요
- 병합 후 원격 저장소명 변경 여부와 로컬 클론 보관 여부: 후속 승인 필요
- Notion 연동을 향후 이 범용 템플릿에서 분리하거나 비활성화할지 여부: 이번 문서 개선 범위 밖의 후속 결정

## Links / Evidence

- 저장소 규칙: `AGENTS.md`
- 문서 계층: `docs/00-layer-map.md`
- 적용 방법: `00-how-to-use-this-template.md`, `docs/16-existing-codebase-adoption.md`
- 작업·검증 규칙: `docs/08-development-workflow.md`, `docs/12-quality-gates.md`
- 구현 근거: `scripts/`, `tests/`, `.github/`
