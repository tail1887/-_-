# README and Korean documentation navigation overhaul Human Confirmation Gates

Use this file to record when AI should stop and ask for human confirmation.

## Scope Confirm

- Status: accepted
- Ask human to confirm:
  - branch/workspace
  - included scope
  - excluded scope
  - impacted Source of Truth docs
- Human response: 2026-08-01 목표 지시에서 브랜치, 포함·제외 범위, 수정 가능 문서, 승인 지점을 명시했다.

## Contract Confirm

- Status: accepted
- Ask human to confirm:
  - data model changes
  - interface/API/CLI/UI contract changes
  - external dependencies
  - shared Source of Truth changes
- Human response: 2026-08-01 사용자가 기존 팀 사용 가이드를 제공하고 범용 하네스용 보완을 승인했다. 기능·데이터·API·CLI·UI·외부 의존성은 변경하지 않으며, 공유 문서에는 새 가이드의 책임과 링크만 추가한다.

## Scope Change Confirm

- Status: accepted
- Ask human when:
  - work expands beyond `plan.md`
  - a feature should move to another branch
  - implementation reveals a new product decision
- Human response: 2026-08-01 사용자가 `collaboration-harness-team-usage-guide.md`를 제공한 뒤 “좋아 그러면 보완해줘”라고 승인했다. 새 범용 팀 사용 가이드 작성과 README·문서 지도 연결을 현재 브랜치 범위에 포함한다. PR CI가 runner의 `rg` 누락으로 실패한 뒤 사용자가 “그러면 진행해”라고 답해 workflow의 조건부 `ripgrep` 설치 수정을 추가 승인했다.

## Verification Confirm

- Status: accepted
- Ask human to confirm:
  - test/build/smoke commands
  - TDD evidence or skip reason
  - CI/check commands
  - manual verification path
  - completion criteria
- Human response: 2026-08-01 목표 지시에서 상대 링크, 명령어, 기능 근거, 용어, 검증 스크립트·테스트, diff와 status 확인을 요구했다.

## Quality Gate Confirm

- Status: accepted
- Ask human to confirm:
  - TDD applies or is intentionally skipped
  - required branch checks and CI gates
  - skipped checks and reasons
  - deploy/publish gate if relevant
- Human response: 문서 전용 변경이므로 TDD는 적용하지 않고 저장소의 검증 스크립트와 테스트 및 수동 문서 검토를 수행한다.

## Git Sync Confirm

- Status: accepted
- Ask human to confirm:
  - start sync command/result before implementation
  - mid-phase upstream change action
  - pre-merge sync command/result before completion
- Human response: 지정 원격을 새 경로에 클론하고 지정 브랜치를 생성하도록 승인했다. 2026-08-01 사용자가 최종 변경 보고 뒤 “진행해”라고 답해 현재 `codex/readme-overhaul`의 커밋·push·PR 생성을 승인했다. 이후 CI 통과와 PR 상태를 보고하고 “Draft를 해제하고 PR을 병합할까요?”라고 확인한 뒤 사용자가 다시 “진행해”라고 답해 승인 기록 커밋·push, Draft 해제와 squash merge를 승인했다. 원격 브랜치 삭제와 로컬 클론 정리는 승인 범위에 포함되지 않는다.

## Sync Conflict Confirm

- Status: not needed
- Ask human when:
  - main changed during the Phase
  - shared Source of Truth docs conflict with this branch
  - merge/rebase/pull/push/PR action is needed
- Human response:

## Completion Confirm

- Status: accepted
- Ask human to confirm:
  - changed summary
  - verification result
  - remaining risk
  - next task context
- Human response: 2026-08-01 수정 파일, 검증 결과, 남은 위험과 GitHub 메타데이터 제안을 보고받은 뒤 사용자가 “진행해”라고 승인했다.

## Integration Conflict Confirm

- Status: not needed
- Ask human when:
  - this branch integrates multiple source branches
  - shared data model or interface conflicts exist
  - acceptance/regression/manual verification paths conflict
- Human response:
