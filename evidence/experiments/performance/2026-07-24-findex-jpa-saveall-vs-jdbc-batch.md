---
id: EVD-001
title: IDENTITY 기반 JPA saveAll과 JDBC Batch의 50,000건 저장 성능 비교
date: 2026-07-24
type: experiment
category: performance
status: completed
maturity: E4
project: findex
related_daily: []
related_learning: []
related_pr: []
tags: [jpa, jdbc, batch, performance, profiling]
---

# IDENTITY 기반 JPA saveAll과 JDBC Batch의 50,000건 저장 성능 비교

동일 입력 생성 50,000개 기준으로 프로젝트의 해당 구성에서 HTTP 전체 시간 중앙값은 `28.560초 → 1.503초`로 감소했고, 두 경로 모두 DB row count `50,000`을 기록했다.

## 1. 질문이 생긴 배경

Findex 프로젝트에서 외부 데이터를 동기화한 뒤 신규 데이터를 대량 저장하는 흐름이 있었다. 처음에는 Spring Data JPA의 `saveAll`을 사용하면 구현이 단순하고 도메인 모델을 유지하기 쉬울 것이라고 생각했다.

다만 신규 저장 건수가 많아질수록 `saveAll` 경로가 충분한지, 아니면 명시적인 JDBC Batch 저장 경로가 필요한지 확인할 필요가 있었다. 이 문서는 그 질문을 실제 측정값과 프로파일링 관찰로 검증한 기록이다.

## 2. 실험 질문과 초기 가설

- 실험 질문: 동일하게 생성한 50,000개 입력을 저장할 때 `IDENTITY` 기반 JPA `saveAll` 경로와 `JdbcTemplate.batchUpdate` 경로의 저장 성능 차이는 어느 정도인가?
- 초기 가설: `IDENTITY` 기반 JPA 경로는 batch 설정이 있어도 실제 insert batching이 제한될 수 있고, `JdbcTemplate.batchUpdate`는 대량 INSERT에서 더 높은 처리량을 보일 수 있다.

## 3. 비교 대상과 범위

비교 대상은 아래 두 경로로 제한했다.

- Before: `IDENTITY` 기반 JPA `saveAll` 저장 경로
- After: batch size `1,000`의 `JdbcTemplate.batchUpdate` 저장 경로

이 비교는 Findex 프로젝트의 특정 대량 신규 저장 흐름에서 측정한 결과다. JPA 자체와 JDBC 자체의 절대적인 성능 비교로 일반화하지 않는다.

## 4. 측정 환경과 불변 조건

- 실행 환경: Java 21, Spring Boot 3.3.5
- DB: PostgreSQL
- 입력 데이터: 각 경로에서 동일 조건으로 생성한 50,000개 입력
- 워밍업: 수행
- 공식 측정: 각 경로 3회 측정 후 중앙값 사용
- 시간 측정: profiler를 끈 상태의 timing run 기준
- 프로파일링: timing run과 별도로 CPU profiling, allocation profiling 수행
- 결과 검증: 저장 계층 보고 건수와 DB row count 확인

입력 생성 시간은 내부 저장 처리량 측정 구간에서 제외했다.

## 5. Before 구현과 병목 근거

JPA 경로는 입력 50,000개를 생성한 뒤 Entity로 변환하고, Spring Data JPA `saveAll`로 저장했다. 측정 범위에는 `saveAll` 호출과 transaction 완료까지의 저장 흐름이 포함됐다.

프로파일링에서는 `IDENTITY` 기반 저장 흐름에서 non-batched insert 경로가 관찰됐다. 이 문서에서는 이를 관찰 사실로만 기록하고, 원인 해석은 결과 해석 섹션에서 분리해 다룬다.

## 6. 변경 사항

JDBC Batch 경로는 동일 조건으로 생성한 입력 50,000개를 `JdbcTemplate.batchUpdate`로 저장하도록 구성했다.

- batch size: `1,000`
- 저장 방식: 직접 SQL과 컬럼 매핑 사용
- 측정 범위: batch 저장 호출과 transaction 완료까지의 저장 흐름

JPA Entity lifecycle을 거치는 대신 SQL과 컬럼 매핑을 직접 관리하는 방식으로 변경했다.

## 7. 결과 비교

