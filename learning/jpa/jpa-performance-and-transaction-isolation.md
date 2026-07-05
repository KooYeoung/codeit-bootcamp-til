# JPA에서 발생하는 N+1 문제의 발생 원인과 해결 방안

## N+1 문제란?

JPA의 N+1 문제는 **처음 엔티티 목록을 조회하는 1번의 쿼리 이후, 조회된 엔티티들의 연관관계에 접근할 때 N번의 추가 쿼리가 발생하는 문제**입니다.

예를 들어 게시글 목록을 조회한 뒤, 각 게시글의 작성자 정보를 DTO로 변환하는 과정에서 `post.getUser().getName()`처럼 연관 객체에 접근하면 게시글 개수만큼 추가 SQL이 실행될 수 있습니다.

즉, 게시글 목록을 조회하는 쿼리 1번과 각 게시글의 작성자를 조회하는 쿼리 N번이 추가로 발생하기 때문에 이를 N+1 문제라고 합니다.

```java
List<Post> posts = postRepository.findAll();

for (Post post : posts) {
        post.getUser().getName();
}
```

위 코드에서 게시글이 10개라면 다음과 같은 쿼리가 발생할 수 있습니다.

```sql
select *
from post;

select *
from users
where id = ?;

select *
from users
where id = ?;

select *
from users
where id = ?;
```

결과적으로 게시글 조회 쿼리 1번과 작성자 조회 쿼리 N번이 발생하게 됩니다.

---

## 발생 원인

N+1 문제는 주로 연관관계가 `FetchType.LAZY`로 설정되어 있을 때 발생합니다.

`LAZY`는 연관 객체를 처음부터 바로 조회하지 않고, 실제로 해당 객체에 접근하는 시점에 SQL을 실행하는 방식입니다.

```java
@ManyToOne(fetch = FetchType.LAZY)
private User user;
```

이 상태에서 게시글 목록을 조회하면 게시글 데이터만 먼저 조회됩니다.

```java
List<Post> posts = postRepository.findAll();
```

이후 반복문이나 DTO 변환 과정에서 작성자 정보에 접근하면 그 시점에 작성자를 조회하는 SQL이 추가로 실행됩니다.

```java
for (Post post : posts) {
    post.getUser().getName();
}
```

이 경우 게시글이 10개라면 게시글 목록 조회 쿼리 1번과 작성자 조회 쿼리 10번이 발생할 수 있습니다.

따라서 총 11번의 쿼리가 실행되며, 이것이 N+1 문제입니다.

다만 `FetchType.LAZY` 자체가 나쁜 것은 아닙니다. 실무에서는 불필요한 연관 데이터를 항상 조회하지 않기 위해 기본적으로 LAZY 전략을 사용하는 것이 일반적입니다. 문제는 목록 조회 이후 반복적으로 연관 객체에 접근할 때 발생합니다.

또한 LAZY 연관 객체는 영속성 컨텍스트가 살아 있는 동안 초기화할 수 있습니다. 만약 영속성 컨텍스트가 종료된 이후 초기화되지 않은 LAZY 연관 객체에 접근하면 `NullPointerException`이 아니라 보통 `LazyInitializationException`이 발생할 수 있습니다.

추가로 N+1 문제는 `LAZY`에서만 발생하는 것은 아닙니다. `EAGER`로 설정되어 있더라도 조회 방식에 따라 연관 엔티티를 각각 추가 조회하면서 N+1 문제가 발생할 수 있습니다. 따라서 연관관계는 기본적으로 LAZY로 두고, 필요한 조회에서만 fetch join, EntityGraph, DTO Projection 등을 사용해 명시적으로 최적화하는 것이 좋습니다.

---

## 해결 방안

N+1 문제를 해결하는 방법으로는 `fetch join`, `@EntityGraph`, `@BatchSize`, `hibernate.default_batch_fetch_size`, `DTO Projection` 등이 있습니다.

---

## 1. Fetch Join 사용

가장 대표적인 해결 방법은 `fetch join`을 사용하는 것입니다.

```java
@Query("select p from Post p join fetch p.user")
List<Post> findAllWithUser();
```

`fetch join`을 사용하면 게시글을 조회할 때 연관된 작성자도 함께 조회합니다.

