## 들어가며

커밋이 성공했다면, 그 직후 서버 전원이 꺼져도 변경은 남아 있어야 한다. 이것을 **지속성(Durability)** 이라고 한다. 그런데 InnoDB는 데이터를 바꿀 때 디스크가 아니라 메모리를 바꾼다. 그렇다면 InnoDB는 어떻게 커밋을 지킬까?

이 글에서는 그 답인 **리두 로그(Redo Log)** 와, 커밋 비용을 줄이는 **그룹 커밋(Group Commit)** 을 정리해보자.

## InnoDB는 메모리를 먼저 바꾼다

<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/dc62e42c-b471-4e01-be18-2e8de066a3b6" />


- InnoDB는 데이터를 **16KB 단위의 페이지** 로 관리한다.
- UPDATE는 디스크가 아니라 메모리(버퍼 풀)에 올라와 있는 페이지를 바꾼다.
- 디스크의 데이터 파일은 아직 예전 값 그대로다.

이 상태에서 전원이 꺼지면 메모리의 변경은 사라진다. 그래서 커밋할 때는 무언가를 디스크에 써야 한다.

## 페이지 대신 기록을 쓴다

커밋할 때 디스크에 쓸 수 있는 후보는 두 가지다.

| | 바뀐 데이터 페이지 | 무엇을 바꿨는지 적은 기록 |
|---|---|---|
| 크기 | 페이지마다 16KB | 수십 바이트 |
| 쓰는 위치 | 페이지마다 파일의 원래 자리 (여기저기) | 파일 끝에 이어서 |
| 쓰기 방식 | 랜덤 쓰기 | 순차 쓰기 |

트랜잭션 하나가 여러 테이블을 바꿨다면, 페이지 방식은 파일의 여러 곳을 오가며 써야 한다. 기록 방식은 작은 기록을 한곳에 이어 붙이기만 하면 된다. 훨씬 빠르다.

이 기록이 **리두 로그** 다. InnoDB는 커밋할 때 리두 로그만 디스크에 쓰고, 바뀐 데이터 페이지는 나중에 조금씩 데이터 파일에 쓴다. 로그를 먼저 쓰고 데이터는 나중에 쓰는 이 방식을 **WAL(Write-Ahead Logging)** 이라고 한다.

## 죽으면 리두 로그로 다시 적용한다

커밋 직후 서버가 죽으면 데이터 파일에는 예전 값이 남아 있다. 하지만 리두 로그에는 커밋한 변경이 적혀 있다.

1. MySQL이 재시작하면서 리두 로그를 읽음
2. 기록된 변경을 해당 페이지에 다시 적용함
3. 커밋된 상태로 돌아옴

이것을 **크래시 복구** 라고 한다. 리두 로그를 처음부터 전부 다시 적용하지는 않는다. 데이터 파일에 이미 반영된 지점은 **체크포인트** 로 표시해두고, 그 뒤부터만 적용한다.

## 디스크에 썼다는 것은 언제인가

프로그램이 파일에 쓰는 방법은 두 가지다.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/b359f97b-b377-403f-9585-5dc1cb808722" />


- **write()** : OS의 메모리(페이지 캐시)에 넣고 바로 끝난다. 디스크에는 OS가 나중에 쓴다.
- **fsync()** : OS 메모리에 있는 내용을 지금 디스크까지 쓰고, 다 써야 끝난다.

리두 로그를 `write()` 만 하고 커밋을 끝냈다면 결과는 무엇이 죽었는지에 따라 다르다.

| 상황 | 커밋 | 이유 |
|---|---|---|
| MySQL 프로세스만 죽음 | 남음 | OS 메모리에 남아 있다가 OS가 디스크에 써준다 |
| 서버 전원이 꺼짐 | 사라짐 | OS 메모리도 함께 날아간다 |

## innodb_flush_log_at_trx_commit

커밋할 때 리두 로그를 어디까지 쓸지는 `innodb_flush_log_at_trx_commit` 이 정한다.

