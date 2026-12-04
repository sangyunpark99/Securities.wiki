## 📌 ThreadPoolExecutor
제출된 각 작업을 풀에 있는 여러 스레드 중 하나로 실행하는 `ExecutorService`입니다.  
스레드를 몇 개까지 만들지, 큐를 얼마나 둘지, 넘치면 어떻게 할지를 직접 정할 수 있습니다.

## 📌 사용 이유
공식 문서에서 스레드 풀이 두 가지 문제를 해결한다고 설명합니다.

- 성능: 작업마다 드는 호출 비용이 줄어서, 비동기 작업이 아주 많을 때 보통 성능이 좋아집니다.
- 자원 관리: 여러 작업을 실행하며 쓰는 스레드 같은 자원에 상한을 두고 관리하는 수단이 됩니다.

## 📌 생성자의 7가지 설정 값
```java
new ThreadPoolExecutor(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue, threadFactory, handler)
```
- `corePoolSize`: 놀고 있어도 풀에 유지하는 스레드 수 (`allowCoreThreadTimeOut`을 켜지 않은 경우)
- `maximumPoolSize`: 풀에 허용하는 최대 스레드 수
- `keepAliveTime`: 스레드 수가 core보다 많을 때, 초과 스레드가 새 작업을 기다리다가 종료되기까지의 최대 시간
- `unit`: `keepAliveTime`의 시간 단위
- `workQueue`: 실행 전 작업을 담아두는 큐
- `threadFactory`: 새 스레드를 만들 때 쓰는 팩토리 (이름, 스레드 그룹, 우선순위, 데몬 여부 등 지정)
- `handler`: 스레드 수와 큐의 용량이 한계에 도달해 막혔을 때 쓰는 처리기

## 📌 작업이 들어오면 어떤 순서로 처리되는가?

<p align="center">
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/d375df21-c67c-4854-9195-9062f413f2b0" />
</p>  

- core보다 적은 스레드가 돌고 있으면, 큐에 넣기보다 항상 새 스레드를 추가합니다. (다른 스레드가 놀고 있어도)
- core 이상이 돌고 있으면 새 스레드를 추가하기보다 항상 큐에 넣습니다.
- 큐에 넣을 수 없으면 새 스레드를 만들되, maximumPoolSize를 넘는다면 작업을 거부합니다.  

core가 다 차면 max까지 스레드가 늘어나지 않고 **큐가 먼저 차게** 됩니다.  
core 이상 max 미만일 때는 큐가 꽉 찬 경우에만 새 스레드를 만듭니다. 그래서 큐가 무제한이면 큐가 절대 차지 않으니 스레드는 core 개수 이상으로 절대 늘지 않습니다.  

공식 문서는 이때 만드는 새 스레드가 **그 요청(방금 들어온 작업)을 처리한다**고 설명합니다.  
그래서 그림과 같은 상황에서는 큐에서 기다리던 작업 2보다 방금 들어온 작업 3이 먼저 실행되어, 도착 순서(`1 → 2 → 3`)와 시작 순서(`1 → 3 → 2`)가 달라집니다.

## 📌 큐 전략 3가지

| 전략 | 큐 예시 | 특징 | 위험 |
|---|---|---|---|
| 직접 전달 | `SynchronousQueue` | 작업을 담아 두지 않고 스레드에 바로 넘김. 바로 실행할 스레드가 없으면 새 스레드 생성 | 거부를 피하려면 max를 무제한으로 둬야 해서, 요청이 몰리면 **스레드가 끝없이 늘 수 있음** |
| 무제한 큐 | 용량 없는 `LinkedBlockingQueue` | core 스레드가 바쁘면 큐에서 대기. 스레드는 core 이상 늘지 않음 (max 무의미) | 요청이 처리보다 빠르면 **큐가 끝없이 커질 수 있음** |
| 크기 제한 큐 | `ArrayBlockingQueue` | max가 유한할 때 자원 고갈을 막는 데 도움이 됨 | 큐 크기와 스레드 수 조정이 어려움 |

큰 큐 + 작은 풀은 CPU 사용량, OS 자원, 컨텍스트 스위칭 비용을 줄이지만 처리량이 낮아질 수 있고, 작은 큐 + 큰 풀은 CPU를 바쁘게 쓰지만 스케줄링 비용이 커져 처리량이 떨어질 수 있습니다.

## 📌 거부 정책 4가지
스레드와 큐가 모두 꽉 찼거나, 실행기가 이미 종료된 상태에서 작업이 들어오면 거부됩니다.

