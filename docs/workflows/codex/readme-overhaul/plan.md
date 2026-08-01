# README and Korean documentation navigation overhaul Plan

## Branch

- Branch: `codex/readme-overhaul`
- Workspace: `docs/workflows/codex/readme-overhaul`
- Created: 2026-08-01

## Goal

- 외부 방문자가 2~3분 안에 협업 하네스의 목적, 확인 가능한 기능, 적용 경로를 이해할 수 있도록 README와 한국어 문서 탐색 구조를 개선한다.
- 기존 문서 계층, 변경 전파, 작업 공간, 검증 및 사람 승인 규칙은 변경하지 않는다.

## Scope

- `README.md`를 외부 소개와 상세 문서 탐색의 진입점으로 개편하고 2~3분 안에 핵심을 파악할 수 있도록 중복 설명을 줄인다.
- `docs/README.md`를 생성해 방문자, 적용자, AI 에이전트별 읽기 순서와 문서 지도를 한국어로 제공한다.
- 기존 AskLake 팀 사용 가이드의 핵심 개념을 현재 독립 하네스 규칙에 맞춰 재작성한 `docs/team-usage-guide.md`를 추가한다.
- `00-how-to-use-this-template.md`의 진입 링크와 라이선스 설명을 현재 저장소 상태에 맞게 보완한다.
- `AGENTS.md`와 `docs/00-layer-map.md`에서 팀 사용 가이드의 책임과 문맥 로딩 위치를 연결한다.
- Git 관련 Source of Truth에서 브랜치 생성·전환과 원격 작업의 사람 승인 경계를 일관되게 맞춘다.
- PR CI에서 확인된 runner의 `ripgrep` 누락을 `.github/workflows/harness-validation.example.yml`의 조건부 설치 단계로 보완한다.
- 문서에 적는 기능, 명령어, 링크를 실제 문서, 스크립트, 테스트와 대조한다.
- 문서 전용 변경의 근거와 검증 결과를 이 작업 공간에 기록한다.

## Out Of Scope

- `AGENTS.md` 및 상세 문서 전체 번역
- AskLake 전용 용어, 사례, 자동 PR 규칙, 독립 저장소에 없는 후대 기능의 복사
- 하네스 기능, 스크립트, 테스트, 상태값 및 파일명 변경
- 원격 저장소명 변경
- 확인되지 않은 성과나 적용 결과 추가
- 사용자 승인 전 커밋, 푸시, PR 생성 또는 병합
- 현재 이력서 프로젝트의 파일 또는 자소서 링크 변경

## Source Of Truth Context

- `AGENTS.md`
- `docs/00-layer-map.md`
- `00-how-to-use-this-template.md`
- `docs/04-development-guide.md`
- `docs/05-acceptance-scenarios-and-checklist.md`
- `docs/06-regression-and-failure-scenarios.md`
- `docs/07-manual-verification-playbook.md`
- `docs/08-development-workflow.md`
- `docs/09-collaboration-agreement.md`
- `docs/11-git-sync-policy.md`
- `docs/12-quality-gates.md`
- `docs/13-human-command-flow.md`
- `docs/14-decision-option-brief.md`
- `docs/15-context-budget-rule.md`
- `docs/16-existing-codebase-adoption.md`
- `/Users/tail1/Documents/나만무 프로젝트/docs/reports/collaboration-harness-team-usage-guide.md` (개념 참고 원본)
- `docs/workflows/README.md`
- `docs/reports/README.md`

## Implementation Prompt

```text
@AGENTS.md @docs/00-layer-map.md @docs/08-development-workflow.md @docs/12-quality-gates.md @docs/14-decision-option-brief.md @docs/15-context-budget-rule.md

Implement only the work described in this branch workspace.
Start with Lite Read and escalate only when risk signals require more context.
Use TDD when the branch changes core logic, regression risk, integration contracts, or bug fixes.
Use Decision Option Briefs for high-impact choices before implementation.
Do not expand scope without updating this plan.
```

## Verification Prompt

```text
@AGENTS.md @docs/05-acceptance-scenarios-and-checklist.md @docs/06-regression-and-failure-scenarios.md @docs/07-manual-verification-playbook.md @docs/12-quality-gates.md

Verify the branch work and record evidence in `quality.md` and this workspace report.
```

## Completion Criteria

- [x] Scope completed
- [x] TDD status recorded
- [x] Acceptance checked
- [x] Regression/failure scenario checked
- [x] Manual verification recorded
- [x] CI/check commands recorded
- [x] Report updated
