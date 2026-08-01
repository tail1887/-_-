# README and Korean documentation navigation overhaul Shared Document Patch Proposals

Use this file when branch work needs changes to shared Source of Truth documents.
Integration branches should read this file before merging branch work.

## Proposed Source Of Truth Changes

| File | Proposed Change | Reason | Merge Risk |
| --- | --- | --- | --- |
| `README.md` | 외부 소개, 핵심 흐름, 확인 가능한 기능, 적용 경로, 한계와 문서 탐색 구조로 개편 | 현재 제목과 짧은 링크 목록만으로는 목적과 실제 범위를 파악하기 어려움 | low: 공개 설명만 변경하며 기능 규칙은 유지 |
| `00-how-to-use-this-template.md` | 한국어 문서 색인 링크 추가 및 라이선스 안내를 MIT로 정정 | 탐색성을 높이고 현재 `LICENSE`와 불일치 제거 | low |
| `docs/README.md` | 독자별 읽기 순서, 문서 계층, 변경 출발점 표를 제공하는 한국어 색인 생성 | 상세 문서를 복제하지 않고 탐색 비용 절감 | low |
| `docs/team-usage-guide.md` | 사람과 AI의 책임, Phase 흐름, 확인 게이트, Git 경계, 요청 예시, 체크리스트를 설명하는 범용 실사용 가이드 생성 | 기존 공개 문서에 실제 팀 사용법이 부족함 | medium: 운영 규칙과의 drift 검토 필요 |
| `docs/00-layer-map.md` | 팀 사용 가이드의 계층 책임, 변경 전파, 문맥 로딩 경로를 추가 | 새 활성 문서가 문서 지도 밖에 놓이지 않도록 함 | medium: 라우팅 Source of Truth 변경 |
| `AGENTS.md` | Source of Truth 목록과 하네스 사용법 질문의 문맥 로딩 경로에 팀 사용 가이드 연결 | AI가 사용법을 즉흥적으로 설명하지 않도록 기준 경로 제공 | medium: 최상위 운영 문서의 최소 링크 변경 |
| `docs/09-collaboration-agreement.md` | 팀 사용 가이드가 상세 운영 규칙을 풀어 쓴 진입 문서이며 충돌 시 관련 Source of Truth가 우선함을 명시 | 새 가이드가 독립 정책으로 오해되지 않도록 위계 고정 | low |
| `docs/04-development-guide.md`, `docs/08-development-workflow.md`, `docs/11-git-sync-policy.md`, `docs/13-human-command-flow.md` | 브랜치 생성·전환을 Git Sync Confirm 대상에 포함하고 명시적인 브랜치·작업 공간 요청은 확인 근거로 기록하도록 통일 | `start-workflow.sh`의 실제 branch 변경 동작과 사람 승인 경계를 일치시킴 | medium: Git 운영 문구 변경, 실행 기능은 유지 |
| `.github/workflows/harness-validation.example.yml` | runner에 `rg`가 없을 때 `ripgrep`을 조건부 설치 | GitHub Actions에서 validator가 실행되기 전에 필요한 명령 의존성 보장 | low: CI 환경 설정만 변경 |

## Integration Notes

- 기존 Source of Truth의 기능 규칙과 상태값은 변경하지 않고, 새 팀 사용 가이드의 파생 책임과 링크만 추가한다.
- README의 기능 설명은 문서·스크립트·테스트로 확인되는 범위로 제한한다.
- 원본 AskLake 가이드의 자동 PR 동작은 독립 하네스의 사전 승인 규칙과 충돌하므로 가져오지 않는다.
- 브랜치 생성·전환, pull·merge·rebase·push·PR 생성·merge는 모두 사람 확인 경계에 두며, 구체적인 브랜치 생성 요청은 같은 확인을 중복해서 묻지 않고 기록할 수 있다.

## Conflicts To Resolve

- 없음. 사용자 변경이나 병렬 Source branch는 확인되지 않았다.
