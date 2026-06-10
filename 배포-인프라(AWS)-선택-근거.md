# 배포 인프라(AWS) 선택 근거

## 개요

| 항목 | 내용 |
|------|------|
| 대상 기술 | AWS S3, CloudFront, ECS, ECR, EC2, CloudWatch |
| 분류 | 인프라 / 배포 (프론트엔드 + 백엔드 공통) |
| 결정 시점 | 환경 구성 단계 |
| 결정자 | 팀 전체 |

---

## 상황 (Context)

HomeProtect는 사용자가 주소·계약 정보·임대차 서류를 업로드하면, 서버에서 AI 분석을 수행하고 결과를 실시간으로 전달하는 웹 서비스다. 프론트엔드(React SPA)와 백엔드(Spring Boot 컨테이너)가 분리된 구조로, 각각 독립적으로 배포되어야 했다.

배포 환경을 구성할 때 필요한 것들을 정리했다.

- **프론트엔드 배포**: React 빌드 결과물을 정적 파일로 서빙
- **백엔드 배포**: Spring Boot 컨테이너를 안정적으로 운영
- **HTTPS**: 커스텀 도메인과 SSL 인증서 적용
- **자동 배포**: main 브랜치 머지 시 자동으로 배포
- **로그 확인**: 배포 후 서버 로그를 실시간으로 확인

공모전 일정 안에 배포 환경을 안정적으로 구축하는 것이 중요했다. 코드 저장소로 GitHub Organization 레포지토리를 쓰고 있었고, CI/CD는 GitHub Actions로 연결할 예정이었다.

---

## 후보

| 후보 | 설명 |
|------|------|
| **AWS** | S3+CloudFront(FE) + ECS+ECR(BE) 조합 |
| **Vercel + AWS** | FE는 Vercel, BE는 AWS로 분리 운영 |

---

## 비교

### Vercel + AWS

Vercel은 프론트엔드 배포에 특화된 플랫폼으로, git push 한 번이면 CDN 배포까지 자동으로 이뤄진다. 설정이 간단하고 미리보기 URL 같은 편의 기능도 좋다.

그러나 이 프로젝트는 GitHub Organization 레포지토리를 사용하고 있었다. **Vercel 무료 플랜은 개인 레포지토리에만 적용되고, Organization 레포지토리는 유료 플랜 대상이다.** 비용 문제로 선택지에서 제외됐다.

프론트엔드만 Vercel, 백엔드는 AWS로 분리하면 플랫폼을 두 곳에서 관리해야 하는 부담도 있다.

### AWS

필요한 것들(정적 호스팅, 컨테이너 운영, HTTPS, 자동 배포, 로그 확인)을 하나의 플랫폼 안에서 모두 해결할 수 있었다. 레퍼런스와 커뮤니티가 풍부해서 막히는 부분이 생겼을 때 해결하기 쉬웠다.

프론트엔드는 S3 정적 호스팅 + CloudFront CDN 조합으로, 백엔드는 ECS(EC2 모드)로 Spring Boot 컨테이너를 운영한다. GitHub Actions의 AWS 공식 액션으로 CI/CD 연동도 자연스럽게 이어진다.

---

## 결정

**AWS** 채택. 서울 리전(ap-northeast-2) 배포.

Vercel은 Organization 레포지토리 무료 대상이 아니었고, 프론트와 백엔드를 한 플랫폼에서 일관되게 관리하는 게 더 낫다고 판단했다. 팀 내 AWS 경험이 있었고, 공모전 일정 안에 배포 환경을 안정적으로 구축하는 것이 중요했기 때문에, 익숙한 플랫폼에서 빠르게 구성하는 선택을 하려고 했다.

### 역할 분담

| AWS 서비스 | 역할 |
|-----------|------|
| S3 | React 빌드 산출물 정적 파일 호스팅 |
| CloudFront | 전 세계 CDN 배포, HTTPS 종료, 캐시 무효화 |
| ECR | Docker 이미지 레지스트리 (커밋 SHA + latest 태그) |
| ECS (EC2 모드) | Spring Boot 컨테이너 오케스트레이션, 롤링 배포 |
| EC2 | ECS 태스크 실행 호스트 (메모리 768MB 할당) |
| CloudWatch | 백엔드 컨테이너 로그 수집·모니터링 |

---

## 참고

- [AWS S3 정적 웹 호스팅 공식 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [AWS CloudFront 공식 문서](https://docs.aws.amazon.com/cloudfront/)
- [AWS ECS 공식 문서](https://docs.aws.amazon.com/ecs/)
- [AWS ECR 공식 문서](https://docs.aws.amazon.com/ecr/)
