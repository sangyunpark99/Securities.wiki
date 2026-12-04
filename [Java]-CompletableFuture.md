## 📌 CompletableFuture
값과 상태를 **직접 설정해 완료시킬 수 있는 `Future`** 이며, `CompletionStage`로도 쓰여 완료 시점에 실행되는 후속 함수와 동작을 지원합니다.

- **바탕이 되는 `Future`:** 비동기 계산의 결과를 나타냅니다. 계산이 끝났는지 확인하고, 끝날 때까지 기다리고, 결과를 꺼내는 메서드를 제공합니다.
- **핵심 두 가지**
  1. **직접 완료시킬 수 있다:** 결과를 `complete(...)`로 원하는 시점에 넣을 수 있습니다.
  2. **이어 붙일 수 있다:** 완료되면 실행할 다음 작업을 연결할 수 있습니다.

## 📌 완료시키기

| 메서드 | 공식 문서 설명 |
|---|---|
| `complete(value)` | 아직 완료되지 않았다면, `get()` 등이 돌려줄 값을 이 값으로 정함. 이 호출로 완료 상태가 됐으면 `true`, 아니면 `false` 반환 |
| `completeExceptionally(ex)` | 아직 완료되지 않았다면, 이후 `get()` 등이 이 예외를 던지게 함 |
| `cancel(boolean)` | 아직 완료되지 않았다면 `CancellationException`으로 완료시킴 |

- **취소도 예외 완료의 한 형태입니다.** 이 클래스는 자신을 완료시키는 계산을 직접 제어하지 않으므로, 취소를 예외 완료의 한 형태로 다룹니다. `cancel`은 `completeExceptionally(new CancellationException())`과 같은 효과입니다.
- **완료는 한 번뿐입니다.** 두 개 이상의 스레드가 `complete`, `completeExceptionally`, `cancel`을 시도하면 그중 하나만 성공합니다.

## 📌 결과 꺼내기

| 메서드 | 공식 문서 설명 |
|---|---|
| `get()` | 필요하면 완료될 때까지 기다린 뒤 결과 반환. 취소되면 `CancellationException`, 예외로 완료되면 `ExecutionException`, 기다리는 중 인터럽트되면 `InterruptedException` |
| `join()` | 완료되면 결과 반환, 예외로 완료됐으면 unchecked 예외를 던짐. 계산 중 예외가 났다면 그 예외를 원인으로 담은 `CompletionException`을 던짐 |
| `getNow(valueIfAbsent)` | 완료됐으면 결과 반환(또는 발생한 예외를 던짐), 아니면 주어진 기본값 반환 |
| `isDone()` | 정상, 예외, 취소 중 어떤 방식으로든 완료됐으면 `true` |

## 📌 비동기 작업 시작하기

| 메서드 | 공식 문서 설명 |
|---|---|
| `supplyAsync(Supplier)` | `ForkJoinPool.commonPool()`에서 실행되는 작업이 Supplier를 호출해 얻은 값으로 비동기 완료시키는 새 CompletableFuture 반환 |
| `supplyAsync(Supplier, Executor)` | 위와 같은 일을 주어진 실행기에서 수행 |
| `runAsync(Runnable)` | `commonPool()`에서 주어진 동작을 실행한 뒤 비동기 완료되는 새 CompletableFuture 반환 |

## 📌 이어 붙이기 (CompletionStage)
`CompletionStage`는 비동기일 수 있는 계산의 한 단계로, 다른 단계가 완료되면 동작을 수행하거나 값을 계산합니다. 한 단계가 완료되면 그에 의존하는 다른 단계들이 실행될 수 있습니다.

### 메서드 이름 규칙
- **apply / accept / run:** 인자와 결과가 필요한지에 따라 Function, Consumer, Runnable로 표현하며, 메서드 이름에 각각 `apply`, `accept`, `run`이 들어갑니다.

```java
stage.thenApply(x -> square(x))           // 값을 받아 새 값을 만듦
     .thenAccept(x -> System.out.print(x)) // 값을 받아 소비만 함
     .thenRun(() -> System.out.println()); // 값 없이 실행만 함
```

- **then / combine / either:** 단계 하나에 의존하면 `then` 접두어를 씁니다. 두 단계가 모두 완료돼야 실행되는 것은 결과를 합치는(`combine`) 메서드를 씁니다. 둘 중 하나(`either`)에 의존하면 어느 쪽 결과가 쓰일지는 보장되지 않습니다.

| 메서드 | 공식 문서 설명 |
|---|---|
| `thenApply` | 이 단계가 정상 완료되면 그 결과를 인자로 주어진 함수를 실행하는 새 단계 반환 |
| `thenAccept` | 이 단계가 정상 완료되면 그 결과를 인자로 주어진 동작을 실행하는 새 단계 반환 |
| `thenCompose` | 주어진 함수가 돌려준 CompletionStage와 같은 값으로 완료되는 새 단계 반환 |
| `thenCombine` | 이 단계와 다른 단계가 모두 정상 완료되면 두 결과를 인자로 주어진 함수를 실행하는 새 단계 반환 |
| `allOf(...)` | 주어진 CompletableFuture들이 모두 완료되면 완료되는 새 CompletableFuture 반환 |
| `anyOf(...)` | 주어진 CompletableFuture 중 하나라도 완료되면 같은 결과로 완료되는 새 CompletableFuture 반환 |

