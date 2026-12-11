## 들어가며

초당 80건 부하 테스트에서 메이커 주문 46건이 `409 CONCURRENT_UPDATE` 로 거절됐다. 코드를 따라가 보니 409가 나가는 길은 하나뿐이었다. 낙관적 락 예외다.
그렇다면 낙관적 락은 무엇을 막으려고 있는 걸까? 이 글에서는 낙관적 락이 막는 문제인 **Lost Update** 를 정리해보자.

## Lost Update

나중에 저장한 쪽이, 그 사이에 다른 트랜잭션이 커밋한 변경을 모른 채 덮어써서 지워버리는 문제다. 계좌로 예를 들면 다음과 같다.

1. A가 계좌를 읽음. 잔고 100만 원, 묶인 돈 10만 원
2. 그 사이에 B가 같은 계좌를 정산함. 묶인 10만 원을 풀고 잔고에서 10만 원을 빼서 커밋
3. A는 2번을 모른 채, 1번에서 읽은 값에 5만 원을 더 묶어서 저장함
4. B가 뺀 10만 원이 되살아나고, B가 푼 10만 원은 다시 묶임

| | 잔고 | 묶인 돈 |
|---|---|---|
| B가 커밋한 정답 | 900,000 | 0 |
| A가 덮어쓴 값 | 1,000,000 | 150,000 |

B의 변경이 통째로 사라졌다. 돈이 생긴 것이다.

## 왜 덮어쓰게 되나

A가 읽은 값과 A가 쓰는 대상의 **시점이 다르기** 때문이다.

- **일반 SELECT** : 트랜잭션의 스냅샷을 읽는다. 그래서 B가 커밋한 뒤에 다시 읽어도 A에게는 예전 값이 보인다.
- **UPDATE** : 스냅샷이 아니라 지금 커밋돼 있는 최신 레코드에 적용된다.

A는 예전 값으로 계산한 결과를 최신 레코드에 덮어쓴다. 이 차이는 [[REPEATABLE READ의 일관된 읽기와 잠금 읽기]] 에 따로 정리했다.

## 낙관적 락(Optimistic Lock)이 막는 방법

엔티티에 `@Version` 을 붙이면 Hibernate는 UPDATE에 version 조건을 넣는다.

```sql
UPDATE accounts
SET balance = ?, reserved = ?, version = 6
WHERE id = ? AND version = 5;
```

- `SET version = 6` : 메모리에서 읽은 version에 1을 더한 값이다. `version = version + 1` 이 아니다.
- `WHERE version = 5` : 처음 읽었을 때의 version이다.

B가 먼저 커밋해서 version이 6이 됐다면 `WHERE version = 5` 에 맞는 행이 없다. 그래서 0행이 바뀌고, Hibernate는 이것을 충돌로 보고 예외를 던진다.

MySQL에서 직접 재현해보면 이렇다. A가 일반 SELECT로 읽고, B가 같은 행을 바꿔 커밋한 뒤, A가 version 조건으로 UPDATE를 보낸다.

```
A  SELECT   version 5
B  UPDATE ... WHERE version = 5   Rows matched: 1  Changed: 1   (커밋)
A  SELECT   version 5             (스냅샷이라 여전히 5로 보임)
A  UPDATE ... WHERE version = 5   Rows matched: 0  Changed: 0
```

A의 눈에는 끝까지 version 5가 보였지만, UPDATE는 최신 값(version 6)을 기준으로 조건을 검사해서 0행이 됐다. 덮어쓰기가 막힌 것이다.

## 우리 프로젝트에서는

증권 서버에서 0행은 다음 순서로 409가 된다.

1. Hibernate가 0행을 보고 `StaleObjectStateException` 을 던짐
2. Spring이 `ObjectOptimisticLockingFailureException` 으로 바꿈
3. `GlobalExceptionHandler` 가 `409 CONCURRENT_UPDATE` 로 응답함

즉, 부하 테스트의 409는 버그가 아니라 **Lost Update를 막은 결과** 였다. 막지 않았다면 409 대신 돈이 틀어졌을 것이다.

## 막는 방법과 대가

| 방법 | 막는 방식 | 대가 |
|---|---|---|
| 낙관적 락 (version 조건) | 저장할 때 누가 바꿨으면 실패시킴 | 실패를 다시 시도하거나 사용자에게 알려야 함 |
| 비관적 락 (`FOR UPDATE`) | 읽을 때부터 잠가서 다른 쪽을 기다리게 함 | 읽는 순간부터 커밋까지 락을 잡음 |
| 조건부 UPDATE | 결과값 대신 변화량(`reserved = reserved + ?`)을 보내 DB가 최신 값으로 계산하게 함 | 규칙이 SQL로 들어가고, 이미 읽어둔 엔티티와 값이 어긋날 수 있음 |

우리는 낙관적 락을 그대로 두고, 실패하면 주문 접수를 다시 시도하는 쪽을 골랐다.

- **접수는 다시 해도 안전함** : 거래소에 보내기 전 단계라, 다시 해도 바깥에 남는 흔적이 없다.
- **다른 방법으로 얻는 게 적음** : 접수는 계좌를 읽고 바로 UPDATE를 보낸다. 읽기와 쓰기 사이가 짧아서, 비관적 락이나 조건부 UPDATE로 바꿔도 충돌 구간이 크게 줄지 않는다.

자세한 판단 과정은 [[부하테스트-문제해결-01-체결되는-순간-메이커의-다음-주문이-409로-거절됨]] 에 있다.

## 더 자세히

- 실험 SQL 전체와 조건부 UPDATE 실험 : [Tech-Note: Lost Update](https://github.com/sangyunpark99/Tech-Note/blob/main/mysql/Lost%20Update.md)
- [Hibernate: Optimistic concurrency control](https://docs.hibernate.org/stable/core.old/reference/en/html/transactions-optimistic.html)
- [MySQL 8.4: Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)
