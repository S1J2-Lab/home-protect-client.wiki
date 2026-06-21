## E2E 테스트 중 발견한 문제: sessionId 전달 방식 불일치

### **현상**

E2E 테스트 작성 중 `AnalyzingPage` POM의 `goto()` 메서드가 sessionStorage에 sessionId를 심어도 앱이 인식하지 못하는 것을 발견. 원인을 추적하니 `AnalysisLoadingPage`가 sessionStorage를 전혀 읽지 않고 `location.state`만 읽고 있었음.

### 실제 흐름

```jsx
InputPage Step2
  → analysis/init 응답으로 sessionId 수신
  → saveAnalysisSessionId(sessionId)        // sessionStorage 저장
  → Step3로 이동 (같은 페이지 내부)

InputPage Step3 제출
  → getAnalysisSessionId()                  // sessionStorage에서 꺼냄
  → runAnalysis({ sessionId, ... }) 호출
  → navigate('/analyze', { state: { sessionId } })  // ← 이미 sessionStorage에 있는데 location.state로도 전달

AnalyzingPage
  → location.state.sessionId               // sessionStorage는 읽지 않음
  → analysis/stream 연결
  → 완료 시 saveAnalysisSessionId(sessionId) // ← 이미 저장돼 있는데 중복 재저장
  → navigate('/result', { state: { sessionId } })

ResultPage
  → location.state?.sessionId ?? getAnalysisSessionId()  // 새로고침 대비 폴백

```

### **구체적인 문제**

1. **AnalyzingPage가 sessionStorage를 읽지 않는다.**
InputPage에서 이미 sessionStorage에 저장해뒀는데 AnalyzingPage는 읽지 않아. 결과적으로 테스트나 직접 접근 시 sessionStorage에 값이 있어도 에러 처리됨.
2. **AnalyzingPage의 `saveAnalysisSessionId()` 재저장이 중복이다.**
InputPage Step2에서 이미 저장한 값을 완료 시점에 다시 저장함. 재저장의 의도(ResultPage 새로고침 대비)가 코드에 드러나지 않아 읽는 사람이 이유를 파악하기 어려움.

**왜 이렇게 됐나:**
Step3 제출 시점에 `getAnalysisSessionId()`로 꺼낸 sessionId 변수가 손에 있는 상태에서, "어차피 있으니까 navigate에 같이 넘기면 더 명시적이지 않나"라는 판단으로 `state: { sessionId }`를 추가한 것이 시작점. 이 선택이 AnalyzingPage 작성자에게 "sessionStorage 대신 location.state로 읽으면 되겠다"는 방향을 제시했고, 이후 새로고침 복구 요구사항이 생기면서 sessionStorage 저장을 덧붙였지만 location.state 의존을 정리하지 않아 두 방식이 혼재하게 됨. 코드 리뷰에서 잡힐 수 있었던 문제였지만, 일정이 촉박한 상황에서 리뷰가 충분히 이뤄지지 못한 채 머지됨.

---

### 개선 방향

**sessionStorage로 통일한다.**

변경 전 후 비교:

|  | 변경 전 | 변경 후 |
| --- | --- | --- |
| InputPage → AnalyzingPage | location.state로 전달 | 제거 (sessionStorage에 이미 있음) |
| AnalyzingPage | location.state만 읽음 | sessionStorage에서 읽음 |
| AnalyzingPage 완료 시 재저장 | 있음 (중복) | 제거 |
| AnalyzingPage → ResultPage | location.state로 전달 | 제거 |
| ResultPage | location.state 우선, sessionStorage 폴백 | sessionStorage만 읽음 |

변경 후 흐름:

```jsx
InputPage Step2  → saveAnalysisSessionId(sessionId)
InputPage Step3  → getAnalysisSessionId() → runAnalysis() 호출
                 → navigate('/analyze')        // state 불필요

AnalyzingPage    → getAnalysisSessionId() → analysis/stream 연결
                 → navigate('/result')         // state 불필요, 재저장도 불필요

ResultPage       → getAnalysisSessionId() → analysis/result 호출
                 // 새로고침해도 sessionStorage가 살아있으므로 정상 동작
```

**이 방향의 근거:**

- sessionId는 어차피 새로고침 대비로 sessionStorage에 한 번은 저장해야 하는 데이터
- 저장한다면 location.state로 중복 전달할 이유가 없음
- 모든 페이지가 같은 방식으로 읽으면 흐름 추적이 단순해짐
- AnalyzingPage 재저장 중복도 자연스럽게 제거됨