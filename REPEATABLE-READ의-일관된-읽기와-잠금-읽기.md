## 들어가며
메이커 주문의 409를 주문 접수 재시도로 해결했다. 재시도는 기다리지 않고 바로 한다. 그런데 상대 트랜잭션이 아직 끝나지 않았다면, 바로 다시 시도해도 또 실패하지 않을까?
이 질문에 답하려면 InnoDB의 REPEATABLE READ에서 **일반 SELECT와 UPDATE가 서로 다른 시점의 데이터를 읽는다** 는 것을 알아야 한다.

## 두 가지 읽기

| | 일관된 읽기 (일반 SELECT) | 잠금 읽기 (`FOR UPDATE`, UPDATE, DELETE) |
|---|---|---|
| 읽는 데이터 | 트랜잭션의 스냅샷 | 지금 커밋돼 있는 최신 레코드 |
| 락 | 걸지 않음 | X 락을 걸고 커밋할 때까지 잡음 |
| 다른 트랜잭션이 커밋한 변경 | 보이지 않음 | 보임 |

### 일관된 읽기(Consistent Read)

InnoDB는 데이터를 바꿀 때 바뀌기 전 값을 언두 영역에 남긴다. 일반 SELECT는 자기가 볼 수 없는 버전이면 언두 영역을 따라가 이전 버전을 읽는다. 이것을 **MVCC(Multi-Version Concurrency Control)** 라고 한다.

- **스냅샷 시점** : `BEGIN` 이 아니라 트랜잭션의 **첫 번째 일반 SELECT** 시점이다.
- **이후의 일반 SELECT** : 모두 같은 스냅샷을 읽는다. 그래서 다른 트랜잭션이 그 사이에 커밋해도 같은 값이 보인다. 이것이 REPEATABLE READ라는 이름의 뜻이다.

### 잠금 읽기(Locking Read)

언두 영역의 예전 버전에는 락을 걸 수 없다. 그래서 `FOR UPDATE` 와 UPDATE는 스냅샷이 아니라 **최신 레코드** 를 읽고 그 행에 X 락을 건다.
공식 문서에도 스냅샷은 SELECT에 적용되고, UPDATE와 DELETE에는 반드시 적용되지 않는다고 나와 있다. 그래서 SELECT로는 보이지 않는 행을 UPDATE나 DELETE는 바꿀 수 있다.

## 실험: 같은 트랜잭션, 다른 결과

A가 일반 SELECT로 계좌를 읽은 뒤, B가 같은 계좌를 바꾸고 커밋했다.

```
A  SELECT                         version 5
B  UPDATE ... WHERE version = 5   (커밋)
A  SELECT                         version 5   스냅샷을 읽음
A  UPDATE ... WHERE version = 5   0행         최신 값(version 6)을 기준으로 검사함
```

같은 트랜잭션 안에서 SELECT는 version 5를, UPDATE는 version 6을 기준으로 동작했다. 읽은 값과 쓰는 대상의 시점이 다르다는 것이 바로 [[Lost Update와 낙관적 락]] 이 생기는 이유이기도 하다.

## PHANTOM READ와의 관계

일관된 읽기와 잠금 읽기를 섞으면 PHANTOM READ도 생긴다. 일반 SELECT로 범위를 읽은 뒤, 다른 트랜잭션이 그 범위에 행을 넣고 커밋하면, 같은 조건의 `FOR UPDATE` 에는 새 행이 보인다. 반대로 처음부터 `FOR UPDATE` 로 읽으면 넥스트 키 락이 범위를 잠가서 INSERT를 막는다.

## 더 자세히

- 언두 영역 그림, PHANTOM READ 실험, 넥스트 키 락 확인 : [Tech-Note: REPEATABLE READ](https://github.com/sangyunpark99/Tech-Note/blob/main/mysql/REPEATABLE%20READ.md)
- [MySQL 8.4: Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [MySQL 8.4: Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)
- Real MySQL 8.0 1권 5장 (176–183쪽)