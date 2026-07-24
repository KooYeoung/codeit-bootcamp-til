# Evidence

Evidence는 AI의 설명을 길게 정리한 문서가 아닙니다.

Evidence는 기술적 질문을 탐구하고, 공식 문서·코드·테스트·실험·프로젝트 적용으로 확인한 내용을 남기는 검증 기록입니다.

```text
질문 → 초기 이해 → 가설 → 근거 조사 → 재현 또는 실험 → 관찰 결과 → 해석 → 한계 → 프로젝트 적용
```

## Evidence가 아닌 것

- AI 답변만 정리한 문서
- 강의 내용을 그대로 옮긴 문서
- 실행하지 않은 테스트 결과
- 근거 없는 성능 수치
- 프로젝트에 존재하지 않는 구현 결과
- 출처 없이 단정한 프레임워크 동작
- Before와 After 조건이 다른 성능 비교

## AI와 검증의 구분

Evidence를 작성할 때는 다음 세 가지를 구분합니다.

- AI가 제안한 내용
- 외부 자료나 공식 문서에서 확인한 내용
- 사용자가 직접 코드, 테스트, 로그, 측정으로 확인한 내용

AI가 제안한 설명은 질문을 정리하거나 확인할 방향을 잡는 데 사용할 수 있습니다. 다만 AI 답변만으로 사실을 확정하거나 Evidence 성숙도를 E1 이상으로 올리지 않습니다.

## Evidence 유형과 경로

기술 원리와 판단을 검증하는 Deep Dive는 다음 경로를 사용합니다.

```text
evidence/deep-dives/<category>/YYYY-MM-DD-<topic>.md
```

성능, 동시성, 쿼리 등의 실험은 다음 경로를 사용합니다.

```text
evidence/experiments/<category>/YYYY-MM-DD-<topic>.md
```

실제 프로젝트 적용 사례는 다음 경로를 사용합니다.

```text
evidence/case-studies/<project>/YYYY-MM-DD-<topic>.md
```

## Evidence 성숙도

### E0 - note

- 질문과 초기 가설만 존재합니다.
- 반드시 `status: draft`를 사용합니다.
- 대표 Evidence 목록에는 포함하지 않습니다.

### E1 - sourced

- 공식 문서, 사양 또는 프레임워크 소스로 확인했습니다.
- 출처와 확인한 내용을 함께 기록합니다.

### E2 - reproduced

- 최소 코드, 테스트 또는 쿼리로 직접 재현했습니다.
- 재현 환경과 실행 방법을 기록합니다.

### E3 - applied

- 실제 프로젝트에 적용했습니다.
- 관련 코드, commit 또는 PR을 연결합니다.

### E4 - measured

- 동일 조건의 Before/After를 정량적으로 측정했습니다.
- 결과 정합성을 확인했습니다.

E4는 수치가 있다는 이유만으로 사용할 수 없습니다. 측정 조건과 재현 근거가 있어야 합니다.

## Front Matter

Evidence 문서는 다음 front matter를 사용합니다.

필수 필드:

- `id`
- `title`
- `date`
- `type`
- `category`
- `status`
- `maturity`
- `tags`

선택 필드:

- `project`
- `related_daily`
- `related_learning`
- `related_pr`

허용 값:

- `type`: `deep-dive`, `experiment`, `case-study`
- `status`: `draft`, `completed`, `archived`
- `maturity`: `E0`, `E1`, `E2`, `E3`, `E4`

예시:

```yaml
---
id: EVD-001
title: JPA saveAll과 JDBC Batch의 대량 저장 성능 비교
date: 2026-07-24
type: experiment
category: performance
status: completed
maturity: E4
project: findex
related_daily: []
related_learning: []
related_pr: []
tags:
  - jpa
  - jdbc
  - batch
  - profiling
---
```

## 작성 기준

- 관찰된 사실과 해석을 분리합니다.
- 공식 문서나 프로젝트 코드로 확인하지 않은 내용은 단정하지 않습니다.
- 실행하지 않은 테스트나 명령을 실행한 것처럼 기록하지 않습니다.
- 성능 수치는 원본 로그, 결과 파일, 측정 조건 없이 작성하지 않습니다.
- 프로젝트 적용을 기록할 때는 실제 파일, commit 또는 PR을 연결합니다.
- 확인하지 못한 내용은 `미검증` 또는 `사용자 제공 결과`로 명시합니다.
