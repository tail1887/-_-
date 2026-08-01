# README and Korean documentation navigation overhaul Next Action Menu

Use this file to guide the human through the next collaboration choice.

## Current State

- State: draft removal and squash merge approved; execution pending
- Summary: 조건부 `ripgrep` 설치 수정 후 draft PR #1의 `Harness Validation Example / harness`가 통과했다. PR은 CLEAN·MERGEABLE 상태이며, 사용자가 Draft 해제와 squash merge를 승인했다.

## Recommended Next Action

- 승인 사실을 작업 공간에 기록해 push하고 최종 CI를 확인한 뒤 Draft를 해제해 squash merge한다.
- Reason: PR 생성과 분리된 merge 승인 관문을 통과했으며, 병합 직전 기록과 검증 상태를 원격에 남겨야 한다.

## Options

1. 승인 기록 커밋을 push하고 최종 CI가 통과하는지 확인한다.
2. Draft를 해제하고 PR을 squash merge한다.
3. 병합 상태를 확인한 뒤 저장소 메타데이터와 링크 갱신 필요 여부를 보고한다.
4. 로컬 클론 정리는 merge 후 별도 승인을 받는다.

## Waiting On Human

- 없음. 원격 브랜치 삭제와 로컬 클론 정리는 병합 후 별도 승인 관문이다.

## Last User Choice

- 최종 CI 통과 보고 후 Draft 해제와 squash merge 진행

## Next AI Action

- 승인 기록을 검증·push한 뒤 최종 CI와 PR 상태를 확인한다.
- CI가 통과하고 PR이 CLEAN·MERGEABLE이면 Draft를 해제하고 squash merge한다.
- 원격 브랜치 삭제와 로컬 클론 정리는 실행하지 않는다.
