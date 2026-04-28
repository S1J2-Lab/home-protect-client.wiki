> 커밋 / 브랜치 / PR / Issue 관련 규칙

## Commit 컨벤션

```bash
chore: Monorepo 구조 및 workspace 설정 (#이슈번호)

- Backend와 Frontend를 위한 Workspace 구성
- 병렬 개발을 위한 concurrently 설치
- 프로젝트 전체에 적용되는 .gitignore 추가
```

### 🔹 Commit Message Rule

- 형식: `type: 작업 요약 (option #이슈번호)`
- 제목은 한 줄로 간결하게 작성
- 본문에는 변경 사항을 bullet point로 정리

### 🔹 Commit Type

- `feat` : 기능 추가
- `fix` : 버그 수정
- `refactor` : 리팩토링
- `chore` : 환경 설정, 빌드, 패키지 관리
- `docs` : 문서
- `test` : 테스트
- `style` : UI 작업

---

## Branch 컨벤션 

```bash
feature/#이슈번호-기능명
bug/#이슈번호-에러명
refactor/#이슈번호-리팩토링명
```

### 🔹 Branch Naming

- type
    - `feature` : 기능 개발
    - `bug` : 버그 수정
    - `refactor` : 리팩토링
    - `chore` : 설정/빌드/환경
    - `docs` : 문서 작업
    - `test` : 테스트 코드
    - `hotfix` : 긴급 수정 (main 바로 수정)
- 형식: `type/#이슈번호-작업 내용`
    - kebab-case
- 규칙
    - 브랜치 생성 전 반드시 Issue 생성
    - 하나의 브랜치 = 하나의 기능
    - PR merge 후 브랜치 삭제

### 🔹 Branch Strategy

- `main` : 배포 브랜치
- `feature/*` : 기능 단위 작업 브랜치

---

## PR 컨벤션

### 🔹 PR 제목

```markdown
[type] 작업 요약 (#이슈번호)
```

- type
    - `feat` : 기능 추가
    - `fix` : 버그 수정
    - `refactor` : 리팩토링
    - `chore` : 환경 설정, 빌드, 패키지 관리
    - `docs` : 문서
    - `test` : 테스트
    - `style` : UI 작업

### 🔹 PR 템플릿

```markdown
> PR 제목 형식: `[type] 작업 요약 (#이슈번호)`

## #️⃣ 관련 이슈

> 연관된 이슈 번호를 적어주세요. 
> 이슈를 함께 종료하려면 `Closes #이슈번호` 형식으로 작성해주세요.

- Closes #이슈번호

<br />

## ⏰ 작업 시간

> 예상과 실제 시간이 다르다면 이유를 간단히 적어주세요.

- 예상 작업 시간 :
- 실제 작업 시간 :

<br />

## 💻 작업 내용

> 이번 작업에서 진행한 내용을 정리해주세요.

<br />

> 필요한 경우 스크린샷이나 캡처 화면을 함께 첨부해주세요.

<br />

## 🪏 작업하면서 고민한 부분

> 작업 중 겪은 문제나 고민, 그리고 그에 대한 해결 과정을 정리해주세요.  
> 관련 트러블슈팅 문서가 있다면 링크로 연결해주세요.

- [트러블 슈팅1](링크)

<br />

## 👀 리뷰 포인트

> 리뷰어가 중점적으로 확인해주길 바라는 부분이 있다면 작성해주세요.

<br />

## 📘 참고 자료

> 작업하면서 참고한 문서, 링크, 자료가 있다면 작성해주세요.
```

- 최대한 작은 작업 단위로 나눠서 PR 작성하기
    - 코드리뷰에 적정 분량은 변경사항 100줄이라고 하나, 맞추기 쉽지 않으니 최대한 분리해 작업해보기

---

## Issue 컨벤션

### 🔹 Issue 제목

```markdown
[type] 작업 요약
```

- type
    - `feat` : 기능 추가
    - `fix` : 버그 수정
    - `refactor` : 리팩토링
    - `chore` : 환경 설정, 빌드, 패키지 관리
    - `docs` : 문서
    - `test` : 테스트

### 🔹 Issue 템플릿

```markdown
## 📄 이슈 설명

> 작업하려는 기능에 대해 간단히 설명해주세요

<br />

## ⏰ 예상 작업 시간

- 예상 작업 시간 : O h

<br />

## ✅ 체크리스트

- [ ] 체크리스트 1
```