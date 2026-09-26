# [M3] CI/CD 파이프라인 구성

## 1. 역할 분리

M3는 Frontend 정적 파일과 Backend·AI 이미지를 각각 검증하고, 선택한 버전을 운영 환경에 반영하는 단계다.

| 구성요소 | CI 결과물 | CD 반영 대상 |
| --- | --- | --- |
| Frontend | 테스트 후 Build Artifact 생성 | 선택한 Artifact를 Frontend S3에 반영 |
| Backend | 테스트 후 Commit SHA Tag Image를 ECR에 Push | 선택한 Image로 Backend Container 교체 |
| AI | 테스트 후 `ai-api`·`embedding` Commit SHA Tag Image를 각각 ECR에 Push | 선택한 AI Container 교체 |
| Cloud | Compose·Nginx 설정 검증 | Compose·Nginx 설정을 EC2에 반영 |

GitHub Actions workflow 파일은 각 담당 저장소의 `.github/workflows/`에 둔다. V1은 구성요소별 독립 배포를 기본으로 하므로, 각 레포가 자기 산출물을 배포하는 CD workflow를 가진다.

## 2. 배포 기준

- Image Tag는 Git Commit SHA 앞 7자리를 사용한다.
- 배포 시점에 사람이 각 레포의 Main Commit SHA를 선택해 CD workflow를 수동 실행한다.
- Backend CD는 지정된 SHA Image로 Backend Container를 교체한다. AI CD는 `ai-api`·`embedding` 중 선택한 대상의 SHA Image를 Pull해 해당 Container를 교체한다.
- Secret은 GitHub 저장소나 Compose 파일에 저장하지 않는다.
- CD가 EC2 Parameter Store에서 Secret을 읽어 `/opt/zipsai/.env`를 생성한다.
- Cloud CD는 Compose와 Nginx 설정을 `/opt/zipsai/`에 배포한다.
- Cloud CD는 GitHub Actions OIDC Role로 SSM Run Command를 실행하며, `/opt/zipsai/.env`의 기존 Image SHA는 유지하고 Secret만 Parameter Store 기준으로 갱신한다.
- Backend CD는 외부 Health Check를, AI CD는 Container Health Check를 수행한다.

## 3. Cloud CI

[Cloud CI 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/Cloud-CI)

Cloud CI는 Cloud 저장소의 `compose.yaml`과 `nginx/default.conf`가 배포 가능한 설정인지 확인한다. 애플리케이션 이미지를 Build하거나 AWS에 접속하지 않는다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/cloud-ci.yml` |
| 실행 시점 | `main` 대상 Pull Request, 수동 실행 |
| Compose 검사 | `docker compose config -q` |
| Nginx 검사 | 임시 TLS 인증서로 `nginx -t` 실행 |
| Secret 처리 | 실제 운영 Secret 대신 CI 전용 값 사용 |

Compose 검사는 필수 환경변수 누락과 서비스·네트워크 설정 오류를 확인한다. Nginx 검사는 실제 인증서를 사용하지 않고 임시 인증서를 만들어 설정 문법만 검사한다.

## 4. Cloud CD

[Cloud CD 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/Cloud-CD)

Cloud CD는 Cloud 저장소의 설정 파일을 EC2에 반영하는 수동 배포다. 작업 브랜치를 운영 환경에 배포하지 않도록 `main`에서 실행한 경우에만 동작한다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/cloud-cd.yml` |
| 실행 시점 | `main`에서 수동 실행 |
| AWS 인증 | GitHub Actions OIDC Role |
| EC2 실행 방식 | SSM Run Command |
| 반영 파일 | `/opt/zipsai/compose.yaml`, `/opt/zipsai/nginx/default.conf`, 재시작 횟수 수집 Script·systemd Unit |
| 실행 결과 | Compose 설정 검사, Container 반영, Nginx 재시작, 재시작 횟수 수집 Timer 활성화 |

CD가 EC2에서 Parameter Store의 최신 Secret을 읽어 `/opt/zipsai/.env`를 다시 만든다. 이 파일은 Docker Compose 실행에 필요한 현재 이미지 SHA와 Secret을 함께 담는다.

선택한 Commit에 `monitoring/restart-metrics/`가 있으면 Cloud CD는 아래 파일도 EC2 Host에 설치한다.