## 📌 예외 처리

| 메서드 | 공식 문서 설명 |
|---|---|
| `exceptionally` | 이 단계가 예외로 완료되면 그 예외를 인자로 주어진 함수를 실행하는 새 단계 반환 |
| `handle` | 이 단계가 정상 또는 예외로 완료되면 결과와 예외를 인자로 주어진 함수를 실행하는 새 단계 반환 |
| `whenComplete` | 이 단계와 같은 결과나 예외를 가지며, 이 단계가 완료되면 주어진 동작을 실행하는 새 단계 반환 |

- `exceptionally`는 예외로 완료될 때만 실행되고, `handle`과 `whenComplete`는 항상 실행되므로 `exception == null`인지 확인해서 써야 합니다.
- **예외는 뒤 단계로 전파됩니다.** 어떤 단계의 계산이 (unchecked) 예외나 오류로 비정상 종료되면, 그 완료에 의존하는 모든 단계도 그 예외를 원인으로 담은 `CompletionException`으로 예외 완료됩니다.

## 📌 후속 작업은 어느 스레드에서 실행되나

| 방식 | 공식 문서 설명 |
|---|---|
| async가 아닌 메서드 (`thenApply`, `thenAccept` 등) | 현재 CompletableFuture를 완료시키는 스레드나, 완료 메서드를 호출한 다른 스레드가 실행할 수 있음 |
| `Async` 메서드, 실행기 지정 없음 | `ForkJoinPool.commonPool()`에서 실행. 단, commonPool이 병렬성 2 이상을 지원하지 않으면 작업마다 새 스레드 생성 |
| `Async` 메서드, 실행기 지정 | 주어진 Executor에서 실행 |

## 📌 타임아웃

| 메서드 | 공식 문서 설명 |
|---|---|
| `orTimeout(timeout, unit)` | 주어진 시간 안에 완료되지 않으면 `TimeoutException`으로 예외 완료 |
| `completeOnTimeout(value, timeout, unit)` | 주어진 시간 안에 완료되지 않으면 주어진 값으로 완료 |

## 🔗 프로젝트와의 연결: `MatchingWorker`

이 섹션은 공식 문서 내용이 아니라 **프로젝트의 설계 판단**입니다.

```java
    public CompletableFuture<List<TradeEvent>> submit(OrderCommand orderCommand) {
        CompletableFuture<List<TradeEvent>> result = new CompletableFuture<>();

        try {
            executor.execute(() -> {
                try {
                    OrderBook book = books.computeIfAbsent(orderCommand.stockCode(), code -> new OrderBook());
                    result.complete(book.order(orderCommand));
                } catch (Exception e) {
                    result.completeExceptionally(e);
                }
            });
        } catch (RejectedExecutionException e) {
            result.completeExceptionally(e);
        }

        return result;
    }
```

1. **비동기 결과 전달 (`new CompletableFuture<>()`)**: 요청 스레드가 워커 큐에 주문을 넣고, 매칭 결과를 기다리지 않고 즉시 결과 핸들을 반환받기 위해 사용.
2. **결과/예외 완료 (`complete` / `completeExceptionally`)**
   - 매칭 성공 → **워커 스레드**가 `complete`로 체결 결과를 채움
   - 매칭 중 예외 → **워커 스레드**가 `completeExceptionally`로 실패 처리
   - 큐 포화로 거부(Load Shedding) → `execute()`가 던진 `RejectedExecutionException`을 **요청 스레드**가 `completeExceptionally`로 즉시 실패 처리 (워커는 이 주문을 받지 못함)

### 나중에 고려할 문제
3. **스레드 격리 (`thenAcceptAsync` + 전용 Executor)**: non-async 후속 작업은 완료시키는 스레드(= 워커 스레드)에서 실행될 수 있으므로, 후속 처리를 별도 스레드 풀로 분리. (결과를 받는 쪽에서 적용)
4. **타임아웃 방어 (`orTimeout`)**: 워커 장애나 극심한 지연 시 요청 스레드가 무한 대기하지 않도록 제한 시간 설정.
   - `CompletableFuture`는 자신을 완료시키는 계산을 직접 제어하지 않으므로, 타임아웃이 나도 **워커 큐에 들어간 주문은 그대로 남아 이후 체결될 수 있음**.

## 📎 출처
- [CompletableFuture (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — 정의, 완료/취소, 결과 꺼내기, 비동기 시작, 메서드 설명, 실행 스레드, 타임아웃
- [CompletionStage (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletionStage.html) — 단계의 개념, 메서드 이름 규칙, 실행 방식, 예외 전파
- [Future (Java SE 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html) — Future의 정의
