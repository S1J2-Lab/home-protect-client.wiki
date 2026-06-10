# 상태 관리(useState + sessionStorage) 선택 근거

## 개요

| 항목 | 내용 |
|------|------|
| 대상 기술 | React useState (내장), sessionStorage (Web 표준) |
| 분류 | 프론트엔드 상태 관리 |
| 결정 시점 | 개발 진행 중 (2026-04-23 ~ 05-03) |
| 결정자 | 프론트엔드 팀 |

---

## 상황 (Context)

HomeProtect는 사용자가 주소·계약 정보·임대차 서류를 입력하면 전세사기 위험을 분석해주는 서비스다. 로그인·회원가입이 없다. 개인정보를 최소한만 다루겠다는 방향으로 서비스를 설계했다.

실제로 전역 상태가 필요한 범위를 따져보면 생각보다 좁았다. 입력 데이터는 입력 페이지 안에서만 쓰이고, 분석 결과는 결과 페이지와 상세 페이지 두 곳에서만 필요하다. 여러 페이지가 동시에 같은 데이터를 참조하는 경우가 없었다.

`zustand`가 `package.json`에 의존성으로 추가되어 있었으나, 이 구조를 확인하고 실제 코드에서는 사용하지 않았다.

---

## 후보

| 후보 | 설명 |
|------|------|
| **React useState + sessionStorage** | React 내장 훅으로 로컬 상태 관리, 페이지 간 데이터는 sessionStorage에 저장 |
| **Zustand** | 경량 전역 상태 관리 라이브러리 |

---

## 비교

### Zustand

보일러플레이트가 적고 전역 상태를 여러 컴포넌트에서 간단하게 공유할 수 있다. 상태 공유 범위가 넓고 여러 페이지가 같은 데이터를 참조해야 하는 경우에 적합하다.

이 프로젝트에서는 그런 케이스가 없었다. 전역 상태를 도입했을 때 얻는 이점보다 구조가 복잡해지는 비용이 더 컸다. 전역 스토어를 도입하면 입력 데이터와 분석 결과가 페이지를 이동해도 메모리에 계속 남는다. 주소·계약 정보처럼 민감한 데이터가 불필요하게 잔존하는 구조가 되는데, 개인정보를 최소화하려는 서비스 방향과도 맞지 않았다.

### React useState + sessionStorage

각 페이지가 필요한 상태만 `useState`로 로컬 관리하고, 페이지 간 공유가 필요한 데이터(sessionId, 분석 결과)는 `sessionStorage`에 저장한다.

`sessionStorage`는 탭을 닫으면 자동으로 삭제된다. 분석이 끝난 후 사용자가 탭을 닫으면 개인정보가 브라우저에 남지 않는다. 서버의 Redis TTL 30분 정책과도 일관된 처리가 된다. `analysisStorage.ts`로 저장소 접근을 캡슐화해서 흩어진 `sessionStorage` 직접 호출을 한 곳에서 관리했다.

---

## 결정

**React useState + sessionStorage** 채택.

전역 상태가 실제로 필요한 범위가 없었고, 전역 스토어를 쓰면 오히려 개인정보가 불필요하게 메모리에 남는 문제가 생겼다. sessionStorage를 활용하면 페이지 간 데이터 공유와 탭 종료 시 자동 삭제를 동시에 해결할 수 있었다.

---

## 참고

- [React useState 공식 문서](https://react.dev/reference/react/useState)
- [MDN — sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)