- `/usr/local/bin/zipsai-publish-restart-metrics.sh`
- `/etc/systemd/system/zipsai-restart-metrics.service`
- `/etc/systemd/system/zipsai-restart-metrics.timer`

설치 후 `systemctl daemon-reload`와 `systemctl enable --now zipsai-restart-metrics.timer`를 실행한다. Timer는 1분마다 실행되어 Compose Container의 재시작 증가분을 CloudWatch 사용자 지정 지표로 전송한다. 이전 Cloud Commit으로 설정을 되돌릴 때 해당 폴더가 없더라도, 이미 동작 중인 수집기는 제거하지 않아 롤백 과정에서 모니터링이 함께 중단되지 않도록 했다.

- Image SHA는 기존 값을 유지한다. Cloud 설정 배포가 Backend·AI 버전을 임의로 변경하지 않도록 하기 위함이다.
- Secret은 Parameter Store 값을 사용한다.
- `.env` 권한은 `root:root`, `600`으로 설정한다.

Cloud CD가 Compose 설정을 반영할 때 기존 Image SHA를 유지하는 이유는, Nginx 설정 같은 Cloud 변경이 이미 운영 중인 Backend·AI 버전까지 바꾸지 않게 하기 위해서다.

Cloud CD 실행에는 다음 AWS 구성이 필요하다.

- GitHub OIDC 배포 Role: EC2에 SSM Run Command를 보내고 실행 결과를 조회할 권한
- EC2 Role: `/zipsai/prod/` Parameter Store 값을 읽을 권한과 재시작 횟수 지표 전송을 위한 `cloudwatch:PutMetricData` 권한
- GitHub Repository Variable: `AWS_DEPLOY_ROLE_ARN`

## 5. Frontend CI

[Front CI 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/Frontend-CI)

Frontend CI는 React 정적 파일이 정상적으로 Test·Lint·Build 되는지 확인한다. Main에 병합된 Commit은 배포 후보 Artifact도 함께 보관한다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/frontend-ci.yml` |
| Node.js | 22 |
| 의존성 설치 | `npm ci` |
| PR 검증 명령 | `npm test` → `npm run lint` → `npm run build` |
| Main 병합 후 | 최종 main Commit의 `dist/` Build 및 Artifact 생성 |
| Artifact 이름 | `frontend-<commit-sha>` |
| 보관 기간 | 90일 |

`package.json`에는 `"test": "node --test"` 스크립트가 있어야 한다. 테스트 파일은 Frontend 코드에 포함되며, CI는 해당 테스트를 실행할 뿐 새로운 테스트를 만들지 않는다.

같은 Pull Request에 새 Commit이 올라오면 이전 CI는 취소한다. 반면 main 병합 후 Artifact 생성은 취소하지 않아 각 Main Commit SHA Artifact를 보관한다.

## 6. Frontend CD

[Front CD 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/Frontend-CD)

Frontend CD는 운영자가 선택한 Main Commit SHA의 GitHub Actions Artifact를 Production S3에 반영한다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/frontend-cd.yml` |
| 실행 시점 | `main`에서 수동 실행 |
| 입력값 | 배포할 Main Commit SHA |
| Artifact 조회 | `frontend-<commit-sha>` |
| 운영 반영 | `zipsai-prod-frontend` S3 Bucket 동기화 |
| 성공 확인 | `https://zipsai.co.kr/` 응답 확인 |
| 복구 기준 | `/zipsai/prod/deploy/frontend/current-sha`의 이전 정상 SHA |

배포 대상 SHA가 Main의 Commit인지 먼저 확인한다. 선택한 Artifact를 S3에 동기화한 뒤 운영 URL 응답을 확인한다. 확인에 실패하면 Parameter Store에 기록된 이전 정상 SHA Artifact를 다시 S3에 반영한다. 정상 응답을 받은 경우에만 현재 정상 SHA를 갱신한다.

Frontend CD 실행에는 다음 AWS 구성이 필요하다.

- GitHub OIDC 배포 Role: `zipsai-prod-frontend` Bucket의 조회·업로드·삭제 권한과 Frontend 현재 SHA Parameter의 조회·갱신 권한
- GitHub Repository Variable: `AWS_FRONTEND_DEPLOY_ROLE_ARN`

## 7. Backend CI

[Backend CI 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/Backend-CI)

