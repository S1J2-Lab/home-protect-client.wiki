# CI/CD(GitHub Actions) 선택 근거

## 개요

| 항목 | 내용 |
|------|------|
| 대상 기술 | GitHub Actions |
| 분류 | CI/CD 파이프라인 (프론트엔드 + 백엔드 공통) |
| 결정 시점 | 환경 구성 단계 (2026-04-20 ~ 04-22) |
| 결정자 | 팀 전체 |

---

## 상황 (Context)

여러 명이 동시에 개발하면서 코드 품질을 유지하는 게 어려웠다. PR을 올렸을 때 린트 오류나 빌드 실패가 있는 코드가 main에 머지되면, 다른 팀원의 작업에도 영향을 준다. 수동으로 매번 확인하는 건 실수가 생기기 쉽다.

배포도 마찬가지였다. main에 머지된 후 수동으로 빌드하고 S3에 업로드하고 ECS를 업데이트하는 과정은 반복적인 데다 실수할 여지가 많다. 코드가 머지되면 자동으로 배포까지 이어지는 파이프라인이 필요했다.

---

## 후보

| 후보 | 설명 |
|------|------|
| **GitHub Actions** | GitHub에 내장된 CI/CD 플랫폼 |
| **Jenkins** | 설치형 오픈소스 CI/CD 서버 |

---

## 비교

### Jenkins

플러그인 생태계가 넓고 커스터마이징 자유도가 높다. 복잡한 파이프라인을 직접 제어해야 하는 대규모 엔터프라이즈 환경에 어울린다.

그러나 Jenkins를 쓰려면 별도 서버를 직접 운영해야 하고 초기 설정이 복잡하다. 프로젝트 규모를 고려했을 때 별도 CI 서버를 운영하는 비용보다 빠르게 자동화 체계를 구축하는 것이 더 중요했다.

### GitHub Actions

코드 저장소를 GitHub에서 관리하고 있었다. GitHub Actions는 `.github/workflows/` 파일만 추가하면 별도 서비스 연동 없이 바로 동작한다. PR 생성·브랜치 push·main 머지 같은 GitHub 이벤트를 트리거로 직접 쓸 수 있어서 설정이 직관적이다.

AWS 공식 액션(`aws-actions/configure-aws-credentials`, `aws-actions/amazon-ecs-deploy-task-definition`)도 제공되어 있어 배포 연동이 간단했다. GitHub Secrets에 AWS 자격증명을 저장해 코드에 하드코딩 없이 파이프라인에 주입할 수 있었다. 비공개 저장소도 월 2,000분 무료라 비용 부담이 없었다.

---

## 결정

**GitHub Actions** 채택.

코드 저장소가 이미 GitHub이었기 때문에, CI/CD도 같은 플랫폼에서 관리하는 게 가장 자연스러웠다. Jenkins는 복잡한 대규모 파이프라인에 어울리는 도구라 이 프로젝트 규모에는 맞지 않았다.

### 실제 활용 흐름

```
PR 생성
  → 린트 + 빌드 검사
  → 실패 시 머지 차단
  ↓
main 머지
  → FE: yarn build → S3 업로드 → CloudFront 캐시 무효화
  → BE: Docker 빌드 → ECR 푸시 → ECS 롤링 배포
```

### 구성된 워크플로우

| 워크플로우 | 트리거 | 동작 |
|-----------|--------|------|
| FE PR CI | PR 생성 | ESLint + Prettier + TypeScript 빌드 검사, 실패 시 머지 차단 |
| FE Deploy | main 머지 | `yarn build` → S3 업로드 → CloudFront 캐시 무효화 |
| BE Deploy | main 머지 | Docker 빌드 → ECR 푸시 → ECS Task Definition 업데이트 → 롤링 배포 |

---

## 참고

- [GitHub Actions 공식 문서](https://docs.github.com/en/actions)
- [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials)
- [aws-actions/amazon-ecs-deploy-task-definition](https://github.com/aws-actions/amazon-ecs-deploy-task-definition)
