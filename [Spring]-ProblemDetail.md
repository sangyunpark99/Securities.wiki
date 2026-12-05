## 📌 ProblemDetail이란
HTTP API의 **에러 응답을 표준 JSON 형식으로 보내기 위한 Spring 클래스**입니다.
표준은 **RFC 9457 (Problem Details for HTTP APIs)** 입니다.

## 📌 RFC 9457 — 에러 응답 표준
- 목적: HTTP 응답 본문에 **기계가 읽을 수 있는 에러 정보**를 담는 형식을 정의합니다. API마다 에러 형식을 새로 만들지 않도록 하기 위한 표준입니다.
- JSON일 때 미디어 타입: `application/problem+json`

| 필드 | 의미 |
|---|---|
| `type` | 문제 종류를 나타내는 URI. 없으면 `"about:blank"`로 간주 |
| `title` | 문제 종류에 대한 짧은 요약 |
| `status` | HTTP 상태 코드 |
| `detail` | **이번에 발생한** 문제에 대한 설명 |
| `instance` | 이번에 발생한 문제를 가리키는 URI |

## 📌 Spring의 ProblemDetail 클래스
- RFC 9457 problem detail을 표현하는 클래스입니다. 표준 필드와 함께, 표준에 없는 필드를 담는 `properties` 맵을 가집니다.
- `ProblemDetail.forStatusAndDetail(status, detail)`: 상태 코드와 설명으로 객체를 만듭니다.
- `setProperty("key", value)`: 필드를 추가합니다. Jackson이 있으면 JSON의 **최상위 필드**로 출력됩니다.

### 반환하면 일어나는 일
- `@ExceptionHandler`나 `@RequestMapping` 메서드에서 `ProblemDetail`을 반환하면 RFC 9457 형식의 응답이 만들어집니다.
- **`ProblemDetail`의 `status` 값이 HTTP 응답 상태 코드가 됩니다.** → `ResponseEntity`로 감싸거나 `@ResponseStatus`를 따로 붙일 필요가 없습니다.

### ResponseEntityExceptionHandler와의 관계
- `ResponseEntityExceptionHandler`는 Spring MVC의 모든 예외를 처리하는 `@ControllerAdvice`용 기본 클래스입니다.
- 이 클래스를 상속해 `@ControllerAdvice`로 등록하면, **Spring MVC 예외(검증 실패, JSON 파싱 실패 등)도 RFC 9457 형식으로 응답**합니다.

## 📌 프로젝트에서 사용
`OrderExceptionHandler`가 `ResponseEntityExceptionHandler`를 상속하고, 직접 처리하는 예외도 `ProblemDetail`로 반환합니다.

```java
private static ProblemDetail rejected() {
    return ProblemDetail.forStatusAndDetail(HttpStatus.TOO_MANY_REQUESTS, "주문이 많아 지금은 처리할 수 없습니다.");
}
```

| 상황 | 상태 코드 | 처리하는 곳 |
|---|---|---|
| 요청 JSON 파싱 실패, `@Valid` 검증 실패 | 400 | `ResponseEntityExceptionHandler` (상속) |
| 워커 큐에서 주문 거부 (`RejectedExecutionException`) | 429 | `OrderExceptionHandler` |
| 매칭 중 예외 | 500 | `OrderExceptionHandler` |

### 왜 ProblemDetail을 썼나 (설계 판단)
- **에러 응답 형식을 하나로 맞추기 위해서입니다.** `ResponseEntityExceptionHandler`를 상속했으므로 400 응답은 이미 `ProblemDetail` 형식으로 나갑니다. 429·500만 다른 형식을 쓰면 같은 API에서 에러 형식이 두 가지가 됩니다.
- `ProblemDetail`만 반환하면 상태 코드까지 정해지므로 코드가 짧습니다.

---

## 📎 출처
- [RFC 9457 – Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) — 목적, 미디어 타입, 표준 필드
- [ProblemDetail (Spring Framework 6.2.x)](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/http/ProblemDetail.html) — 클래스 설명, `forStatusAndDetail`, `setProperty`
- [Error Responses (Spring Framework Reference)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html) — `ProblemDetail` 반환, `status`로 상태 코드 결정, `ResponseEntityExceptionHandler`