따라서 이후 `post.getUser()`에 접근하더라도 이미 작성자 데이터가 조회되어 있기 때문에 추가 SQL이 발생하지 않습니다.

즉, 기존에는 게시글 조회 1번과 작성자 조회 N번이 발생했다면, fetch join을 사용하면 조인 쿼리 1번으로 필요한 데이터를 함께 가져올 수 있습니다.

```sql
select p.*, u.*
from post p
join users u on p.user_id = u.id;
```

다만 fetch join은 엔티티 자체를 조회하는 방식이므로, 조회된 엔티티는 영속성 컨텍스트에서 관리됩니다. 따라서 수정이 필요한 조회나 연관 엔티티를 함께 가져와야 하는 경우에 적합합니다.

---

## 2. EntityGraph 사용

`@EntityGraph`를 사용하면 JPQL을 직접 작성하지 않고도 특정 연관관계를 함께 조회할 수 있습니다.

```java
@EntityGraph(attributePaths = {"user"})
List<Post> findAll();
```

또는 특정 조회 메서드에 적용할 수도 있습니다.

```java
@EntityGraph(attributePaths = {"user"})
List<Post> findByTitleContaining(String title);
```

`@EntityGraph`는 특정 조회 메서드에서 함께 가져올 연관관계를 선언적으로 지정할 수 있다는 장점이 있습니다.

예를 들어 게시글 목록을 조회할 때 작성자 정보가 항상 필요하다면 `@EntityGraph`를 사용하여 게시글과 작성자를 함께 조회할 수 있습니다.

이렇게 하면 DTO 변환 과정에서 `post.getUser().getName()`에 접근해도 추가 쿼리가 발생하지 않습니다.

---

## 3. BatchSize 사용

`@BatchSize` 또는 `hibernate.default_batch_fetch_size`는 연관 객체를 하나씩 조회하지 않고 여러 개를 묶어서 조회하도록 도와주는 방법입니다.

전역 설정으로는 다음과 같이 적용할 수 있습니다.

