# README and Korean documentation navigation overhaul Next Action Menu

Use this file to guide the human through the next collaboration choice.

## Current State

- State: draft PR CI passed; merge approval pending
- Summary: 조건부 `ripgrep` 설치 수정 후 draft PR #1의 `Harness Validation Example / harness`가 통과했다. PR은 CLEAN·MERGEABLE 상태이며 merge는 승인되지 않았다.

## Recommended Next Action

- CI 결과와 최종 PR 상태를 사용자에게 보고하고 draft 해제·merge 승인을 기다린다.
- Reason: 로컬·원격 검증이 모두 통과했으며 merge는 PR 생성과 분리된 승인 관문이다.

## Options

1. 사용자 승인 후 draft를 해제하고 PR을 merge한다.
2. 추가 검토가 필요하면 draft 상태로 유지한다.
3. 저장소명 변경과 로컬 정리는 merge 후 별도 처리한다.

## Waiting On Human

- draft 해제와 PR merge 승인 여부

## Last User Choice

- 기존 팀 사용 가이드를 참고해 범용 하네스 설명을 보완

## Next AI Action

- 최종 CI와 PR 상태를 보고한다.
- 사용자 승인 전에는 draft 해제나 merge를 실행하지 않는다.
