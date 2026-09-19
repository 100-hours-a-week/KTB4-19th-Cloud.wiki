# [M3] CI/CD 파이프라인 구성

Frontend 정적 파일, Backend Docker Image, Cloud 설정을 각각 검증하고 선택한 버전을 운영 환경에 반영하는 CI/CD 구성을 정리한다.

## 1. 역할 분리

구성요소별로 산출물과 배포 대상이 다르므로, 각 레포가 자신의 산출물을 검증하고 독립적으로 배포한다.

| 구성요소 | CI 결과물 | CD 반영 대상 |
| --- | --- | --- |
| Frontend | Test·Lint·Build 후 `dist/` Artifact 생성 | 선택한 Artifact를 Frontend S3에 반영 |
| Backend | Test 후 Commit SHA Tag Docker Image를 ECR에 Push | 선택한 Image로 Backend Container 교체 |
| Cloud | Compose·Nginx 설정 검증 | Compose·Nginx 설정을 EC2에 반영 |
| AI | AI 레포 확정 후 CI/CD 추가 예정 | AI API·Embedding Container 별도 배포 예정 |

GitHub Actions Workflow 파일은 각 담당 레포의 `.github/workflows/`에 둔다.

## 2. 배포 기준

- Pull Request에서는 코드·설정 검증만 수행한다.
- Main 병합 후에는 최종 Commit의 배포 Artifact 또는 ECR Image를 생성한다.
- Image Tag는 Git Commit SHA를 사용한다.
- CD는 운영자가 Main Commit SHA를 선택해 수동 실행한다.
- Secret은 GitHub 저장소·Compose 파일·Docker Image에 저장하지 않는다.
- CD가 EC2에서 Parameter Store 값을 읽어 `/opt/zipsai/.env`를 생성한다.
- 배포 후 운영 URL Health Check가 실패하면 이전 정상 SHA로 복구한다.

## 3. Cloud CI/CD

### 3.1. Cloud CI

[Cloud CI 원본](Cloud-CI)

Cloud CI는 Cloud 레포의 `compose.yaml`과 `nginx/default.conf`가 배포 가능한 설정인지 검사한다. AWS에 접속하거나 실제 운영 Secret을 사용하지 않는다.

| 항목 | 구성 |
| --- | --- |
| 실행 시점 | `main` 대상 Pull Request, 수동 실행 |
| Compose 검사 | `docker compose config -q` |
| Nginx 검사 | 임시 TLS 인증서로 `nginx -t` 실행 |
| Secret 처리 | CI 전용 환경변수 사용 |

Compose 검사는 필수 환경변수·Service·Network 설정 오류를 확인한다. Nginx 검사는 실제 인증서를 사용하지 않고 임시 인증서를 생성해 문법만 확인한다.

### 3.2. Cloud CD

[Cloud CD 원본](Cloud-CD)

Cloud CD는 Compose와 Nginx 설정 파일을 EC2에 반영하는 수동 배포다.

| 항목 | 구성 |
| --- | --- |
| 실행 시점 | `main`에서 수동 실행 |
| AWS 인증 | GitHub Actions OIDC Role |
| EC2 실행 방식 | SSM Run Command |
| 반영 파일 | `/opt/zipsai/compose.yaml`, `/opt/zipsai/nginx/default.conf` |
| 실행 결과 | Compose 설정 검사, Container 반영, Nginx 재시작 |

Cloud CD는 Parameter Store의 최신 Secret을 읽어 `/opt/zipsai/.env`를 다시 생성한다. 이때 기존 Image SHA는 유지하므로, Nginx나 Compose 설정 변경이 Backend·AI Container 버전을 임의로 바꾸지 않는다.

## 4. Frontend CI/CD

### 4.1. Frontend CI

[Frontend CI 원본](Frontend-CI)

Frontend CI는 Pull Request에서 React 정적 파일이 Test·Lint·Build 가능한지 확인한다. Main 병합 후에는 배포 후보 Artifact를 생성한다.

| 항목 | 구성 |
| --- | --- |
| Node.js | 22 |
| 의존성 설치 | `npm ci` |
| PR 검증 | `npm run lint` → `npm test` → `npm run build` |
| Main 병합 후 | 최종 `dist/` Build 및 Artifact 생성 |
| Artifact 이름 | `frontend-<commit-sha>` |
| 보관 기간 | 90일 |

