# HTTP 통신 및 실시간 수신(Axios + SSE) 선택 근거

## 개요

| 항목 | 내용 |
|------|------|
| 대상 기술 | Axios ^1.16.0 + Web 표준 EventSource (SSE) |
| 분류 | 프론트엔드 HTTP 통신 / 실시간 데이터 수신 |
| 결정 시점 | 개발 진행 중 (2026-04-23 ~ 05-03) |
| 결정자 | 프론트엔드 팀 |

---

## 상황 (Context)

HomeProtect의 핵심 흐름은 두 단계로 나뉜다.

1. **정보 입력 단계**: 사용자가 주소를 검색하고, 계약 정보를 입력하고, 임대차 서류를 업로드한다. 각 단계는 REST API로 서버에 전달된다.
2. **분석 단계**: 서버가 전세가율·등기부·계약서·건축물대장 4가지 분석을 병렬로 수행한다. 각 분석이 완료될 때마다 결과를 화면에 실시간으로 표시해야 한다.

두 단계의 통신 방식이 다르다. 입력 단계는 요청을 보내고 응답을 받는 일반적인 REST 통신이고, 분석 단계는 서버가 완료 이벤트를 능동적으로 클라이언트에 전달하는 실시간 스트리밍이다. 두 요구사항에 맞는 기술을 각각 선택해야 했다.

---

## HTTP 통신: Axios vs fetch

### 후보

| 후보 | 설명 |
|------|------|
| **Axios** | Promise 기반 HTTP 클라이언트 라이브러리 |
| **fetch** | 브라우저/Node 내장 Web API |

### 비교

**fetch**는 브라우저 내장이라 별도 설치가 필요 없다. 그러나 fetch는 4xx/5xx 응답을 받아도 Promise를 reject하지 않아서 매 요청마다 응답 상태를 직접 체크해야 한다. 타임아웃도 기본 미지원이라 `AbortController`를 별도로 관리해야 한다.

**Axios**는 인터셉터 하나로 모든 요청의 에러 응답을 한 곳에서 처리할 수 있다. HomeProtect의 API는 네트워크 오류와 HTTP 오류를 모두 동일한 `ApiError` 포맷으로 정규화해야 했는데, `apiClient.interceptors.response`로 이 처리를 단 한 곳에 모을 수 있었다. fetch로 같은 수준의 일관성을 만들려면 wrapper 함수를 직접 만들고 모든 요청에서 빠짐없이 거치도록 강제해야 하는데, 실수가 생기기 쉽다.

### 결정: Axios

에러 응답 정규화를 인터셉터로 구조적으로 강제할 수 있다는 점이 결정적이었다. 요청이 늘어나도 공통 처리가 빠지는 실수를 방지할 수 있었다.

---

## 실시간 수신: SSE vs WebSocket vs Polling

### 후보

| 후보 | 설명 |
|------|------|
| **SSE (EventSource)** | HTTP 기반 서버→클라이언트 단방향 스트리밍, Web 표준 |
| **WebSocket** | TCP 기반 양방향 Full-duplex 통신 |
| **Polling** | 클라이언트가 주기적으로 서버에 상태 요청 |

### 비교

**Polling**은 구현이 단순하지만 분석이 끝날 때까지 클라이언트가 계속 요청을 보내야 한다. 4개 분석이 완료되는 데 수십 초가 걸릴 수 있는데, 그동안 불필요한 요청을 반복하는 건 서버 부하를 키운다.

**WebSocket**은 양방향 통신이 가능하다. 하지만 분석 진행 상태 전달은 서버가 클라이언트에게 이벤트를 순서대로 보내는 단방향이면 충분하다. 클라이언트에서 서버로 보낼 데이터가 없는데 양방향 연결을 유지하는 건 불필요한 복잡도다. 서버에서도 별도 WebSocket 설정이 필요하다.

**SSE**는 HTTP 위에서 동작해서 별도 프로토콜 업그레이드 없이 백엔드의 Spring WebFlux `Flux<ServerSentEvent>`로 바로 구현 가능했다. 브라우저 내장 `EventSource` API만으로 클라이언트를 구성할 수 있고 추가 라이브러리가 필요 없다. 자동 재연결도 기본 지원된다.

### 결정: SSE (EventSource)

4개 분석의 완료 이벤트를 서버가 순서대로 내려보내는 단방향 스트리밍에 가장 자연스러운 선택이었다. 백엔드가 이미 Spring WebFlux 기반이라 구현 비용도 낮았다.

---

## 참고

- [Axios 공식 문서](https://axios-http.com/docs/intro)
- [MDN — EventSource (SSE)](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)
- [Spring WebFlux — SSE](https://docs.spring.io/spring-framework/docs/current/reference/html/web-reactive.html#webflux-codecs-serversentevents)
