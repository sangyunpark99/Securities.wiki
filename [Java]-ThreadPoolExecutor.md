## 📌 ThreadPoolExecutor
작업(Runnable)을 받아 큐에 쌓아 두고, 정해진 수의 스레드가 꺼내서 실행하는 실행기입니다.  
스레드를 몇 개까지 만들지, 큐를 얼마나 둘지, 넘치면 어떻게 할지를 직접 정할 수 있습니다.

## 📌 사용 이유
공식 문서에서 스레드 풀이 두 가지 문제를 해결한다고 설명합니다.

- 성능: 작업마다 드는 호출 비용이 줄어서, 비동기 작업이 아주 많을 때 보통 성능이 좋아집니다. **작업마다 스레드를 새로 만들지 않고 재사용**하기 때문입니다.
- 자원 관리: 여러 작업을 실행하며 쓰는 스레드 같은 자원에 상한을 두고 관리하는 수단이 됩니다.

## 📌 생성자의 7가지 설정 값
```java
new ThreadPoolExecutor(corePoolSize, maximumPoolSize, keepAliveTime, unit,workQueue, threadFactory, handler)
```
- `corePoolSize`: 놀고 있어도 풀에 유지하는 스레드 수
- `maximumPoolSize`: 풀에 허용하는 최대 스레드 수
- `keepAliveTime`: 스레드 수가 core보다 많을 때, 초과 스레드가 새 작업을 기다리다가 종료되기까지의 최대 시간
- `unit`: `keepAliveTime`의 시간 단위
- `workQueue`: 실행 전 작업을 담아두는 큐
- `threadFactory`: 새 스레드를 만들 때 쓰는 팩토리 (이름, 데몬 여부 등 지정)
- `handler`: 스레드 수와 큐의 용량이 한계에 도달해 막혔을 때 쓰는 처리기

## 📌 작업이 들어오면 어떤 순서로 처리되는가?

<p align="center">
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/d375df21-c67c-4854-9195-9062f413f2b0" />
</p>  

- core보다 적은 스레드가 돌고 있으면 항상 새 스레드를 추가합니다.
- core 이상이 돌고 있으면 새 스레드를 추가하기보다 항상 큐에 넣습니다.
- 큐에 넣을 수 없으면 새 스레드를 만들되, maximumPoolSize를 넘는다면 작업을 거부합니다.  

그림과 같은 상황에서는 순서가 역전될 수 있습니다.  

core가 다 차면 max까지 스레드가 늘어나지 않고 **큐가 먼저 차게** 됩니다.  
core 이상 max 미만일 때는 큐가 꽉 찬 경우에만 새 스레드를 만듭니다. 그래서 큐가 무제한이면 큐가 절대 차지 않으니 스레드는 core개수 이상으로 절대 늘지 않습니다.  

## 📌 큐 전략 3가지

| 전략 | 큐 예시 | 특징 | 위험 |
|---|---|---|---|
| 직접 전달 | `SynchronousQueue` | 작업을 담아 두지 않고 스레드에 바로 넘김. 놀고 있는 스레드가 없으면 새 스레드 생성 | 거부를 피하려면 max를 크게 둬야 해서, 요청이 몰리면 **스레드가 끝없이 늘 수 있음** |
| 무제한 큐 | 용량 없는 `LinkedBlockingQueue` | core 스레드가 바쁘면 큐에서 대기. 스레드는 core 이상 늘지 않음 (max 무의미) | 요청이 처리보다 빠르면 **큐가 끝없이 커질 수 있음** |
| 크기 제한 큐 | `ArrayBlockingQueue` | 자원 고갈을 막을 수 있음 | 큐 크기와 스레드 수 조정이 어려움 |

큰 큐 + 작은 풀은 CPU와 컨텍스트 스위칭 비용을 줄이지만 처리량이 낮아질 수 있고, 작은 큐 + 큰 풀은 CPU를 바쁘게 쓰지만 스케줄링 비용이 커질 수 있습니다.

## 📌 거부 정책 4가지
스레드와 큐가 모두 꽉 찼거나, 실행기가 이미 종료된 상태에서 작업이 들어오면 거부됩니다.

| 정책 | 동작 |
|---|---|
| `AbortPolicy` (기본값) | `RejectedExecutionException`을 던짐 |
| `CallerRunsPolicy` | `execute`를 호출한 스레드가 직접 작업을 실행 → 제출 속도를 늦추는 효과 |
| `DiscardPolicy` | 작업을 조용히 버림 |
| `DiscardOldestPolicy` | 큐 맨 앞(가장 오래된) 작업을 버리고 다시 시도 |

## 📌 스레드의 생성과 정리
- **처음엔 스레드가 없습니다.** core 스레드도 작업이 들어와야 만들어집니다. 미리 만들려면 `prestartAllCoreThreads()`를 호출합니다.
- **초과 스레드는 정리됩니다.** core보다 많은 스레드가 `keepAliveTime`보다 오래 놀면 종료됩니다. `allowCoreThreadTimeOut(true)`로 core 스레드에도 적용할 수 있습니다.

## 📌 종료

| 메서드 | 동작 |
|---|---|
| `shutdown()` | 새 작업은 받지 않고, 이미 제출된 작업은 마저 실행. **끝날 때까지 기다리지는 않음** |
| `awaitTermination(timeout, unit)` | 모든 작업이 끝나거나 시간이 초과될 때까지 대기 |
| `shutdownNow()` | 실행 중인 작업까지 중단을 시도 |

권장 패턴: `shutdown()` → `awaitTermination(...)` → 시간 안에 안 끝나면 `shutdownNow()`

## 📌 `Executors` 팩토리와의 관계
일반적인 경우에는 미리 설정된 `Executors` 팩토리 메서드를 쓰는 것이 권장되지만, 내부 설정을 알고 써야 합니다.

| 팩토리 | 사실상의 설정 | 주의 |
|---|---|---|
| `newFixedThreadPool(n)` | core = max = n, 무제한 큐 | 큐가 무한히 커질 수 있음 |
| `newSingleThreadExecutor()` | 스레드 1개, 무제한 큐 | 큐가 무한히 커질 수 있음 |
| `newCachedThreadPool()` | core 0, max 무제한, 직접 전달 | 스레드가 무한히 늘 수 있음 |

## 🔗 프로젝트와의 연결: `MatchingWorker`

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
- [ThreadPoolExecutor (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) — 생성자 인자, 작업 처리 규칙, 큐 전략, 거부 정책, 스레드 생성과 정리
- [ExecutorService (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html) — `shutdown`, `awaitTermination`
- [Executors (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html) — `newSingleThreadExecutor`의 무제한 큐