| 항목 | Before: JPA `saveAll` | After: JDBC Batch | 변화 |
|---|---:|---:|---:|
| HTTP 전체 시간 중앙값 | `28.560221초` | `1.502769초` | `94.74%` 감소 |
| HTTP 전체 시간 기준 향상 배수 | 기준값 | `19.01배` | 단축 |
| 내부 저장 처리량 | `1,753 rows/s` | `33,721 rows/s` | `19.24배` 증가 |
| 프로파일링에서 관찰된 sampled allocation | `354.50 MiB` | `47.00 MiB` | `86.74%` 감소 |
| 입력 생성 건수 | `50,000개` | `50,000개` | 동일 |
| 저장 계층 보고 건수 | `50,000건` | `50,000건` | 동일 |
| DB row count | `50,000건` | `50,000건` | 동일 |

내부 저장 처리량은 HTTP 전체 시간이 아니라 입력 생성 이후 내부 저장 측정 구간 기준이다.

## 8. 수치 계산

```text
HTTP 전체 시간 감소율 = (28.560221 - 1.502769) / 28.560221 × 100 = 94.74%
HTTP 전체 시간 향상 배수 = 28.560221 / 1.502769 = 19.01배
내부 저장 처리량 비율 = 33,721 / 1,753 = 19.24배
프로파일링에서 관찰된 sampled allocation 감소율 = (354.50 - 47.00) / 354.50 × 100 = 86.74%
```

추가 계산값은 다음과 같다.

- 내부 저장 처리량 증가율:
  `(33,721 - 1,753) / 1,753 × 100 = 1,823.62%`
  - JDBC Batch 경로의 처리량은 JPA 경로의 약 `19.24배`이며,
    기존 처리량을 제외한 증가분은 `1,823.62%`이다.

- 프로파일링에서 관찰된 sampled allocation 감소량:
  `354.50 MiB - 47.00 MiB = 307.50 MiB`

- JPA 경로와 JDBC Batch 경로의 sampled allocation 비율:
  `354.50 / 47.00 = 7.54`
  - JPA 경로에서 관찰된 sampled allocation은
    JDBC Batch 경로보다 약 `7.54배` 많았다.

- JDBC Batch 경로의 sampled allocation 비율:
  `47.00 / 354.50 × 100 = 13.26%`
  - JDBC Batch 경로에서 관찰된 sampled allocation은
    JPA 경로의 약 `13.26%` 수준이었다.
  - 이는 JPA 경로 대비 `86.74% 감소`했다는 계산과 대응한다.

JDBC 처리량은 원본 표의 반올림된 정수 ms 표시값으로 다시 계산하면 소폭 차이가 날 수 있다.

## 9. 실제 Batch 동작 근거

프로파일링에서 관찰한 저장 경로는 다음과 같다.

- JPA 경로: `IDENTITY` 기반 신규 저장 흐름과 non-batched insert 경로 관찰
- JDBC Batch 경로: `JdbcTemplate.batchUpdate`, JDBC `addBatch`, `executeBatch` 경로 관찰

이 근거는 private local profiling artifacts와 private audit context에 기록된 집계 결과를 바탕으로 작성했다. 원본 profiler 파일, raw stack, 내부 package 이름, 내부 endpoint는 공개 문서에 포함하지 않았다.

## 10. 결과 정합성

- JPA 입력 생성 건수: `50,000개`
- JDBC 입력 생성 건수: `50,000개`
- JPA 저장 계층 보고 건수: `50,000건`
- JDBC 저장 계층 보고 건수: `50,000건`
- JPA DB row count: `50,000건`
- JDBC DB row count: `50,000건`

저장 계층 보고 건수와 DB row count는 두 경로 모두 일치했다. 다만 모든 컬럼 값 또는 전체 데이터 내용이 완전히 동일한지는 checksum으로 검증하지 않았다. 따라서 전체 데이터 내용 동일성은 `미검증`으로 남긴다.

## 11. 관찰된 사실

- 동일 입력 생성 50,000개 기준으로 JPA 경로의 HTTP 전체 시간 중앙값은 `28.560221초`였다.
- 동일 입력 생성 50,000개 기준으로 JDBC Batch 경로의 HTTP 전체 시간 중앙값은 `1.502769초`였다.
- 내부 저장 처리량은 `1,753 rows/s → 33,721 rows/s`로 증가했다.
- 프로파일링에서 관찰된 sampled allocation은 `354.50 MiB → 47.00 MiB`로 감소했다.
- 두 경로의 저장 계층 보고 건수와 DB row count는 모두 `50,000`으로 일치했다.
- JPA 경로에서는 non-batched insert 경로가 관찰됐다.
- JDBC Batch 경로에서는 `addBatch`, `executeBatch` 경로가 관찰됐다.

## 12. 결과 해석

JPA `saveAll`은 코드가 단순하고 도메인 모델 중심으로 저장 흐름을 유지하기 쉽다. 하지만 이 실험의 구성에서는 `IDENTITY` 전략으로 인해 insert batching의 효과가 제한된 것으로 해석했다.