같은 Pull Request에 새 Commit이 올라오면 이전 검증 Job은 취소한다. Main 병합 후 Artifact 생성은 각 Commit SHA를 보관해야 하므로 취소하지 않는다.

### 4.2. Frontend CD

[Frontend CD 원본](Frontend-CD)

Frontend CD는 운영자가 선택한 Main Commit SHA의 Artifact를 S3에 배포한다.

| 항목 | 구성 |
| --- | --- |
| 실행 시점 | `main`에서 수동 실행 |
| 입력값 | 배포할 Main Commit SHA |
| 운영 반영 | `zipsai-prod-frontend` S3 Bucket 동기화 |
| 성공 확인 | `https://zipsai.co.kr/` 응답 확인 |
| 복구 기준 | `/zipsai/prod/deploy/frontend/current-sha` |

배포 대상 SHA가 Main의 Commit인지 먼저 검증한다. S3 동기화와 운영 URL 확인이 모두 성공한 경우에만 현재 정상 SHA를 기록한다. 실패하면 이전 정상 SHA Artifact를 다시 S3에 반영한다.

## 5. Backend CI/CD

### 5.1. Backend CI

[Backend CI 원본](Backend-CI)

Backend CI는 Pull Request에서 Spring Boot Application과 Docker Image가 정상적으로 생성되는지 확인한다. Main 병합 후 최종 Commit Image만 ECR에 Push한다.

| 항목 | 구성 |
| --- | --- |
| Java | Temurin 25 |
| PR 검증 | Gradle Test·JAR Build·Docker Image Build |
| Main 병합 후 | `zipsai-backend:<commit-sha>` ECR Push |
| Docker Build Cache | GitHub Actions Cache |

PR 검증 Job에는 AWS 권한을 주지 않는다. Main에서 ECR Push를 수행하는 Job에만 GitHub OIDC 권한을 부여한다.

### 5.2. Backend CD

[Backend CD 원본](Backend-CD)

Backend CD는 운영자가 선택한 Main Commit SHA Image를 EC2의 Backend Container에 반영한다.

| 항목 | 구성 |
| --- | --- |
| 실행 시점 | `main`에서 수동 실행 |
| 입력값 | 배포할 Main Commit SHA |
| 운영 반영 | `BACKEND_IMAGE_TAG` 변경 후 Backend Container만 교체 |
| 성공 확인 | `https://zipsai.co.kr/api/actuator/health` |
| 복구 기준 | `/zipsai/prod/deploy/backend/current-sha` |

EC2는 자체 IAM Role로 ECR에 로그인하고 선택한 SHA Image를 Pull한다. `--no-deps` 옵션으로 Backend Container만 교체하므로 MySQL·AI API·Embedding·Qdrant Container에는 영향을 주지 않는다.

## 6. GitHub 레포별 AWS 권한 구성

GitHub Actions는 장기 Access Key 대신 GitHub OIDC를 통해 실행 중에만 IAM Role을 맡는다. 모든 Role의 신뢰 관계는 해당 레포의 `main` 브랜치로 제한한다.

| 레포 | 역할 | IAM Role | 허용 작업 | GitHub Actions Variable |
| --- | --- | --- | --- | --- |
| Cloud | Cloud 설정 배포 | `zipsai-prod-cloud-repo-role` | EC2 SSM Run Command 전송·결과 조회 | `AWS_DEPLOY_ROLE_ARN` |
| Frontend | Frontend CD | `zipsai-prod-frontend-repo-role` | Frontend S3 파일 관리, 정상 SHA 조회·기록 | `AWS_FRONTEND_DEPLOY_ROLE_ARN` |
| Backend | Backend CI | `zipsai-prod-backend-ci-repo-role` | Backend ECR Image Push | `AWS_BACKEND_CI_ROLE_ARN` |
| Backend | Backend CD | `zipsai-prod-backend-cd-repo-role` | EC2 SSM 배포, 정상 SHA 조회·기록 | `AWS_BACKEND_CD_ROLE_ARN` |

Cloud CI와 Frontend CI는 AWS 리소스에 접근하지 않으므로 IAM Role이 필요 없다.

EC2에는 GitHub Actions Role과 별도로 `zipsai-prod-ec2-role`이 연결되어 있다. 이 역할은 Parameter Store Secret 조회와 ECR Image Pull을 담당한다.