Backend CI는 Spring Boot Application과 실제 배포 Docker Image가 모두 생성 가능한지 확인한다. Main에 병합된 최종 Commit Image만 ECR에 저장한다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/backend-ci.yml` |
| Java | Temurin 25 |
| PR 검증 명령 | `./gradlew test --no-daemon` → `./gradlew bootJar --no-daemon` → Docker Image Build |
| PR 처리 | Test·JAR Build·Docker Image Build 검증 |
| Main 병합 처리 | 최종 main Commit Docker Image Build 후 `zipsai-backend:<commit-sha>`를 ECR에 Push |
| Docker Build Cache | GitHub Actions Cache |

ECR Push는 Main 병합 후 Image를 만드는 Job에만 실행한다. 이 Job에만 AWS OIDC 권한을 부여하고, PR 검증 Job에는 ECR 접근 권한을 주지 않는다. Role ARN은 Backend 저장소의 `AWS_BACKEND_CI_ROLE_ARN` Variable에 등록한다.

## 8. Backend CD

[Backend CD 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/Backend-CD)

Backend CD는 운영자가 선택한 Main Commit SHA Image를 EC2 Backend Container에 반영한다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/backend-cd.yml` |
| 실행 시점 | `main`에서 수동 실행 |
| 입력값 | 배포할 Main Commit SHA |
| 운영 반영 | `/opt/zipsai/.env`의 `BACKEND_IMAGE_TAG` 변경 후 Backend Container만 교체 |
| 성공 확인 | `https://zipsai.co.kr/api/actuator/health` 응답 확인 |
| 복구 기준 | `/zipsai/prod/deploy/backend/current-sha`의 이전 정상 SHA |

Backend Container는 EC2 Role로 ECR에 로그인하고 선택한 SHA Image를 Pull한다. `--no-deps` 옵션으로 Backend Container만 교체하므로, 배포 중 MySQL·AI API·Embedding·Qdrant Container를 함께 건드리지 않는다. 배포 후 외부 Health Check가 실패하면 이전 정상 SHA로 `BACKEND_IMAGE_TAG`를 되돌리고 Backend Container만 다시 실행한다. 정상 응답을 받은 경우에만 현재 정상 SHA를 갱신한다.

Backend CD 실행에는 다음 AWS 구성이 필요하다.

- GitHub OIDC 배포 Role: SSM Run Command 실행·결과 조회 권한과 Backend 현재 SHA Parameter의 조회·갱신 권한
- GitHub Repository Variable: `AWS_BACKEND_CD_ROLE_ARN`

## 9. AI CI

[AI CI 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/AI-CI)

