### 🏠 프로젝트 개요

### 🧭 아키텍처 의사결정 기록
- [[매칭 엔진] 호가창 자료구조와 스레드 모델 설계](https://github.com/sangyunpark99/Securities/wiki/%5B%EB%A7%A4%EC%B9%AD-%EC%97%94%EC%A7%84%5D-%ED%98%B8%EA%B0%80%EC%B0%BD-%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0%EC%99%80-%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%AA%A8%EB%8D%B8-%EC%84%A4%EA%B3%84)
- [[매칭 엔진] 주문 라우팅과 매칭 워커 구조](https://github.com/sangyunpark99/Securities/wiki/%5B%EB%A7%A4%EC%B9%AD-%EC%97%94%EC%A7%84%5D-%EC%A3%BC%EB%AC%B8-%EB%9D%BC%EC%9A%B0%ED%8C%85%EA%B3%BC-%EB%A7%A4%EC%B9%AD-%EC%9B%8C%EC%BB%A4-%EA%B5%AC%EC%A1%B0)
- [주문이 체결되기까지의 흐름](https://github.com/sangyunpark99/Securities/wiki/%EC%A3%BC%EB%AC%B8%EC%9D%B4-%EC%B2%B4%EA%B2%B0%EB%90%98%EA%B8%B0%EA%B9%8C%EC%A7%80%EC%9D%98-%ED%9D%90%EB%A6%84)

### 🔥 트러블슈팅 & 장애 복구
- [주문 흐름 동시성 문제 해결기](https://github.com/sangyunpark99/Securities/wiki/%EC%A3%BC%EB%AC%B8-%ED%9D%90%EB%A6%84%EC%9D%98-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%EA%B8%B0)
- [체결되는 순간 다음 주문이 409로 거절되는 문제](https://github.com/sangyunpark99/Securities/wiki/%EC%B2%B4%EA%B2%B0%EB%90%98%EB%8A%94-%EC%88%9C%EA%B0%84-%EB%8B%A4%EC%9D%8C-%EC%A3%BC%EB%AC%B8%EC%9D%B4-409%EB%A1%9C-%EA%B1%B0%EC%A0%88%EB%90%98%EB%8A%94-%EB%AC%B8%EC%A0%9C)

### 📊 성능 테스트 & 튜닝 리포트
- [주문 기준선 부하 테스트 (10 → 80) 측정 결과](https://github.com/sangyunpark99/Securities/wiki/%EC%A3%BC%EB%AC%B8-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC:-%EC%B4%88%EB%8B%B9-10-%E2%86%92-80%EA%B1%B4)
- [주문 부하 테스트 (80 → 240) 측정 결과](https://github.com/sangyunpark99/Securities/wiki/%EC%A3%BC%EB%AC%B8-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8:-%EC%B4%88%EB%8B%B9-80-%E2%86%92-240%EA%B1%B4)
- [DB 인스턴스 분리 후 초당 240건 다시 측정하기](https://github.com/sangyunpark99/Securities/wiki/DB-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%B6%84%EB%A6%AC-%ED%9B%84-%EC%B4%88%EB%8B%B9-240%EA%B1%B4-%EB%8B%A4%EC%8B%9C-%EC%B8%A1%EC%A0%95%ED%95%98%EA%B8%B0)
- [주문 부하테스트 (240 → 400) 측정 결과](https://github.com/sangyunpark99/Securities/wiki/%EC%A3%BC%EB%AC%B8-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-(240-%E2%86%92-400)-%EC%B8%A1%EC%A0%95-%EA%B2%B0%EA%B3%BC)

### 📚 개념
- [[자료구조] TreeMap](https://github.com/sangyunpark99/Securities/wiki/%5B%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0%5D-TreeMap)
- [[CS] CPU 캐시와 메모리 계층](https://github.com/sangyunpark99/Securities/wiki/%5BCS%5D-CPU-%EC%BA%90%EC%8B%9C%EC%99%80-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EA%B3%84%EC%B8%B5)
- [[CS] CPU iowait](https://github.com/sangyunpark99/Securities/wiki/iowait)
- [[Java] ThreadPoolExecutor](https://github.com/sangyunpark99/Securities/wiki/%5BJava%5D-ThreadPoolExecutor)
- [[Java] CompletableFuture](https://github.com/sangyunpark99/Securities/wiki/%5BJava%5D-CompletableFuture)
- [[Spring] CompletableFuture로 응답 시 요청 흐름](https://github.com/sangyunpark99/Securities/wiki/%5BSpring%5D-CompletableFuture-%EC%9D%91%EB%8B%B5%EC%8B%9C-%EC%9A%94%EC%B2%AD-%ED%9D%90%EB%A6%84)
- [[Spring] ProblemDetail](https://github.com/sangyunpark99/Securities/wiki/%5BSpring%5D-ProblemDetail)
- [[MySQL] Lost Update와 낙관적 락](https://github.com/sangyunpark99/Securities/wiki/%5BDB%5D-Lost-Update%EC%99%80-%EB%82%99%EA%B4%80%EC%A0%81-%EB%9D%BD)
- [[MySQL] Redo Log & Group Commit](https://github.com/sangyunpark99/Securities/wiki/%5BMySQL%5D-%EB%A6%AC%EB%91%90-%EB%A1%9C%EA%B7%B8-&-%EA%B7%B8%EB%A3%B9-%EC%BB%A4%EB%B0%8B)
- [[성능] Tail Latency](https://github.com/sangyunpark99/Securities/wiki/Tail-Latency)
### 📈 용어 노트
- [[증권 용어] 지정가 & 시장가](https://github.com/sangyunpark99/Securities/wiki/%5B%EC%A6%9D%EA%B6%8C-%EC%9A%A9%EC%96%B4%5D-%EC%8B%9C%EC%9E%A5%EA%B0%80-&-%EC%A7%80%EC%A0%95%EA%B0%80)