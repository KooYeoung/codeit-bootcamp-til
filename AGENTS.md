# AGENTS.md

이 저장소는 코드잇 부트캠프 기간 동안의 학습 기록을 정리하는 저장소입니다. 앞으로 이 저장소에서 TIL, WIL, learning 문서를 작성하거나 수정할 때는 아래 규칙을 따릅니다.

## 저장소 목적

- 코드잇 부트캠프 기간 동안의 학습 기록을 정리합니다.
- TIL, WIL, 예습/복습, 과제, 알고리즘, 프로젝트 회고를 기록합니다.
- 강의 내용을 그대로 복사하지 않고, 내가 이해한 내용과 어려웠던 점, 해결 방법을 중심으로 작성합니다.
- 취업 준비용 포트폴리오로도 활용할 수 있지만, 우선 목적은 나의 성장 과정을 기록하는 것입니다.

## 폴더 구조

- `daily/`: 매일 작성하는 TIL
- `weekly/`: 매주 작성하는 WIL
- `learning/`: 주제별 상세 학습 정리
- `evidence/`: 질문, 근거, 재현, 결과, 한계 기록
- `templates/`: Evidence 문서 작성 템플릿

향후 별도 결정이 필요한 영역은 `assignments/`, 루트 `algorithm/`, `projects/`입니다.
기존 알고리즘 학습 문서는 이동하지 않고 현재 위치인 `learning/algorithm/`을 유지합니다.

## TIL 작성 규칙

TIL 파일 위치는 다음 형식을 사용합니다.

```text
daily/YYYY-MM/YYYY-MM-DD.md
```

예시:

```text
daily/2026-05/2026-05-05.md
```

TIL은 아래 구조로 작성합니다.

```markdown
# [TIL] YYYY-MM-DD

## 오늘 한 일

- 

## 오늘 배운 것

### 주제명

- 

## 어려웠던 점

- 

## 해결 방법

- 

## 내일 할 일

- 
```

TIL은 하루 전체 학습 내용을 요약하는 문서입니다. 너무 길게 작성하지 않고 핵심만 정리합니다.

## learning 작성 규칙

learning 파일 위치는 다음 형식을 사용합니다.

```text
learning/카테고리/YYYY-MM-DD-주제명.md
```

예시:

```text
learning/java/2026-05-05-java-thread-and-collection.md
learning/git/2026-05-01-git-github-and-commit-management.md
```

learning은 TIL보다 자세하게 작성합니다. 다만 강의 내용을 그대로 옮기지 않고 아래 기준으로 정리합니다.

- 핵심 개념
- 내가 이해한 내용
- 헷갈린 부분
- 예제 코드 흐름
- 주의할 점
- 다음에 다시 볼 내용

## WIL 작성 규칙

WIL 파일 위치는 다음 형식을 사용합니다.

```text
weekly/YYYY-MM/weekNN.md
```

예시:

```text
weekly/2026-05/week01.md
```

WIL은 아래 구조로 작성합니다.

```markdown
# [WIL] N주차

## 기간

- YYYY-MM-DD ~ YYYY-MM-DD

## 이번 주에 한 일

- 

## What I Learned

- 

## START

- 

## STOP

- 

## CONTINUE

- 

## 다음 주 계획

- 
```

## 문체 규칙

- 한국어로 작성합니다.
- 너무 딱딱하지 않게 작성하되, 기록용 문서처럼 정리합니다.
- 문장은 "~했다", "~라고 이해했다", "~가 필요하다고 느꼈다" 형태를 사용합니다.
- 강의 내용을 그대로 복사하지 않습니다.
- 이해한 내용을 내 말로 다시 정리합니다.
- 너무 긴 코드블록은 피합니다.
- 마크다운 코드블록이 깨지지 않도록 주의합니다.
- 코드블록 안에 다시 코드블록을 중첩하지 않습니다.
- 기존 파일을 수정할 때는 마크다운 구조가 깨지지 않도록 확인합니다.

## TIL과 learning 분리 기준

- TIL: 오늘 학습한 전체 흐름 요약
- learning: 특정 주제에 대한 상세 정리

예시:

- TIL: Java Part 3 - 상을 학습했다.
- learning: 스레드, 동기화, 제네릭, 컬렉션을 상세 정리한다.

## 작업 방식

- 사용자가 학습 메모를 주면 먼저 TIL을 작성합니다.
- 사용자가 learning도 요청하면 별도 learning 파일을 작성합니다.
- 기존 파일이 있으면 덮어쓰기 전에 어떤 파일을 수정할지 먼저 알려줍니다.
- 마크다운 문법 오류가 있으면 수정합니다.
- 커밋 메시지는 `docs:` prefix를 사용합니다.
- 수정 후에는 어떤 파일을 생성하거나 변경했는지 요약합니다.