또한 JPA 경로는 Entity 변환, 영속성 컨텍스트 관리, Entity lifecycle 처리 비용을 포함한다. 이 비용은 도메인 모델과 변경 감지를 활용할 때 장점이 될 수 있지만, 단순 대량 신규 INSERT에서는 부하로 나타날 수 있다.

반면 `JdbcTemplate.batchUpdate`는 직접 SQL과 batch size를 명시적으로 제어할 수 있었다. 이 실험에서는 그 제어가 대량 저장 처리량 개선으로 이어진 것으로 해석했다.

## 13. 트레이드오프

JPA 경로의 장점은 유지보수성과 도메인 모델 활용이다. Repository 추상화, Entity lifecycle, transaction 경계가 자연스럽게 이어지기 때문에 일반적인 CRUD 흐름에서는 코드 의미가 명확하다.

JDBC Batch 경로의 장점은 대량 INSERT 처리량과 저장 경로 제어다. 하지만 SQL, 컬럼 순서, 타입 매핑, 스키마 변경 대응을 직접 관리해야 한다. 도메인 규칙이 Entity lifecycle에 묶여 있다면 JDBC Batch 경로에서 별도 보완이 필요하다.

따라서 대량 신규 저장처럼 병목이 명확하고 도메인 로직 개입이 적은 구간에는 JDBC Batch를 적용할 수 있지만, 모든 저장 경로를 JDBC로 바꾸는 식의 결론은 적절하지 않다.

## 14. 실험 한계

- 공식 측정은 각 경로 3회 중앙값이므로 더 많은 반복 측정은 하지 않았다.
- JPA 경로와 JDBC 경로의 batch size 조건이 완전히 같은 비교는 아니다.
- 프로젝트의 특정 구현, transaction 범위, 입력 생성 방식에 묶인 결과이므로 순수 기술 비교가 아니다.
- profiler 버전은 공개 문서에서 확인하지 않았다.
- allocation profiling은 timing run과 별도로 수행했다.
- PostgreSQL JDBC의 `rewriteBatchedInserts` 설정 여부는 공개 문서에서 확인하지 않았다.
- 전체 데이터 내용 checksum은 실행하지 않았다.
- 원본 artifact는 private local profiling artifacts이므로 이 저장소에 복사하지 않았다.

## 15. 이해 변화

처음에는 `saveAll`이라는 이름 때문에 여러 건 저장에서 자연스럽게 batch insert가 일어날 것이라고 기대했다. 하지만 이 실험을 통해 `saveAll`이 항상 JDBC batch insert를 의미하지 않으며, ID 생성 전략과 persistence context 동작 방식에 따라 실제 저장 경로가 달라질 수 있다고 이해했다.

이번 결과는 "JPA가 느리고 JDBC가 빠르다"가 아니라, "이 프로젝트의 대량 신규 저장 구성에서는 명시적 JDBC Batch가 더 적합했다"에 가깝다.

## 16. AI 협업 범위

- AI가 도운 내용: 질문 구조화, 측정값 계산 검산, 공개 가능한 주장과 제외해야 할 주장 분리
- 사용자가 검증한 내용: private organization repository의 구현, private local profiling artifacts의 측정 결과, row count 확인
- 미검증으로 남긴 내용: 전체 데이터 내용 checksum, `rewriteBatchedInserts` 설정 여부, profiler 버전, 더 많은 반복 측정에서의 분산

AI 답변만으로 maturity를 올리지 않았고, 사용자가 제공한 감사 결과와 private audit context의 측정 근거를 바탕으로 작성했다.

## 17. 근거 자료

- source repository: private organization repository
- source revision: recorded in private audit context
- measurement artifacts: private local profiling artifacts
- 공개 저장소 기록: 이 Evidence 문서의 집계 수치와 해석

Private 저장소 URL, 조직명, 정확한 private commit SHA, 내부 package 이름, 내부 endpoint, datasource 정보, 원본 로그, 원본 profiler 파일은 공개 문서에 포함하지 않는다.

## 18. 남은 질문

- PostgreSQL JDBC `rewriteBatchedInserts` 설정에 따라 JDBC Batch 결과가 얼마나 달라지는가?
- JPA 경로에서 ID 생성 전략을 변경하면 batch insert가 실제로 적용되는가?
- batch size를 동일하게 맞추고 더 많은 반복 측정을 수행해도 같은 경향이 유지되는가?
- checksum 또는 샘플링 검증을 추가하면 데이터 내용 동일성까지 확인할 수 있는가?