| 정책 | 동작 |
|---|---|
| `AbortPolicy` (기본값) | `RejectedExecutionException`을 던짐 |
| `CallerRunsPolicy` | `execute`를 호출한 스레드가 직접 작업을 실행 → 제출 속도를 늦추는 효과 |
| `DiscardPolicy` | 실행할 수 없는 작업을 그냥 버림 |
| `DiscardOldestPolicy` | 실행기가 종료되지 않았다면 큐 맨 앞(head)의 작업을 버리고 다시 시도 (다시 실패하면 반복될 수 있음) |

## 📌 스레드의 생성과 정리
- **처음엔 스레드가 없습니다.** core 스레드도 작업이 들어와야 만들어집니다. 미리 만들려면 `prestartCoreThread()` 또는 `prestartAllCoreThreads()`를 호출합니다.
- **초과 스레드는 정리됩니다.** core보다 많은 스레드가 `keepAliveTime`보다 오래 놀면 종료됩니다. `allowCoreThreadTimeOut(true)`로 core 스레드에도 적용할 수 있으며, 이때 `keepAliveTime`은 0보다 커야 합니다.

## 📌 종료

| 메서드 | 동작 |
|---|---|
| `shutdown()` | 새 작업은 받지 않고, 이미 제출된 작업은 마저 실행. **끝날 때까지 기다리지는 않음** |
| `awaitTermination(timeout, unit)` | 종료 요청 후 모든 작업이 끝나거나, 시간이 초과되거나, 현재 스레드가 인터럽트될 때까지 대기 |
| `shutdownNow()` | 실행 중인 작업의 중단을 시도하고, 대기 중인 작업은 처리하지 않고 큐에서 꺼내 목록으로 반환 |

권장 패턴: `shutdown()` → `awaitTermination(...)` → 시간 안에 안 끝나면 `shutdownNow()`

## 📌 `Executors` 팩토리와의 관계
일반적인 경우에는 미리 설정된 `Executors` 팩토리 메서드를 쓰는 것이 권장됩니다. 각 메서드의 공식 문서 설명은 다음과 같습니다.

| 팩토리 | 공식 문서 설명 |
|---|---|
| `newFixedThreadPool(n)` | 고정된 개수의 스레드를 재사용하며 **공유된 무제한 큐**에서 동작. 모든 스레드가 바쁘면 추가 작업은 큐에서 대기 |
| `newSingleThreadExecutor()` | **무제한 큐**에서 동작하는 단일 워커 스레드. 작업은 순차 실행이 보장되고 한 번에 하나만 실행됨 |
| `newCachedThreadPool()` | 필요할 때 새 스레드를 만들고, 쓸 수 있는 기존 스레드는 재사용. 60초 동안 쓰이지 않은 스레드는 종료 |

## 🔗 프로젝트와의 연결: `MatchingWorker`

> 이 섹션은 공식 문서 내용이 아니라, 위 내용을 바탕으로 한 **프로젝트의 설계 판단**입니다.

```java
new ThreadPoolExecutor(1, 1, 0L, TimeUnit.MILLISECONDS,
        new ArrayBlockingQueue<>(queueCapacity),
        runnable -> new Thread(runnable, name),
        new ThreadPoolExecutor.AbortPolicy());
```

| 설정 | 이유 |
|---|---|
| core = 1 | 스레드 1개만 사용 |
| **max = 1** | 스레드 추가가 일어나지 않음 → **작업 순서 역전과 동시 실행을 막아** 시간 우선 원칙과 스레드 한정을 지킴 |
| keepAlive = 0 | core = max라 초과 스레드가 없으므로 의미 없음 |
| `ArrayBlockingQueue` | 크기 제한 큐 → 주문이 몰려도 메모리가 무한히 늘지 않음 |
| `AbortPolicy` | 큐가 차면 주문 거부. `CallerRunsPolicy`를 쓰면 요청 스레드(Tomcat)가 매칭을 실행해 **스레드 한정이 깨짐** |
| `newSingleThreadExecutor()`를 쓰지 않은 이유 | 무제한 큐라서 주문 폭주 시 메모리가 고갈될 수 있음 |


## 📎 출처
- [ThreadPoolExecutor (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 생성자 인자, 작업 처리 규칙, 큐 전략, 거부 정책, 스레드 생성과 정리, `shutdownNow`
- [ExecutorService (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html) — `shutdown`, `awaitTermination`, 권장 종료 패턴
- [Executors (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html) — `newFixedThreadPool`, `newSingleThreadExecutor`, `newCachedThreadPool` 설명
