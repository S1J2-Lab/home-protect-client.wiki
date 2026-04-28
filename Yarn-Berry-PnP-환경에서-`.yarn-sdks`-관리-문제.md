## 🔍  상황

2인 팀(Mac/Windows 혼용)으로 Yarn Berry PnP 환경에서 개발 중이었다.  
초기에 `.yarn/sdks`를 git에 포함시켜 올렸으나,  
Windows 팀원이 `yarn dlx @yarnpkg/sdks vscode`를 실행할 때마다  
`.yarn/sdks`와 `.vscode/settings.json`이 계속 바뀌는 문제가 생겼다.

---

## 🤔  원인 분석

### 1. 왜 팀원이 `dlx` 명령어를 치면 파일이 계속 바뀌는가?

처음엔 이런 의문이 들었다.

> "SDK는 git에 올려놨으니 팀원도 나랑 똑같은 파일을 받았을 텐데,  
팀원이 `dlx`를 치면 왜 prettier SDK가 새로 생기고 settings.json도 바뀌는 거지?  
나는 처음에 쳤을 때 prettier가 안 생겼는데?"
> 

원인은 두 가지였다.

**첫째**, `yarn dlx @yarnpkg/sdks vscode`는 실행할 때마다 SDK를 **재생성**한다.  
이미 있어도 덮어쓴다.  
SDK는 git에서 받으면 그대로 쓰면 되고, 각자 다시 실행할 필요가 없다.  
팀원이 이 명령어를 반복 실행해서 파일이 계속 바뀐 것이다.  

**둘째**, 내가 처음 `dlx`를 실행했을 때와 팀원이 실행했을 때의 **프로젝트 상태가 달랐다**.  
`@yarnpkg/sdks`는 실행 시점에 `devDependencies`에 설치된 패키지를 기준으로 SDK를 생성한다.  
내가 처음 실행했던 시점에는 `prettier`가 `devDependencies`에 없었고,  
이후 prettier가 추가된 다음 팀원이 실행했으니 prettier SDK까지 생긴 것이다.

즉, "나는 안 생겼는데 팀원은 생긴다"는 건 도구가 달라서가 아니라 **실행 시점의 프로젝트 상태가 달랐기 때문**이었다.

---

### 2. prettier SDK가 없어도 VSCode에서 prettier가 동작하는 이유는?

`esbenp.prettier-vscode` 익스텐션이 자체적으로 Yarn PnP를 지원한다.  
`.pnp.cjs`를 직접 읽어서 패키지 위치를 파악할 수 있기 때문에 SDK 없이도 동작한다.

---

### 3. 그런데 eslint, typescript SDK를 지우면 동작하지 않는 이유는?

VSCode가 패키지를 사용하는 방식이 다르기 때문이다.

| 도구 | 실행 방식 | SDK 필요 여부 |
| --- | --- | --- |
| prettier | 익스텐션이 라이브러리로 import, 자체 PnP 지원 | 선택사항 |
| eslint | VSCode가 별도 Node.js 프로세스로 실행 | 필수 |
| typescript | VSCode가 tsserver를 직접 실행 | 필수 |

eslint 데몬과 tsserver는 `yarn` 밖에서 VSCode가 직접 띄우는 별도 프로세스다.  
이 프로세스들은 PnP를 모르기 때문에 SDK가 없으면 패키지를 찾지 못한다.

---

### 4. react-dom, zustand 같은 패키지는 왜 SDK가 없는가?

SDK가 필요한 건 오직 **VSCode가 직접 프로세스를 띄우는 것들**뿐이다.  
react-dom, zustand 등은 `yarn dev`, `yarn build` 같은 명령어로 실행되는데,  
`yarn`이 실행할 때 PnP 환경을 자동으로 세팅해준다.

```
yarn으로 실행  →  yarn이 PnP 자동 주입  →  SDK 불필요
VSCode가 직접 실행  →  PnP를 모름  →  SDK 필요
```

---

