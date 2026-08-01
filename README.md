# Document-Driven AI Collaboration Harness

문서 계층과 변경 전파 규칙을 기반으로 사람과 AI의 개발 문맥·작업·검증을 관리하는 재사용 가능한 협업 하네스입니다.

이 저장소는 실행 가능한 애플리케이션이 아니라 새 프로젝트나 기존 코드베이스에 적용하는 문서 중심 운영 템플릿입니다. AI가 만든 결과를 사람이 이해하고 검증하며, 다음 작업자가 같은 판단 근거에서 이어갈 수 있는 구조를 만드는 데 초점을 둡니다.

[`팀 사용 가이드`](docs/team-usage-guide.md) · [`적용 방법`](00-how-to-use-this-template.md) · [`한국어 문서 지도`](docs/README.md)

## 프로젝트를 만든 이유

AI와 여러 대화창을 오가며 개발하면 다음 문제가 반복될 수 있습니다.

- 대화창이 바뀔 때 요구사항, 결정 이유와 현재 작업 상태가 유실됩니다.
- 요구사항·설계·구현·검증 문서가 서로 다른 시점의 내용을 가리킵니다.
- 빠른 생성과 수정에 집중하면서 사람이 설명하고 검증해야 할 책임이 흐려집니다.

이 하네스는 모든 내용을 하나의 프롬프트에 넣지 않습니다. 문서를 책임과 추상화 수준에 따라 나누고, 현재 변경에 필요한 문맥만 읽으며, 계획·결정·검증·결과를 브랜치 작업 공간에 남깁니다.

## 핵심 해결 방식

| 구성 | 역할 |
| --- | --- |
| 문서 계층 | 요구사항부터 검증·작업 기록까지 문서의 책임과 우선순위를 구분합니다. |
| 변경 전파 | 변경 종류에 따라 먼저 확인할 문서와 함께 검토할 downstream 문서를 찾습니다. |
| Context Budget | 최소 문맥으로 시작하고 계약·데이터·Git·품질 위험에 따라 읽기 범위를 넓힙니다. |
| Phase 작업 공간 | 브랜치마다 범위, 메모, 결정, 검증, 동기화와 인수인계를 분리합니다. |
| 확인 게이트 | 범위, 계약, 검증, 완료와 Git 원격 작업처럼 영향이 큰 결정을 사람이 확인합니다. |
| 결과 기록 | 변경 이유, 검증 결과, 생략한 검사, 남은 위험과 다음 행동을 남깁니다. |

문서 계층, 변경 전파와 Context Budget은 사람이 따라야 하는 운영 모델입니다. 파일 내용을 자동으로 갱신하거나 의미적 정확성을 대신 판단하는 엔진은 아닙니다.

## 전체 동작 흐름

```mermaid
flowchart LR
    A["작업 요청"] --> B["변경 출발점 확인"]
    B --> C["필요한 문맥 로드"]
    C --> D["Phase 계획"]
    D --> E["구현"]
    E --> F["검증"]
    F --> G["결과 기록"]
    G --> H["관련 문서 변경 전파"]
```

실제 팀 사용 흐름과 사람·AI의 책임은 [`docs/team-usage-guide.md`](docs/team-usage-guide.md)에서 확인할 수 있습니다.

## 구현으로 확인되는 지원 도구

- `scripts/start-workflow.sh`: 허용된 유형의 브랜치와 10개 작업 공간 파일 생성
- `scripts/status-workflow.sh`: 작업 공간, 확인 게이트, 품질, Git 동기화와 PR 준비도 요약
- `scripts/validate-harness.sh`: default, `--strict`, `--integration` 구조 검증
- `tests/workflow-edge-cases.sh`: 작업 공간 생성과 검증 스크립트의 정상·실패 경로 회귀 검사
- `.github/pull_request_template.md`: 작업 공간과 검증 증거를 연결하는 PR 체크리스트
- `.github/workflows/harness-validation.example.yml`: 대상 프로젝트에 맞게 조정할 수 있는 CI 예시. 현재 위치에서는 GitHub 워크플로로 인식됩니다.

자동화는 작업 공간 생성, 상태 요약, 구조 검증과 회귀 테스트를 보조합니다. 요구사항의 타당성, 결정의 품질과 실제 구현의 의미적 정확성은 사람과 AI가 함께 확인해야 합니다.

## 빠른 시작

```bash
git clone https://github.com/tail1887/-_-.git ai-collaboration-harness
cd ai-collaboration-harness

scripts/validate-harness.sh
scripts/validate-harness.sh --strict
tests/workflow-edge-cases.sh
```

새 작업은 실제 파일이나 브랜치를 만들기 전에 미리 확인할 수 있습니다.

