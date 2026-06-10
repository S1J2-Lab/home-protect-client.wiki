# 패키지 매니저(Yarn Berry) 선택 근거

## 개요

| 항목 | 내용 |
|------|------|
| 대상 기술 | Yarn Berry (PnP) 4.13.0 |
| 분류 | 프론트엔드 패키지 매니저 |
| 결정 시점 | 프로젝트 초기 설정 |
| 결정자 | 프론트엔드 팀 |

---

## 상황 (Context)

팀원이 2명이었지만 각자 개발 환경이 달랐다. macOS, Windows를 섞어 쓰고 있었고, 환경 차이로 인한 문제를 줄이는 것이 패키지 매니저 선택의 가장 중요한 기준이었다.

여러 명이 동시에 개발하는 프로젝트에서 자주 겪는 문제가 있다. "내 로컬에서는 되는데 다른 사람 환경에서는 안 된다"는 상황이다.

원인 중 하나가 **유령 의존성(phantom dependency)** 이다. npm이나 구버전 yarn은 `node_modules` 중첩 구조상 `package.json`에 직접 선언하지 않은 패키지도 우연히 `import`할 수 있다. 이 패키지가 다른 팀원 환경에서는 다른 버전으로 설치되면 동작이 달라진다.

팀 전원이 동일한 의존성 환경에서 개발하고, 선언하지 않은 패키지를 실수로 쓰는 일을 구조적으로 막고 싶었다.

---

## 후보

| 후보 | 설명 |
|------|------|
| **npm** | Node.js 기본 패키지 매니저, 가장 범용적 |
| **Yarn Berry (PnP)** | Yarn v2 이상, Plug'n'Play 방식으로 `node_modules` 없이 동작 |
| **pnpm** | 하드링크 기반 공유 스토어로 디스크 절약, 엄격한 의존성 격리 |

---

## 비교

### npm

**장점**
- Node.js에 기본 내장, 별도 설치 불필요
- 생태계 호환성 최고 수준

**단점**
- `node_modules` 중첩 구조로 유령 의존성 문제가 발생할 수 있음
- 팀원마다 설치 버전이 달라질 수 있어 환경 불일치 가능

### pnpm

**장점**
- 글로벌 스토어 하드링크로 디스크 사용량 절감
- 엄격한 의존성 격리로 유령 의존성 차단

**단점**
- 일부 패키지가 hoist를 전제로 작성되어 있어 호환성 이슈 발생 가능
- 팀 내 사용 경험 없어 트러블슈팅 비용 예측 어려움

### Yarn Berry (PnP)

**장점**
- `node_modules` 폴더 없이 `.yarn/cache`의 zip 파일로 의존성 관리 → 설치 속도 대폭 단축
- PnP가 유령 의존성을 원천 차단 — `package.json`에 선언된 패키지만 `import` 가능
- `packageManager` 필드로 팀 전원이 동일한 버전 강제 가능
- `.yarn/cache`를 git에 커밋하는 Zero-Install 기능으로 CI에서 `yarn install` 없이 즉시 실행 가능 (기능 자체는 지원하나 본 프로젝트에서는 미활용 — 아래 비고 참고)

**단점**
- PnP 미지원 패키지는 `nodeLinker: node-modules` 폴백 또는 `pnpMode: loose` 설정 필요
- IDE(VSCode)에서 타입 추론을 위해 SDK 설정(`yarn dlx @yarnpkg/sdks vscode`) 별도 필요

---

## 결정

**Yarn Berry (PnP)** 채택.

여러 명이 개발하는 환경에서 의존성 불일치를 구조적으로 막는 게 핵심이었다. Yarn Berry의 PnP는 `package.json`에 선언되지 않은 패키지를 `import`하는 순간 바로 오류를 낸다. 유령 의존성으로 인한 "내 환경에서만 되는" 문제를 원천 차단할 수 있었다. `packageManager` 필드로 팀 전원이 동일한 Yarn 버전을 쓰도록 강제한 것도 환경 일관성에 도움이 됐다. 프로젝트에서 사용하는 스택(Vite, React, Emotion, Vitest) 모두 PnP를 정상 지원해 호환성 문제는 없었다.

> **비고 — Zero-Install 미활용**
>
> Yarn Berry는 `.yarn/cache`를 git에 커밋해두면 `yarn install` 없이 바로 실행할 수 있는 Zero-Install 기능을 제공한다.
> 그러나 우리 팀은 macOS·Windows·Linux를 섞어 쓰고 있었다. `esbuild`나 `@rollup/rollup-*` 같은 패키지는 OS마다 다른 네이티브 바이너리를 사용하기 때문에, 한 OS에서 커밋한 캐시를 다른 OS에서 쓰면 오류가 난다. 이를 해결하려면 `.yarnrc.yml`에 지원할 OS 목록을 일일이 적어줘야 하는데, 공모전 일정상 이 설정을 관리할 여유가 없었다. 결국 Zero-Install은 쓰지 않고, CI와 로컬 모두 `yarn install`을 매번 실행하는 방식으로 유지했다.

---

## 참고

- [Yarn Berry 공식 문서](https://yarnpkg.com)
- [Yarn PnP 소개](https://yarnpkg.com/features/pnp)