## ✅  결론 및 결정

- `.yarn/sdks`는 OS(Windows/Mac) 무관하게 내용이 동일하므로 git에 포함시켜 공유한다.
- 팀원 각자가 `yarn dlx @yarnpkg/sdks vscode`를 실행할 필요 없다.  
git에서 받으면 그대로 쓰면 된다.
- `.vscode/settings.json`도 OS 무관하게 동일하게 유지한다.
- prettier SDK(`.yarn/sdks/prettier/`)는 2인 팀이고  
둘 다 `esbenp.prettier-vscode` 익스텐션이 PnP를 자체 지원하는 버전이므로 제거한다.
- eslint, typescript SDK는 VSCode 동작에 필수이므로 유지한다.

---

## 🧪  검증: `.yarn/sdks` diff 원인 확인

원인을 파악한 후, 이해가 맞는지 검증하기 위해 기존 git 상태와 diff가 없도록 직접 맞춰봤다.

### **Step 1. `dlx` 실행**

```bash
yarn dlx @yarnpkg/sdks vscode
```

실행하면 다음 세 가지가 자동으로 바뀐다.

- `.vscode/settings.json`  
→ 구버전 ts 설정(`js/ts.tsdk.path`, `js/ts.tsdk.promptToUseWorkspaceVersion`)이 중복으로 추가됨
- `.yarn/sdks/prettier/`  
→ prettier가 `devDependencies`에 있어서 SDK 폴더 새로 생성됨
- `.yarn/sdks/eslint/`, `.yarn/sdks/typescript/`  
→ 기본 prettier 포맷으로 덮어씌워짐

### **Step 2. `settings.json` 복구**

추가된 구버전 설정 2줄은 기존 `typescript.tsdk`, `typescript.enablePromptUseWorkspaceTsdk`와   
동일한 역할이라 중복이다.  
원래 git 상태와 똑같이 2줄 제거.

**Step 3. prettier SDK 폴더 제거**

```bash
rm -rf .yarn/sdks/prettier
```

2인 팀이고 둘 다 `esbenp.prettier-vscode` 익스텐션이 PnP를 자체 지원하므로 SDK 불필요. 제거.

### **Step 4. 남은 diff 확인**

`.yarn/sdks/eslint/`, `.yarn/sdks/typescript/` 파일들이 아직 git과 diff가 있었다.  
원인은 다음과 같다.

- 초기에 전체 파일을 프로젝트 prettier 설정으로 포맷팅해서 git에 올렸음
- 이후 `.prettierignore`에 `.yarn`을 추가해서 앞으로는 포맷팅 제외
- `dlx`로 SDK 파일들이 덮어씌워지면서 기본 prettier 포맷 상태가 됨  
→ git에 올라간 포맷과 달라서 diff 발생

### **Step 5. 포맷팅으로 diff 제거 검증**

`.prettierignore`에서 `.yarn` 항목을 잠시 해제 후 포맷팅 실행:

```bash
yarn prettier --write .
```

SDK 파일들이 프로젝트 prettier 설정으로 다시 포맷팅되면서 git과 diff가 사라졌다.  
원인 파악이 맞았음을 확인.

> 📍**참고**  
이때 Source Control에 파일들이 M(Modified)으로 표시됐지만, diff를 열어보면 실제 내용 변경은 없었다.  
포맷팅 과정에서 파일을 덮어썼기 때문에 **파일 수정 시간(mtime)이 바뀌어** git이 변경으로 감지한 것이다.

### **Step 6. `.prettierignore` 복구**

```
.yarn
```

다시 추가. git 상태와 완전히 동일해졌다.

---

## 🏁 최종 결론

원인 파악이 정확했음을 직접 재현을 통해 확인했다.  
`dlx`로 덮어씌워진 SDK 파일들의 포맷 차이가 diff의 원인이었고,  
프로젝트 prettier 설정으로 다시 포맷팅하면 diff가 사라진다는 것을 검증했다.