```bash
scripts/start-workflow.sh --dry-run feature task-board "Task board MVP"
scripts/start-workflow.sh feature task-board "Task board MVP"
scripts/status-workflow.sh docs/workflows/feature/task-board
```

`start-workflow.sh`는 브랜치를 생성·전환할 수 있으므로 사람의 명시적인 요청 또는 Git Sync Confirm 뒤에 실행합니다. pull, merge, rebase, push 또는 PR은 자동 실행하지 않습니다. 자세한 경계는 [`Git Sync Policy`](docs/11-git-sync-policy.md)를 따릅니다.

## 프로젝트에 적용하기

### 새 프로젝트

1. [`적용 방법`](00-how-to-use-this-template.md)에서 필요한 구성과 자리표시자를 확인합니다.
2. [`문서 계층 지도`](docs/00-layer-map.md)가 실제 프로젝트 파일을 가리키도록 수정합니다.
3. 팀원이 [`팀 사용 가이드`](docs/team-usage-guide.md)를 공유하고 첫 실제 변경부터 작업 공간과 검증 기록을 사용합니다.

### 기존 코드베이스

1. [`기존 코드베이스 적용 가이드`](docs/16-existing-codebase-adoption.md)의 baseline + next-change 방식을 사용합니다.
2. 현재 실행·테스트·CI·Git 정책과 알려진 위험을 baseline 보고서에 기록합니다.
3. 과거 기능을 소급 문서화하지 않고 다음 실제 변경부터 일반 작업 공간을 사용합니다.

## 목적별 문서 경로

| 목적 | 시작 문서 |
| --- | --- |
| 팀원이 실제로 사용 | [`docs/team-usage-guide.md`](docs/team-usage-guide.md) |
| 다른 프로젝트에 설치·적용 | [`00-how-to-use-this-template.md`](00-how-to-use-this-template.md) |
| 문서 전체를 탐색 | [`docs/README.md`](docs/README.md) |
| 변경 출발점과 전파 경로 확인 | [`docs/00-layer-map.md`](docs/00-layer-map.md) |
| 브랜치·Phase 운영 | [`docs/08-development-workflow.md`](docs/08-development-workflow.md) |
| Git 안전 경계 | [`docs/11-git-sync-policy.md`](docs/11-git-sync-policy.md) |
| AI 에이전트 작업 | [`AGENTS.md`](AGENTS.md) → Layer Map → 현재 workspace → 관련 Source of Truth |

## 저장소 구조

| 경로 | 역할 |
| --- | --- |
| `AGENTS.md` | AI 에이전트와 사람이 따르는 최상위 운영 규칙 |
| `docs/00-*.md`~`docs/16-*.md` | 기획, 구조, 계약, 검증과 협업 Source of Truth |
| `docs/team-usage-guide.md` | 팀원을 위한 범용 실사용 설명서 |
| `docs/workflows/` | 브랜치별 실행 상태와 인수인계 기록 |
| `docs/reports/` | 완료된 Phase의 근거와 다음 문맥 |
| `scripts/`, `tests/` | 작업 공간 자동화와 하네스 회귀 검증 |

## 확인 가능한 적용·검증 흔적

이 저장소는 자체 워크플로 개선 과정을 `docs/workflows/`와 `docs/reports/`에 기록했습니다. [`협업 흐름 dry run`](docs/reports/phase-1-collaboration-flow-dry-run.md)과 [`사용성·통합 검증`](docs/reports/phase-10-usability-integration-hardening.md)은 하네스 자체의 운영·검증 근거이며 애플리케이션 성과를 의미하지 않습니다.

공개 저장소 [`JUNGLE-TEAM1/NMM_team1`](https://github.com/JUNGLE-TEAM1/NMM_team1)에서도 문서 계층, 작업 공간과 관련 스크립트가 함께 사용된 구조를 확인할 수 있습니다. 개발 속도, 품질 향상 또는 팀 반응은 확인 가능한 근거가 없어 주장하지 않습니다.

## 현재 한계

- 변경 전파와 문맥 라우팅은 문서화된 규칙이며 자동 문서 갱신 기능이 아닙니다.
- strict 검증은 구조와 상태를 확인하지만 문서와 결정의 의미적 품질을 증명하지 않습니다.
- 일부 상세 문서는 대상 프로젝트에서 채우는 범용 템플릿입니다.
- CI 예시는 대상 환경에 맞춘 조정이 필요합니다.
- Notion/GitHub Issue 동기화는 프로젝트별 선택 연동입니다. 현재 값과 secret을 바꾸거나 워크플로를 비활성화하지 않으면 트리거 후 실패할 수 있습니다.
- 실제 원격 충돌 해결, 배포와 외부 서비스 결과는 로컬 회귀 테스트만으로 보장하지 않습니다.

## 라이선스

이 프로젝트는 [MIT License](LICENSE)로 배포됩니다.
