# 스타일링(Emotion) 선택 근거

## 개요

| 항목 | 내용 |
|------|------|
| 대상 기술 | @emotion/react ^11.14.0, @emotion/styled ^11.14.1 |
| 분류 | 프론트엔드 스타일링 |
| 결정 시점 | 프로젝트 초기 설정 |
| 결정자 | 프론트엔드 팀 |

---

## 상황 (Context)

HomeProtect는 분석 결과를 시각적으로 보여주는 서비스다. 전세가율 위험도, 등기부 이상 여부, 계약서 조항 위험 등을 색상과 태그로 구분해서 화면에 표시한다.

예를 들어 위험도가 '높음'이면 카드 테두리가 빨간색, '보통'이면 노란색, '낮음'이면 초록색으로 바뀐다. 분석 중 상태에서는 각 단계 아이콘이 로딩 → 완료 → 오류로 전환된다. 버튼도 활성화 상태와 비활성화 상태에 따라 색상이 달라진다.

이처럼 **컴포넌트의 상태나 데이터 값에 따라 스타일이 런타임에 바뀌는 UI**가 많았다. 처음부터 이 구조에 맞는 스타일링 방식을 선택해야 했다.

추가로 색상·radius·shadow 같은 디자인 토큰을 `theme.ts` 한 곳에서 관리하고, TypeScript 타입과 함께 컴포넌트에 주입할 수 있는 구조도 필요했다.

---

## 후보

| 후보 | 설명 |
|------|------|
| **Emotion** | CSS-in-JS 라이브러리, styled 패턴과 css prop 모두 지원 |
| **styled-components** | CSS-in-JS의 원조 격 라이브러리, Emotion과 API 유사 |
| **Tailwind CSS** | 유틸리티 클래스 기반 CSS 프레임워크 |
| **CSS Modules** | 파일 단위로 스코프가 격리되는 기본 CSS 방식 |

---

## 비교

### Tailwind CSS

미리 정의된 유틸리티 클래스를 조합해 스타일을 잡는 방식이라 빠르게 레이아웃을 잡을 때는 편리하다.

하지만 위험도 값(`'high' | 'medium' | 'low'`)에 따라 카드 색상을 바꾸는 것처럼, **Props로 동적 스타일을 처리할 때 조건부 클래스 조합이 복잡해진다**. Tailwind는 빌드 타임에 클래스를 분석하는 구조라 런타임 값에 따라 클래스를 동적으로 생성하는 게 권장 방식이 아니다. 디자인 토큰도 `tailwind.config`에서 별도로 관리해야 해서 TypeScript와의 연동이 번거롭다.

### CSS Modules

별도 라이브러리 없이 Vite 기본으로 지원되고 런타임 오버헤드도 없다. 하지만 Props 기반 동적 스타일을 처리하려면 클래스 이름을 조건부로 조합하는 방식에 의존해야 해서 코드가 지저분해진다. TypeScript로 디자인 토큰을 타입 안전하게 주입하기도 어렵다.

### styled-components

CSS-in-JS 방식의 원조로, Emotion과 API가 거의 동일하다. Props 기반 동적 스타일도 자연스럽게 처리된다.

그러나 2025년 3월 공식적으로 maintenance mode로 전환됐다. 새 기능 추가 없이 크리티컬 버그 수정만 이어가는 상태라 새 프로젝트에서 선택하기에는 장기적인 지속 가능성이 불확실했다.

### Emotion

`styled` API를 쓰면 Props로 동적 스타일을 자연스럽게 처리할 수 있다. 위험도 분기나 버튼 variant 처리가 간결하게 표현된다.

```ts
const RiskCard = styled.div<{ level: 'high' | 'medium' | 'low' }>`
  border-color: ${({ level, theme }) => theme.colors.risk[level]};
`;
```

`ThemeProvider`로 `theme.ts`의 토큰을 전역 주입하면 `theme.colors.danger` 같은 자동완성이 지원되고, TypeScript 타입도 그대로 따라온다. 런타임에 스타일을 주입하는 방식이라 CSS Modules 대비 약간의 오버헤드가 있지만, 이 프로젝트 규모에서는 체감할 수준이 아니다.

---

## 결정

**Emotion** 채택.

위험도·상태에 따라 스타일이 자주 바뀌는 UI가 많았고, 그 값들은 런타임에 결정됐다. Tailwind와 CSS Modules는 이 구조에 맞지 않았다. styled-components는 API가 동일하지만 maintenance mode 전환으로 새 프로젝트에 쓰기 부담스러웠다. Emotion은 Props 기반 동적 스타일링과 TypeScript 테마 주입을 모두 자연스럽게 처리할 수 있었다.

실제로 분석 결과 카드, 위험도 태그, 분석 단계 상태 배지 대부분이 Props 기반 동적 스타일로 구현됐다.

---

## 참고

- [Emotion 공식 문서](https://emotion.sh/docs/introduction)
- [Emotion ThemeProvider](https://emotion.sh/docs/theming)
- [styled-components maintenance mode 공식 공지](https://github.com/orgs/styled-components/discussions/5657)