## Git 작성 언어 규칙

- 브랜치 이름은 영문 kebab-case로 작성합니다.
- 커밋 메시지는 Conventional Commits 형식을 따릅니다.
- 커밋 메시지의 `type`과 선택적인 `scope`는 영문 소문자로 작성합니다.
- 커밋 제목의 설명과 커밋 본문은 한국어로 작성합니다.
- PR 제목은 `<type>[(scope)]: <한국어 요약>` 형식으로 작성합니다.
- PR 본문과 리뷰 답변은 한국어로 작성합니다.
- 클래스명, 메서드명, 파일명, 명령어, 라이브러리명, 프레임워크명과 같은 기술 식별자는 원문을 유지합니다.
- 이미 원격 저장소에 push된 커밋은 단순 번역을 목적으로 amend하거나 force push하지 않습니다.
- 외부 오픈소스 저장소에 기여하는 경우에는 해당 저장소의 언어 및 기여 규칙을 우선합니다.

예시:

- 브랜치:
  - `docs/add-jdbc-batch-evidence`
- 커밋:
  - `docs(evidence): JPA와 JDBC Batch 성능 비교 Evidence 추가`
- PR:
  - `docs: Evidence 중심 학습 워크플로우 도입`

## 커밋 메시지 예시

- `docs: 5월 5일 TIL 및 Java 스레드/컬렉션 학습 정리 추가`
- `docs: 5월 6일 TIL 및 Java 파일 I/O/소켓 학습 정리 추가`
- `docs: README 부트캠프 과정명 수정`
- `docs: Git 학습 정리 코드블록 오류 수정`

## Evidence 작성 규칙

Evidence는 AI의 설명을 길게 정리한 문서가 아니라, 기술적 질문을 근거와 재현으로 검증한 기록입니다.

Evidence를 작성하기 전에 관련 `daily/`와 `learning/` 문서를 먼저 조사합니다. 이미 정리된 개념 설명은 중복해서 길게 쓰지 않고, Evidence에는 질문과 결론 사이의 근거, 재현, 결과, 한계를 중심으로 작성합니다.

### Evidence 경로 규칙

기술 원리와 판단을 검증하는 Deep Dive는 다음 위치에 작성합니다.

```text
evidence/deep-dives/<category>/YYYY-MM-DD-<topic>.md
```

예시:

```text
evidence/deep-dives/spring/2026-07-25-transaction-self-invocation.md
```

성능, 동시성, 쿼리 등의 실험은 다음 위치에 작성합니다.

```text
evidence/experiments/<category>/YYYY-MM-DD-<topic>.md
```

예시:

```text
evidence/experiments/performance/2026-07-24-findex-jpa-saveall-vs-jdbc-batch.md
```

실제 프로젝트 적용 사례는 다음 위치에 작성합니다.

```text
evidence/case-studies/<project>/YYYY-MM-DD-<topic>.md
```

예시:

```text
evidence/case-studies/findex/2026-07-25-sync-job-transaction-boundary.md
```

### Evidence front matter

Evidence 문서는 아래 필드를 사용합니다.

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

### Evidence 성숙도 기준

- `E0`: 질문과 초기 가설만 존재하는 note입니다. 반드시 `status: draft`로 두고 대표 Evidence 목록에는 포함하지 않습니다.
- `E1`: 공식 문서, 사양 또는 프레임워크 소스로 확인한 기록입니다.
- `E2`: 최소 코드, 테스트 또는 쿼리로 직접 재현한 기록입니다.
- `E3`: 실제 프로젝트에 적용하고 관련 코드, commit 또는 PR로 연결한 기록입니다.
- `E4`: 동일 조건의 Before/After를 정량적으로 측정하고 결과 정합성을 확인한 기록입니다.

E4는 수치가 있다는 이유만으로 사용할 수 없습니다. 측정 조건과 재현 근거가 함께 있어야 합니다.

### Evidence 작성 시 주의할 점

- 공식 문서나 프로젝트 코드를 확인하지 않은 내용을 사실로 단정하지 않습니다.
- AI 답변만으로 maturity를 E1 이상으로 올리지 않습니다.
- 실행하지 않은 명령을 실행했다고 기록하지 않습니다.
- 성능 수치는 원본 로그나 결과 파일 없이 생성하지 않습니다.
- 프로젝트 적용을 기록할 때 실제 파일, commit 또는 PR을 연결합니다.
- 확인하지 못한 내용은 `미검증` 또는 `사용자 제공 결과`로 명시합니다.
- 기존 문서를 대량으로 이동하거나 일괄 포맷하지 않습니다.
- 관련성이 명확한 문서에만 상대 링크를 추가합니다.
- 같은 설명을 `daily`, `learning`, `evidence`에 중복해서 길게 작성하지 않습니다.
