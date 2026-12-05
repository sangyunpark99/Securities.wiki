## 📌 CompletableFuture로 응답하면 어떻게 될까
주문 API는 체결 결과(`List<TradeEvent>`)를 바로 반환하지 않고, 아직 비어 있는 `CompleteFuture`를 반환합니다.
```java
@PostMapping("/orders")
public CompletableFuture<List<TradeEvent>> order(@Valid @RequestBody OrderRequest request) {
    OrderCommand command = new OrderCommand(...);
    return orderRouter.route(command);
}
```
Spring MVC는 컨트롤러가 반환한 `CompletableFuture`를 **비동기 요청 처리**로 다룹니다.

## 📌 처리 흐름
<p align = "center">
<img width="810" height="622" alt="image" src="https://github.com/user-attachments/assets/c713f20d-3a8b-45da-bfcf-b6711e4de190" />
</p>

1. Tomcat 스레드: 컨트롤러가 `route()`를 호출하고, 비어 있는 `CompletableFuture`를 반환
2. Tomcat 스레드: Spring MVC가 `request.startAsync()` 호출
3. Tomcat 스레드: `DispatcherServlet`과 필터가 요청 처리 스레드에서 빠져나감. **응답은 열린 상태로 유지**
4. Worker 스레드: 매칭 후 `completer(체결 결과) 호출`
5. Spring MVC가 요청을 서블릿 컨테이너로 다시 보냄(dispatch)
6. Tomcat 스레드: `DispatcherServlet`이 다시 호출되어, 체결 결과를 반환값으로 처리를 이어감 → JSON 응답

- Tomcat 스레드는 매칭이 끝나기를 기다리지 않고 반환됩니다. 공식 문서에서 `startAsync`를 호출하면 서블릿과 필터는 빠져나가지만 응답은 나중에 처리를 마칠 수 있도록 열려 있습니다.
- `AsyncContext.dispatch`는 애플리케이션이 **서블릿 컨테이너 스레드에서** 요청 처리를 재개하게 해 줍니다. 그래서 응답을 만드는 일은 워커 스레드가 아니라 컨테이너 스레드에서 이어집니다.

## 📌 실제 로그로 확인한 흐름
공식 문서 내용이 실제로 그렇게 동작하는지 로그로 확인했습니다.
```java
log.info("Controller 진입");
CompletableFuture<List<TradeEvent>> future = orderRouter.route(command);
future.whenComplete((result, e) -> log.info("future 완료"));
log.info("Controller 반환");
return future;
```
### 경우 1.비동기 시작 전에 매칭이 끝난 경우 (매수 주문, 체결 없음)
<img width="1286" height="337" alt="image" src="https://github.com/user-attachments/assets/6a259850-6379-4464-be8e-dd14d639c8a9" />

결과 설정부터 JSON 쓰기까지 요청을 받은 **Tomcat 스레드(`exec-1`)가 전부 처리**했습니다.

### 왜 Tomcat 스레드가 전부 처리했나
이 경우에도 주문 처리(매칭)는 워커 스레드가 정상적으로 수행했습니다. `future완료` 로그가 `matching-worker-0`에서 찍혔고, 응답이 `[]`인 것은 반대편 주문이 없어 체결이 일어나지 않기 때문입니다.  
매칭이 `Started async request`보다 먼저 끝나서 Spring이 결과를 받을 준비를 했을 때 `CompletableFuture`는 이미 완료된 상태였습니다. 공식문서에 따르면 non-async 메서드로 등록한 후속 동작은 future를 완료시키는 스레드뿐 아니라 완료 메서드를 호출하는 다른 스레드가 실행할 수도 있습니다. 실제로 이 경우에는 결과 설정과 dispatch 요청이 워커 스레드가 아니라 Tomcat 스레드(`exec-1`)에서 실행된 것으로 관찰됐습니다.  

그렇다고 비동기 처리를 건너뛴 것은 아닙니다. `Exiting but response remains open`과 `ASYNC dispatch`로그에서 보이듯 `startAsync()` → dispatch → 재개 과정은 그대로 거쳤고, 그 과정을 처리한 스레드가 모두 Tomcat 스레드였을 뿐입니다.

### 경우 2.비동기 시작 후에 매칭이 끝난 경우(매도 주문, 체결 1건)
<img width="1286" height="337" alt="image" src="https://github.com/user-attachments/assets/32fa264f-188c-4cbc-ac1e-32974b6755e7" />
결과 설정과 dispatch 요청은 워커 스레드, JSON 쓰기는 Tomcat 스레드가 했습니다.