| 값 | 커밋할 때 | 잃을 수 있는 것 |
|---|---|---|
| 1 (기본값) | `write()` + `fsync()` | 없음 |
| 2 | `write()` 만, `fsync()` 는 약 1초마다 | 전원이 꺼지면 최근 약 1초 |
| 0 | 아무것도 안 함, 둘 다 약 1초마다 | MySQL만 죽어도 최근 약 1초 |

1이어야 완전한 ACID를 지킬 수 있다. 대신 커밋할 때마다 `fsync()` 가 끝나기를 기다려야 한다. 커밋이 많아질수록 이 기다림이 쌓인다.

## 그룹 커밋

`fsync()` 는 커밋 하나만 디스크에 보내는 것이 아니라, **그 파일에 지금까지 쓴 내용 전부** 를 보낸다. 그래서 여러 커밋이 기록을 써둔 뒤에 `fsync()` 를 한 번만 하면 모두 함께 저장된다. 이것을 **그룹 커밋** 이라고 한다.

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/ba242d69-b58c-405f-b732-9dbb0629f373" />

그룹 커밋은 따로 실행되는 단계가 아니다. 리두 로그를 처리하는 구조가 커밋이 저절로 묶이도록 만들어져 있다.

- **`fsync()` 는 그 지점까지 전부를 저장한다** : 220까지 `fsync()` 하면 220 앞의 기록도 모두 디스크에 들어간다.
- **커밋은 `fsync()` 가 아니라 위치를 기다린다** : 자기 `fsync()` 를 기다리지 않고, 디스크에 저장된 위치가 자기 기록의 끝(LSN)에 닿기를 기다린다. 그래서 다른 커밋이 일으킨 `fsync()` 로도 내 커밋이 끝날 수 있다.

커밋마다 자기가 `fsync()` 를 하고 끝나야 다음 커밋이 진행되는 구조였다면, 커밋 수만큼 `fsync()` 를 했을 것이다.

### MySQL 8.0의 리두 로그 스레드

MySQL 8.0부터는 커밋 스레드가 직접 `fsync()` 를 하지 않고, 전용 스레드가 나눠서 맡는다.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/26b7589a-c4b7-451e-89fa-db802de9f7ff" />

1. **커밋 스레드** : 자기 기록을 로그 버퍼에 붙이고, 기록이 끝나는 위치(LSN)까지 디스크에 저장되기를 기다린다.
2. **log writer 스레드** : 로그 버퍼의 내용을 OS 버퍼로 복사한다. `fsync()` 는 하지 않는다.
3. **log flusher 스레드** : `fsync()` 를 하고, 디스크까지 저장된 위치(`flushed_to_disk_lsn`)를 갱신한다.
4. **깨우기** : 커밋 스레드는 `fsync()` 가 언제 끝나는지 알 수 없어서 잠들어 기다린다. `fsync()` 가 끝나면 `flushed_to_disk_lsn` 이 자기 LSN 이상이 된 커밋들을 한꺼번에 깨운다. 깨어난 커밋은 그제서야 성공을 응답한다.

`fsync()` 한 번에 약 1ms가 걸리는 동안에도 커밋은 계속 로그 버퍼에 쌓인다. 다음 `fsync()` 는 그동안 쌓인 기록을 한 번에 디스크로 보낸다. 누가 일부러 묶는 것이 아니라, `fsync()` 가 느린 동안 커밋이 모이면서 자연스럽게 묶인다. 그래서 동시 커밋이 많을수록 더 많이 묶인다.

## 더 자세히

- [MySQL 8.4: Redo Log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html)
- [MySQL 8.4: Log Buffer](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log-buffer.html)
- [MySQL 8.4: Optimizing InnoDB Transaction Management](https://dev.mysql.com/doc/refman/8.4/en/optimizing-innodb-transaction-management.html)
- [MySQL 8.4: Optimizing InnoDB Redo Logging](https://dev.mysql.com/doc/refman/8.4/en/optimizing-innodb-logging.html)
- [MySQL 8.4 소스 문서: Background redo log threads](https://dev.mysql.com/doc/dev/mysql-server/8.4.9/PAGE_INNODB_REDO_LOG_THREADS.html)
- Real MySQL 8.0 1권 4장 InnoDB 스토리지 엔진 아키텍처