# README and Korean documentation navigation overhaul Next Action Menu

Use this file to guide the human through the next collaboration choice.

## Current State

- State: CI dependency fix verified locally; push pending
- Summary: draft PR #1의 실패 원인인 runner의 `rg` 누락을 조건부 `ripgrep` 설치로 수정했고 workflow YAML 및 전체 로컬 검증이 통과했다. PR merge는 승인되지 않았다.

## Recommended Next Action

- workflow 수정과 로컬 검증을 완료한 뒤 같은 브랜치에 push하고 CI를 다시 확인한다.
- Reason: 실패 원인이 명확한 환경 의존성 하나로 좁혀졌고 사용자가 수정 진행을 승인했다.

## Options

1. workflow와 작업 기록을 검증하고 커밋한다.
2. 같은 PR 브랜치에 push해 CI를 재실행한다.
3. CI 통과 후 사용자 승인까지 PR merge를 보류한다.

## Waiting On Human

- 현재 없음. 수정 push와 CI 재확인 뒤 PR merge 승인 여부를 요청한다.

## Last User Choice

- 기존 팀 사용 가이드를 참고해 범용 하네스 설명을 보완

## Next AI Action

- CI 결과와 PR 상태를 확인한다.
- 결과를 작업 기록과 사용자 보고에 반영하고 merge 승인 여부를 기다린다.