AI CI는 하나의 AI 레포에 함께 있는 `ai/`와 `embedding/`을 각각 검증하고, 변경된 서비스의 Image만 ECR에 저장한다. 두 서비스는 의존성·실행 방식·배포 단위가 다르므로 하나의 Image로 묶지 않는다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/ai-ci.yml` |
| 실행 시점 | `main` 대상 Pull Request, `main` Push |
| 변경 감지 | `ai/**`와 `embedding/**` 경로를 각각 감지 |
| AI API 검증 | `uv sync --frozen --all-groups` → `uv run pytest` → Docker Image Build |
| Embedding 검증 | `uv sync --frozen --all-groups` → `uv run pytest` → Docker Image Build |
| Main 병합 처리 | 변경된 서비스만 ECR에 `<commit-sha-앞-7자리>` Tag로 Push |
| ECR Repository | `zipsai-ai-api`, `zipsai-embedding` |
| Docker Build Cache | GitHub Actions Buildx Cache를 서비스별 Scope로 분리 |

PR에서는 실제 AWS에 Image를 Push하지 않고 Test와 Docker Build까지만 수행한다. Main에 병합된 경우에만 AWS OIDC Role을 사용해 ECR에 Push한다.

Dockerfile 내부에서는 의존성 파일을 애플리케이션 코드보다 먼저 복사해 Docker 레이어 재사용이 가능하게 한다. 또한 GitHub-hosted Runner는 실행마다 새 환경이므로, `type=gha` Buildx Cache를 사용해 이전 실행의 Docker 레이어를 복원한다. AI API와 Embedding은 서로 다른 Image이므로 캐시도 각각 분리한다.

ECR Repository의 Tag 변경 가능성은 `Immutable`로 설정한다. 같은 Commit SHA는 같은 Image를 가리켜야 하므로, 재실행 시 동일 Tag Image가 이미 있으면 Push를 건너뛴다.

AI CI 실행에는 다음 AWS 구성이 필요하다.

- GitHub OIDC CI Role: `zipsai-ai-api`, `zipsai-embedding` ECR Repository의 Image 조회·Push 권한
- GitHub Repository Variable: `AWS_AI_CI_ROLE_ARN`

## 10. AI CD

[AI CD 파일](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/AI-CD)

AI CD는 운영자가 선택한 AI API 또는 Embedding의 Main Commit SHA Image를 EC2에 반영한다. 최초 배포에서는 두 Container가 모두 필요하므로 두 SHA를 함께 입력하며, 이후에는 변경하려는 서비스의 SHA만 입력할 수 있다.

| 항목 | 구성 |
| --- | --- |
| Workflow 파일 | `.github/workflows/ai-cd.yml` |
| 실행 시점 | `main`에서 수동 실행 |
| 입력값 | AI API 및 Embedding의 배포할 Main Commit SHA 앞 7자리 |
| 운영 반영 | `/opt/zipsai/.env`의 `AI_API_IMAGE_TAG`, `EMBEDDING_IMAGE_TAG` 갱신 |
| 최초 배포 | AI API·Embedding SHA를 모두 입력 후 Qdrant·Embedding·AI API 실행 |
| 이후 배포 | 입력한 서비스 Image만 Pull하고 해당 Container만 교체 |
| 성공 확인 | 대상 Container의 Docker Health Check가 `healthy`인지 확인 |

CD는 입력한 짧은 SHA가 실제 `main`의 Commit인지 먼저 검증한다. 이후 GitHub Actions는 SSM Run Command로 배포 명령만 EC2에 전달한다. ECR 로그인과 Docker Compose 실행은 EC2 내부에서 수행하며, Image Tag를 바꾼 대상 Container만 `--no-deps`로 교체한다. 따라서 AI API를 배포할 때 Embedding·Qdrant를 불필요하게 재시작하지 않는다.

AI CD 실행에는 다음 AWS 구성이 필요하다.

- GitHub OIDC CD Role: 지정 EC2에 SSM Run Command 전송 및 실행 결과 조회 권한
- EC2 Role: AI ECR Repository Image Pull을 위한 ECR 인증 권한
- GitHub Repository Variable: `AWS_AI_CD_ROLE_ARN`

## 11. GitHub 레포별 AWS 권한 구성

GitHub Actions는 장기 Access Key 대신 GitHub OIDC를 통해 실행 시점에만 IAM Role을 맡는다. 각 Role의 신뢰 관계는 해당 GitHub 레포의 `main` 브랜치로 제한했다.

| 레포 | 역할 | IAM Role | 허용 작업 | GitHub Actions Variable |
| --- | --- | --- | --- | --- |
| Cloud | Cloud 설정 배포 | `zipsai-prod-cloud-repo-role` | 지정 EC2에 SSM Run Command 전송, 실행 결과 조회 | `AWS_DEPLOY_ROLE_ARN` |
| Frontend | Frontend CD | `zipsai-prod-frontend-repo-role` | `zipsai-prod-frontend` Bucket 파일 조회·업로드·삭제, Frontend 정상 SHA 조회·기록 | `AWS_FRONTEND_DEPLOY_ROLE_ARN` |
| Backend | Backend CI | `zipsai-prod-backend-ci-repo-role` | `zipsai-backend` ECR Repository에 Commit SHA Image Push | `AWS_BACKEND_CI_ROLE_ARN` |
| Backend | Backend CD | `zipsai-prod-backend-cd-repo-role` | 지정 EC2에 SSM Run Command 전송·결과 조회, Backend 정상 SHA 조회·기록 | `AWS_BACKEND_CD_ROLE_ARN` |
| AI | AI CI | `zipsai-prod-ai-ci-role` | `zipsai-ai-api`, `zipsai-embedding` ECR Repository에 Commit SHA Image 조회·Push | `AWS_AI_CI_ROLE_ARN` |
| AI | AI CD | `zipsai-prod-ai-cd-role` | 지정 EC2에 SSM Run Command 전송, 실행 결과 조회 | `AWS_AI_CD_ROLE_ARN` |

Frontend CI와 Cloud CI는 AWS 리소스에 접근하지 않으므로 IAM Role이 필요 없다. CI Role에는 ECR 권한만, CD Role에는 SSM 권한만 부여해 각 Workflow가 필요한 작업만 수행하게 한다.
