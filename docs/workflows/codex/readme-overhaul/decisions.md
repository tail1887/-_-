# README and Korean documentation navigation overhaul Decisions

Use this file to record high-impact choices and their outcomes.
Use `docs/14-decision-option-brief.md` when a choice needs structured candidate comparison.

- Decision status: accepted

## Decision Option Briefs

- 별도 Decision Option Brief 불필요: 사용자가 제목, 명칭 후보, README 구조, 한글화 범위를 명시적으로 결정했다.

## Accepted Decisions

| Decision | Selected Option | Reason | Confirmed By / At |
| --- | --- | --- | --- |
| 외부 표시 이름 | `Document-Driven AI Collaboration Harness` | 저장소의 문서 중심 협업 모델을 저장소명보다 명확히 설명 | 사용자 목표 / 2026-08-01 |
| README 정보 깊이 | 2~3분 요약과 상세 문서 링크 | 외부 방문자의 이해와 내부 규칙의 단일 원천을 함께 유지 | 사용자 목표 / 2026-08-01 |
| 한국어 탐색 구조 | `docs/README.md`에 독자별 읽기 순서와 문서 지도 제공 | 상세 문서를 일괄 번역하지 않고 탐색 비용을 낮춤 | 사용자 목표 / 2026-08-01 |
| 팀 실사용 안내 | `docs/team-usage-guide.md`를 별도 범용 가이드로 재작성 | README·설치 가이드·문서 색인의 책임을 유지하면서 실제 사용법을 제공 | 사용자 승인 / 2026-08-01 |
| 원본 활용 방식 | 개념과 구조만 참고하고 현재 독립 하네스 규칙으로 다시 작성 | AskLake 전용 표현, 상이한 Git 권한, 미포함 기능, 불명확한 라이선스의 직접 복사를 방지 | 사용자 승인 / 2026-08-01 |
| 최상위 프로젝트 정체성 | 하네스 자체를 현재 프로젝트로 정의하고 `JUNGLE-TEAM1/NMM_team1`은 공개 적용 사례로 분리 | 외부 README와 `AGENTS.md`의 전제를 일치시키고 다른 프로젝트에 복사할 때 NMM 전용 문맥이 유입되는 것을 방지 | 범용 하네스 개편 목표 / 2026-08-01 |

## Deferred Decisions

| Decision | Deferred Reason | Revisit Trigger | Target Branch / Phase |
| --- | --- | --- | --- |
| 원격 저장소명 변경 | 이번 PR 병합 후 사용자가 GitHub 설정에서 판단 | 이번 작업은 원격 저장소명을 직접 변경하지 않음 | PR 병합 후 |

## Revisit / Rollback Conditions

| Decision | Condition | Action |
| --- | --- | --- |
| README 정보 깊이 | 상세 규칙이 README와 불일치하기 시작함 | 중복 내용을 줄이고 해당 Source of Truth 문서 링크로 대체 |
| 팀 사용 가이드 | 독립 하네스 규칙과 내용이 충돌함 | `AGENTS.md`와 관련 Source of Truth를 우선하고 가이드를 함께 갱신 |