```yml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

또는 특정 연관관계나 엔티티에 `@BatchSize`를 적용할 수도 있습니다.

```java
@BatchSize(size = 100)
@ManyToOne(fetch = FetchType.LAZY)
private User user;
```

이 설정을 사용하면 연관 객체를 조회할 때 다음과 같이 `IN` 쿼리로 여러 건을 한 번에 가져옵니다.

```sql
select *
from users
where id in (?, ?, ?, ...);
```

즉, N번의 추가 쿼리를 완전히 없애는 방식은 아니지만, 여러 조회를 묶어서 실행하기 때문에 쿼리 수를 줄이고 성능을 개선할 수 있습니다.

특히 컬렉션 연관관계나 페이징이 필요한 조회에서는 fetch join보다 batch size 방식이 더 적절할 수 있습니다.

---

## 4. DTO Projection 사용

DTO Projection은 엔티티 전체를 조회한 뒤 DTO로 변환하는 방식이 아니라, 처음부터 화면이나 API 응답에 필요한 데이터만 DTO로 직접 조회하는 방식입니다.

예를 들어 게시글 목록 화면에서 게시글 제목, 작성자 이름, 댓글 수 정도만 필요하다면 엔티티 전체를 조회할 필요가 없습니다.

이때 DTO Projection을 사용하면 필요한 컬럼만 선택해서 바로 DTO로 받을 수 있습니다.

```java
@Query("""
    select new com.example.post.dto.PostListResponse(
        p.id,
        p.title,
        u.name
    )
    from Post p
    join p.user u
""")
List<PostListResponse> findPostList();
```

DTO는 다음과 같이 만들 수 있습니다.

```java
public record PostListResponse(
    Long postId,
    String title,
    String username
) {
}
```

이 방식은 `post.getUser().getName()`처럼 엔티티의 LAZY 연관 객체에 접근하는 구조가 아니기 때문에 N+1 문제가 발생하지 않습니다.

즉, 연관 객체를 나중에 접근해서 추가 조회하는 것이 아니라, 처음 SQL 실행 시점에 필요한 값을 조인해서 바로 DTO로 가져오는 방식입니다.

---

## DTO Projection의 장점

DTO Projection의 장점은 다음과 같습니다.

* 필요한 컬럼만 조회할 수 있어 조회 성능을 개선할 수 있습니다.
* 엔티티 전체를 조회하지 않아 메모리 사용량을 줄일 수 있습니다.
* LAZY 연관 객체에 접근하지 않기 때문에 N+1 문제를 예방할 수 있습니다.
* API 응답 형태에 맞는 데이터를 바로 조회할 수 있습니다.
* 목록 조회, 검색 조회, 통계 조회처럼 읽기 전용 화면에 적합합니다.

예를 들어 단순 목록 API에서는 엔티티를 모두 조회한 뒤 DTO로 변환하는 것보다, DTO Projection으로 필요한 데이터만 가져오는 것이 더 효율적일 수 있습니다.

---

## DTO Projection의 주의점

DTO Projection은 조회 전용으로 사용하는 것이 좋습니다.

DTO Projection으로 조회한 결과는 엔티티가 아니기 때문에 영속성 컨텍스트에서 관리되지 않습니다. 따라서 변경 감지, 즉 Dirty Checking이 동작하지 않습니다.

또한 JPQL의 `new` 문법을 사용할 경우 DTO의 패키지 경로와 생성자를 정확히 맞춰야 합니다. DTO의 위치나 생성자가 변경되면 JPQL도 함께 수정해야 하는 불편함이 있을 수 있습니다.

따라서 단순 조회 API나 목록 화면에서는 DTO Projection을 사용하고, 엔티티 수정이 필요한 경우에는 엔티티를 조회하는 방식을 사용하는 것이 좋습니다.

---

## Fetch Join 사용 시 주의할 점

`fetch join`은 N+1 문제를 해결하는 강력한 방법이지만, 컬렉션 연관관계에서 사용할 때는 주의해야 합니다.

예를 들어 게시글과 댓글이 `OneToMany` 관계일 때 컬렉션 fetch join을 사용하면 SQL 결과 row 수가 게시글과 댓글의 조합만큼 증가할 수 있습니다.

```java
@Query("select p from Post p join fetch p.comments")
List<Post> findAllWithComments();
```

게시글 1개에 댓글이 10개 있다면 SQL 결과에서는 게시글 정보가 댓글 수만큼 반복되어 나타납니다.

Hibernate가 최종 엔티티 결과에서 중복을 제거해주더라도, DB에서 가져오는 SQL 결과 자체는 커질 수 있습니다. 따라서 데이터 양이 많을수록 성능과 메모리 사용량에 주의해야 합니다.

이처럼 컬렉션 fetch join을 사용하면 다음과 같은 문제가 발생할 수 있습니다.

* SQL 결과 row 수가 부모와 자식의 조합만큼 증가할 수 있습니다.
* 조인 결과 데이터 수가 크게 증가할 수 있습니다.
* 데이터 양이 많으면 메모리 사용량이 증가할 수 있습니다.
* 컬렉션 fetch join과 페이징을 함께 사용할 경우 의도한 대로 동작하지 않을 수 있습니다.
* 여러 bag 컬렉션을 동시에 fetch join 하면 Hibernate에서 `MultipleBagFetchException`이 발생할 수 있습니다.

따라서 `ManyToOne`, `OneToOne` 같은 단일 연관관계는 fetch join을 적극적으로 사용할 수 있지만, `OneToMany` 같은 컬렉션 연관관계는 데이터 양과 페이징 여부를 고려해야 합니다.

컬렉션 연관관계에서는 상황에 따라 `@BatchSize`, `hibernate.default_batch_fetch_size`, DTO Projection, 쿼리 분리 등의 방법을 고려하는 것이 좋습니다.

---

## 최종 정리

JPA의 N+1 문제는 최초 엔티티 목록을 조회하는 1번의 쿼리 이후, 각 엔티티의 연관관계에 접근할 때 N번의 추가 쿼리가 발생하는 문제입니다.

주로 `FetchType.LAZY`로 설정된 연관 객체를 반복문이나 DTO 변환 과정에서 접근할 때 발생합니다.

해결 방법으로는 `fetch join`을 사용하여 필요한 연관 엔티티를 한 번에 조회하거나, `@EntityGraph`로 조회 시점에 함께 가져올 연관관계를 지정할 수 있습니다. 또한 `@BatchSize`나 `hibernate.default_batch_fetch_size`를 사용하면 추가 조회를 `IN` 쿼리로 묶어 쿼리 수를 줄일 수 있습니다.

그리고 읽기 전용 목록 조회나 검색 API에서는 DTO Projection을 사용하여 필요한 데이터만 직접 조회하는 방법도 효과적입니다. DTO Projection은 엔티티의 LAZY 연관 객체에 접근하지 않고 처음부터 필요한 값을 조인해서 DTO로 가져오기 때문에 N+1 문제를 예방할 수 있습니다.

다만 컬렉션 fetch join은 SQL 결과가 부모 엔티티와 자식 엔티티의 조합만큼 증가할 수 있고, 페이징과 함께 사용할 때 문제가 생길 수 있으므로 주의해야 합니다.

실무에서는 모든 연관관계를 무조건 즉시 로딩으로 바꾸기보다, 기본적으로 LAZY를 유지하고 조회 목적에 따라 최적화 방법을 선택하는 것이 좋습니다. 단일 연관관계가 필요한 엔티티 조회에는 fetch join이나 EntityGraph를 사용할 수 있고, 페이징이 필요한 목록 조회나 컬렉션 연관관계 조회에서는 BatchSize, DTO Projection, 쿼리 분리 등을 고려하는 것이 안전합니다.

---

# 트랜잭션의 ACID 속성 중 격리성(Isolation)이 보장되지 않을 때 발생할 수 있는 문제점과 트랜잭션 격리 수준

## 격리성(Isolation)이란?

트랜잭션의 ACID 속성 중 격리성(Isolation)은 **여러 트랜잭션이 동시에 실행되더라도 서로에게 부정확한 영향을 주지 않도록 보장하는 성질**입니다.

즉, 하나의 트랜잭션이 데이터를 수정하는 중이라면, 다른 트랜잭션이 그 중간 상태의 데이터를 읽거나 잘못된 결과를 기준으로 작업하지 않도록 제어해야 합니다.

격리성이 제대로 보장되지 않으면 동시에 실행되는 트랜잭션 사이에서 데이터 정합성 문제가 발생할 수 있습니다.

---

## 트랜잭션은 어떻게 이전 데이터를 읽을 수 있을까?

트랜잭션 격리 수준을 이해하려면 DB가 동시에 여러 트랜잭션을 처리할 때 데이터를 어떻게 읽는지도 함께 이해하면 좋습니다.

데이터베이스는 보통 동시성 제어를 위해 `MVCC(Multi-Version Concurrency Control)`라는 방식을 사용합니다.

MVCC는 하나의 데이터에 대해 현재 값만 관리하는 것이 아니라, 트랜잭션 상황에 따라 여러 버전의 데이터를 관리하여 각 트랜잭션이 자신에게 맞는 시점의 데이터를 읽을 수 있도록 하는 방식입니다.

예를 들어 A 트랜잭션이 회원 포인트를 10,000에서 5,000으로 수정하고 아직 커밋하지 않았다고 가정합니다.

이때 B 트랜잭션이 같은 회원의 포인트를 조회하면, B 트랜잭션은 A 트랜잭션이 아직 커밋하지 않은 5,000을 읽으면 안 됩니다. READ COMMITTED 이상의 격리 수준에서는 커밋된 데이터만 읽어야 하기 때문입니다.

이때 데이터베이스는 변경 전 값인 10,000을 조회할 수 있어야 합니다. 이를 가능하게 하는 대표적인 구조가 `undo log`입니다.

`undo log`는 데이터를 변경하기 전의 값을 저장해두는 로그입니다. 트랜잭션이 데이터를 수정하면 DB는 변경 전 데이터를 undo log에 남겨둡니다. 이후 해당 트랜잭션이 롤백되면 undo log를 이용해 데이터를 이전 상태로 되돌릴 수 있습니다.

또한 undo log는 롤백뿐만 아니라 일관된 읽기에도 사용됩니다. 어떤 트랜잭션이 아직 커밋되지 않은 데이터를 수정했거나, 현재 트랜잭션의 읽기 시점 이후에 데이터가 변경되었다면 DB는 undo log를 따라가며 해당 트랜잭션이 볼 수 있는 과거 버전의 데이터를 찾아 읽을 수 있습니다.

즉, MVCC 환경에서는 조회 트랜잭션이 항상 현재 테이블에 저장된 최신 값만 읽는 것이 아니라, 자신의 격리 수준과 읽기 시점에 맞는 데이터 버전을 읽게 됩니다.

반면 `redo log`는 성격이 다릅니다. redo log는 변경된 데이터를 디스크에 완전히 반영하기 전에 장애가 발생했을 때, 커밋된 변경 내용을 다시 적용하여 복구하기 위한 로그입니다.

즉, redo log는 장애 복구와 영속성에 더 가깝고, undo log는 롤백과 일관된 읽기에 더 가깝습니다.

정리하면 다음과 같습니다.

| 구분       | 역할                                    |
| -------- | ------------------------------------- |
| undo log | 변경 전 데이터를 저장하여 롤백과 MVCC 기반 일관된 읽기에 사용 |
| redo log | 커밋된 변경 내용을 장애 발생 후 복구하기 위해 사용         |

따라서 트랜잭션 격리 수준에서 Dirty Read, Non-Repeatable Read, Phantom Read 같은 현상이 달라지는 이유는 단순히 “락을 걸기 때문”만은 아닙니다.

DBMS는 MVCC, undo log, lock 등을 조합하여 각 격리 수준에 맞는 읽기 일관성을 제공합니다.

다만 MVCC와 undo log의 구현 방식은 DBMS마다 다를 수 있습니다. 예를 들어 MySQL InnoDB는 undo log를 이용해 이전 버전을 추적하고, PostgreSQL은 테이블 내부의 여러 row version을 이용해 MVCC를 구현합니다. 따라서 개념은 비슷하지만 내부 구현은 사용하는 데이터베이스에 따라 차이가 있습니다.

---

## 격리성이 보장되지 않을 때 발생할 수 있는 문제점

## 1. Dirty Read

Dirty Read는 **아직 커밋되지 않은 데이터를 다른 트랜잭션이 읽는 문제**입니다.

예를 들어 A 트랜잭션이 상품 가격을 10,000원에서 8,000원으로 수정했지만 아직 커밋하지 않았다고 가정합니다.

이때 B 트랜잭션이 해당 상품 가격을 조회해서 8,000원으로 읽었습니다.

그런데 이후 A 트랜잭션에서 오류가 발생해 롤백되면 실제 상품 가격은 다시 10,000원이 됩니다.

하지만 B 트랜잭션은 이미 롤백될 데이터를 읽었기 때문에 잘못된 데이터를 기준으로 로직을 처리할 수 있습니다.

이처럼 커밋되지 않은 변경 내용을 읽어서 발생하는 문제를 Dirty Read라고 합니다.

---

## 2. Non-Repeatable Read

Non-Repeatable Read는 **하나의 트랜잭션 안에서 같은 데이터를 두 번 조회했는데, 중간에 다른 트랜잭션이 데이터를 수정하고 커밋해서 조회 결과가 달라지는 문제**입니다.

예를 들어 A 트랜잭션이 회원의 포인트를 조회했을 때 10,000포인트였습니다.

그런데 A 트랜잭션이 끝나기 전에 B 트랜잭션이 같은 회원의 포인트를 5,000포인트로 수정하고 커밋했습니다.

이후 A 트랜잭션이 다시 같은 회원의 포인트를 조회하면 5,000포인트가 조회될 수 있습니다.

즉, 같은 트랜잭션 안에서 같은 데이터를 조회했는데 결과가 달라지는 문제가 발생합니다.

---

## 3. Phantom Read

Phantom Read는 **하나의 트랜잭션 안에서 같은 조건으로 여러 번 조회했는데, 중간에 다른 트랜잭션이 데이터를 추가하거나 삭제해서 조회되는 행의 개수가 달라지는 문제**입니다.

예를 들어 A 트랜잭션이 `status = 'ACTIVE'`인 회원 목록을 조회했을 때 10명이 조회되었습니다.

그런데 B 트랜잭션이 새로운 ACTIVE 회원을 추가하고 커밋했습니다.

이후 A 트랜잭션이 다시 같은 조건으로 조회하면 11명이 조회될 수 있습니다.

이처럼 같은 조건으로 조회했는데 이전에는 없던 행이 새로 나타나거나 기존 행이 사라지는 문제를 Phantom Read라고 합니다.

---

## 4. Lost Update

Lost Update는 **두 트랜잭션이 같은 데이터를 동시에 수정하면서 한쪽의 수정 결과가 덮어써지는 문제**입니다.

예를 들어 A 트랜잭션과 B 트랜잭션이 동시에 상품 재고를 10개로 조회했다고 가정합니다.

A 트랜잭션은 재고를 1개 차감해서 9개로 저장하고, B 트랜잭션도 자신이 처음 읽은 10개를 기준으로 1개 차감해서 9개로 저장합니다.

실제로는 총 2개가 차감되어 8개가 되어야 하지만, 최종 결과는 9개가 될 수 있습니다.

이처럼 동시에 수정한 결과 중 하나가 사라지는 문제를 Lost Update라고 합니다.

Lost Update는 격리 수준만으로 해결하기보다, JPA에서는 `@Version`을 이용한 낙관적 락이나 `SELECT FOR UPDATE` 기반의 비관적 락을 함께 고려하는 것이 일반적입니다.

특히 재고 차감, 포인트 사용, 잔액 변경처럼 동시에 같은 데이터를 수정할 가능성이 높은 기능에서는 락 전략을 함께 검토해야 합니다.

---

## 트랜잭션 격리 수준

트랜잭션 격리 수준은 동시에 실행되는 트랜잭션 사이에서 어느 정도까지 격리를 보장할지 정하는 수준입니다.

격리 수준이 높을수록 데이터 정합성은 강해지지만, 동시에 처리할 수 있는 성능은 낮아질 수 있습니다.

대표적인 트랜잭션 격리 수준은 다음과 같습니다.

---

## 1. READ UNCOMMITTED

READ UNCOMMITTED는 **다른 트랜잭션이 아직 커밋하지 않은 데이터도 읽을 수 있는 가장 낮은 격리 수준**입니다.

이 수준에서는 Dirty Read가 발생할 수 있습니다.

즉, 다른 트랜잭션이 수정했지만 아직 커밋하지 않은 데이터를 읽을 수 있고, 이후 해당 트랜잭션이 롤백되면 잘못된 데이터를 읽은 문제가 생길 수 있습니다.

성능은 가장 높을 수 있지만 데이터 정합성이 떨어지기 때문에 실무에서는 거의 사용하지 않습니다.

발생 가능한 문제는 다음과 같습니다.

* Dirty Read
* Non-Repeatable Read
* Phantom Read

---

## 2. READ COMMITTED

READ COMMITTED는 **다른 트랜잭션이 커밋한 데이터만 읽을 수 있는 격리 수준**입니다.

즉, 커밋되지 않은 데이터는 읽지 않기 때문에 Dirty Read를 방지할 수 있습니다.

하지만 하나의 트랜잭션 안에서 같은 데이터를 두 번 조회하는 사이에 다른 트랜잭션이 데이터를 수정하고 커밋하면, 두 번째 조회 결과가 달라질 수 있습니다.

따라서 Non-Repeatable Read와 Phantom Read는 발생할 수 있습니다.

PostgreSQL, Oracle, SQL Server 등 많은 데이터베이스에서 기본 격리 수준으로 사용됩니다. 다만 MySQL InnoDB는 기본 격리 수준으로 REPEATABLE READ를 사용합니다. 따라서 격리 수준의 실제 동작은 사용하는 DBMS에 따라 차이가 있을 수 있습니다.

발생 가능한 문제는 다음과 같습니다.

* Non-Repeatable Read
* Phantom Read

방지 가능한 문제는 다음과 같습니다.

* Dirty Read

---

## 3. REPEATABLE READ

REPEATABLE READ는 **하나의 트랜잭션 안에서 같은 데이터를 반복해서 조회해도 같은 결과를 보장하는 격리 수준**입니다.

즉, 트랜잭션이 시작된 후 처음 읽은 데이터는 트랜잭션이 끝날 때까지 동일하게 조회됩니다.

따라서 Dirty Read와 Non-Repeatable Read를 방지할 수 있습니다.

하지만 표준적인 개념에서는 같은 조건으로 범위 조회를 했을 때, 다른 트랜잭션이 새로운 데이터를 추가하는 Phantom Read는 발생할 수 있습니다.

다만 MySQL InnoDB 같은 일부 데이터베이스에서는 MVCC와 Next-Key Lock 등을 통해 REPEATABLE READ에서도 Phantom Read를 어느 정도 방지합니다.

발생 가능한 문제는 다음과 같습니다.

* Phantom Read

방지 가능한 문제는 다음과 같습니다.

* Dirty Read
* Non-Repeatable Read

---

## 4. SERIALIZABLE

SERIALIZABLE은 **가장 높은 격리 수준으로, 여러 트랜잭션이 동시에 실행되더라도 마치 순서대로 하나씩 실행된 것처럼 보장하는 수준**입니다.

이 수준에서는 Dirty Read, Non-Repeatable Read, Phantom Read를 모두 방지할 수 있습니다.

데이터 정합성은 가장 강하게 보장되지만, 그만큼 락이 많이 걸리거나 동시 처리 성능이 낮아질 수 있습니다.

따라서 정합성이 매우 중요한 경우에 사용하지만, 일반적인 서비스에서는 성능 문제 때문에 신중하게 사용해야 합니다.

방지 가능한 문제는 다음과 같습니다.

* Dirty Read
* Non-Repeatable Read
* Phantom Read

---

## 격리 수준별 정리

| 격리 수준            | Dirty Read | Non-Repeatable Read | Phantom Read |
| ---------------- | ---------- | ------------------- | ------------ |
| READ UNCOMMITTED | 발생 가능      | 발생 가능               | 발생 가능        |
| READ COMMITTED   | 방지         | 발생 가능               | 발생 가능        |
| REPEATABLE READ  | 방지         | 방지                  | 발생 가능        |
| SERIALIZABLE     | 방지         | 방지                  | 방지           |

---

## 최종 정리

트랜잭션의 격리성은 여러 트랜잭션이 동시에 실행될 때 서로의 작업에 잘못된 영향을 주지 않도록 보장하는 성질입니다.

격리성이 제대로 보장되지 않으면 커밋되지 않은 데이터를 읽는 Dirty Read, 같은 데이터를 반복 조회했을 때 결과가 달라지는 Non-Repeatable Read, 같은 조건으로 조회했을 때 행의 개수가 달라지는 Phantom Read, 동시에 수정한 결과가 덮어써지는 Lost Update 같은 문제가 발생할 수 있습니다.

이러한 현상이 발생하거나 방지되는 방식은 단순히 락만으로 설명되지는 않습니다. DBMS는 MVCC, undo log, lock 등을 조합하여 트랜잭션마다 볼 수 있는 데이터의 시점을 제어합니다.

특히 undo log는 변경 전 데이터를 저장해 롤백과 일관된 읽기에 사용되며, redo log는 커밋된 변경 내용을 장애 발생 후 복구하기 위해 사용됩니다. 따라서 격리성과 읽기 일관성을 이해할 때는 undo log와 MVCC를 함께 이해하면 좋습니다.

이를 해결하기 위해 데이터베이스는 트랜잭션 격리 수준을 제공합니다.

READ UNCOMMITTED는 커밋되지 않은 데이터도 읽을 수 있어 정합성이 가장 낮고, READ COMMITTED는 커밋된 데이터만 읽어 Dirty Read를 방지합니다.

REPEATABLE READ는 같은 트랜잭션 안에서 반복 조회 시 같은 결과를 보장하여 Non-Repeatable Read를 방지합니다.

SERIALIZABLE은 가장 높은 격리 수준으로 트랜잭션이 순차적으로 실행되는 것처럼 보장하여 Dirty Read, Non-Repeatable Read, Phantom Read를 모두 방지합니다.

격리 수준은 높일수록 데이터 정합성은 강해지지만 동시 처리 성능은 낮아질 수 있습니다. 따라서 일반적인 조회나 수정에서는 DB의 기본 격리 수준을 사용하되, 재고 차감이나 포인트 사용처럼 동시에 같은 데이터를 수정할 가능성이 높은 기능에서는 낙관적 락이나 비관적 락을 함께 고려하는 것이 좋습니다.

서비스의 데이터 정합성 요구사항과 성능을 함께 고려하여 적절한 격리 수준과 락 전략을 선택하는 것이 중요합니다.
