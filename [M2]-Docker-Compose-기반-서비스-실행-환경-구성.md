# [M2] Docker Compose 기반 서비스 실행 환경 구성

Nginx, Backend, AI FastAPI, Embedding, MySQL, Qdrant를 하나의 Docker Compose 환경에서 실행하기 위한 구성을 정리한다.

- [Docker Compose](Docker-Compose)
- [Nginx 설정](Nginx-설정)

## 1. 공통 Service 구성

### 1.1. 공통 Image 구성

| Service | Image | 역할 |
| --- | --- | --- |
| `nginx` | `nginx:1.30.4-alpine` | 외부 요청 수신, HTTPS 처리, Backend 전달 및 S3 Frontend Proxy |
| `mysql` | `mysql:8.4.11` | 서비스 데이터 저장 |
| `qdrant` | `qdrant/qdrant:v1.19.1` | 문서 Embedding Vector 저장·검색 |

Nginx는 요청 전달과 HTTPS 처리만 필요하므로 Alpine 기반 Image를 사용한다. MySQL과 Qdrant는 개발·운영 환경에서 같은 버전으로 실행한다.

### 1.2. Port 구성

외부 요청은 Nginx만 받는다. Backend, AI FastAPI, Embedding, MySQL, Qdrant는 EC2 Host Port를 공개하지 않고 Container 간 통신으로만 접근한다.

| Service | 설정 | 의미 |
| --- | --- | --- |
| Nginx | `ports: 80:80, 443:443` | EC2의 80·443 Port를 Nginx Container에 연결 |
| Backend | `expose: 8080` | 내부 API Port |
| AI FastAPI | `expose: 8000` | 내부 AI API Port |
| Embedding | `expose: 8000` | 내부 Embedding API Port |
| MySQL | `expose: 3306` | 내부 DB Port |
| Qdrant | `expose: 6333` | 내부 REST API Port |

### 1.3. Nginx 설정과 인증서 연결

Nginx 설정은 Compose에 직접 작성하지 않고 `nginx/default.conf` 파일로 분리한다. Compose는 이 파일을 Nginx Container의 설정 경로에 읽기 전용으로 연결한다.

```yaml
- ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
```

인증서는 EC2 호스트의 `/etc/letsencrypt`에 저장한다. Nginx Container는 해당 경로를 읽기 전용으로 연결해 HTTPS를 처리한다.

| 구성 | 역할 | 실행 방식 |
| --- | --- | --- |
| `nginx` | HTTP·HTTPS 요청 처리 | 항상 실행 |
| EC2 호스트 Certbot | 최초 인증서 발급·자동 갱신 | 호스트에서 실행 |
| `/etc/letsencrypt` | 인증서·개인 키 보관 | Nginx가 읽기 전용으로 연결 |

HTTP 요청과 `www.zipsai.co.kr` 요청은 `https://zipsai.co.kr`로 전환한다. `/api/` 요청은 Backend Container로 전달하고, 그 외 요청은 S3 Frontend Bucket으로 전달한다.

## 2. 애플리케이션 Service 구성

Backend, AI FastAPI, Embedding은 CI가 생성한 ECR Image를 사용한다. 세 서비스 모두 EC2 외부에 Port를 공개하지 않는다.

### 2.1. Image 버전 지정

Compose에는 ECR Registry와 Repository 주소를 고정하고, CD가 배포할 Main Commit SHA만 환경변수로 전달한다.

| Service | Image Tag 환경변수 | 내부 Port |
| --- | --- | --- |
| Backend | `BACKEND_IMAGE_TAG` | `8080` |
| AI API | `AI_API_IMAGE_TAG` | `8000` |
| Embedding | `EMBEDDING_IMAGE_TAG` | `8000` |

```yaml
image: 929368845727.dkr.ecr.ap-northeast-2.amazonaws.com/zipsai-backend:${BACKEND_IMAGE_TAG:?배포할 Backend SHA를 지정해야 합니다}
```

Image SHA가 없으면 Compose가 오류를 내도록 하여, 버전이 지정되지 않은 Container 실행을 막는다.

### 2.2. 서비스 연결 기준

| Service | 내부 연결 주소 | Health Endpoint |
| --- | --- | --- |
| Backend | `AI_API_URL=http://ai-api:8000` | `GET /actuator/health` |
| AI FastAPI | `EMBEDDING_API_URL=http://embedding:8000` | `GET /health` |
| Embedding | `QDRANT_URL=http://qdrant:6333` | `GET /health` |

실행 명령은 각 Dockerfile에서 관리하며 Compose에서는 덮어쓰지 않는다.

- [Backend Dockerfile](Backend-Dockerfile)
- [AI API Dockerfile](AI-API-Dockerfile)
- [Embedding Dockerfile](Embedding-Dockerfile)

## 3. Network·환경변수 구성

### 3.1. Container Network 분리

Nginx는 Backend에만 요청을 전달하고 AI API·Embedding·MySQL·Qdrant와 직접 통신하지 않는다. 이를 위해 두 개의 Bridge Network를 사용한다.

| Service | `proxy-tier` | `service-tier` |
| --- | --- | --- |
| Nginx | 연결 | — |
| Backend | 연결 | 연결 |
| AI FastAPI | — | 연결 |
| Embedding | — | 연결 |
| MySQL | — | 연결 |
| Qdrant | — | 연결 |

```yaml
services:
  backend:
    networks:
      - proxy-tier
      - service-tier

networks:
  proxy-tier:
    driver: bridge
  service-tier:
    driver: bridge
```

Backend만 두 Network에 연결되어 외부 요청을 내부 서비스로 전달한다.

| 연결 대상 | 내부 주소 |
| --- | --- |
| Backend | `backend:8080` |
| AI FastAPI | `http://ai-api:8000` |
| Embedding | `http://embedding:8000` |
| MySQL | `mysql:3306` |
| Qdrant | `http://qdrant:6333` |

같은 Network에 연결된 Container는 Service 이름으로 통신한다. 다른 Container를 호출할 때 `localhost`는 사용할 수 없다.

### 3.2. MySQL과 Backend 연결

Backend는 MySQL root 계정이 아니라 `zipsai_app` 계정으로 DB에 연결한다.

```yaml
MYSQL_DATABASE: zipsai
MYSQL_USER: zipsai_app
DB_URL: jdbc:mysql://mysql:3306/zipsai?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&allowPublicKeyRetrieval=true&useSSL=false
DB_USERNAME: zipsai_app
DB_PASSWORD: ${MYSQL_PASSWORD:?MYSQL_PASSWORD를 지정해야 합니다}
```

MySQL 초기화 환경변수는 EBS 데이터 경로가 비어 있는 최초 실행 때 적용된다. 이미 생성된 DB의 사용자·비밀번호를 변경하려면 별도의 DB 변경 작업이 필요하다.

### 3.3. AI API·Embedding·Qdrant 연결

Backend는 AI API를 호출한다. AI API는 요청 흐름을 처리하고 Embedding API와 외부 LLM API를 호출한다. Embedding API는 문서를 Vector로 변환하고 Qdrant에 저장·조회한다.

```text
Backend → AI API → Embedding → Qdrant
                  └→ 외부 LLM API
```

### 3.4. Secret 전달

DB 비밀번호, JWT Secret, OpenRouter API Key는 Compose·Image·GitHub 저장소에 직접 넣지 않는다.

CD가 EC2에서 Parameter Store SecureString을 읽어 `/opt/zipsai/.env`를 생성하고, Compose는 그 값을 각 Container 환경변수로 주입한다.

| 구분 | 관리 위치 |
| --- | --- |
| DB 비밀번호 | Parameter Store |
| JWT Secret | Parameter Store |
| OpenRouter API Key | Parameter Store |
| Image SHA | `/opt/zipsai/.env` |
| 도메인·Port·내부 URL | Compose 설정 |

`CORS_ALLOWED_ORIGINS`는 `https://zipsai.co.kr`로 고정하고, `AUTH_SECURE_COOKIE`는 기본값 `true`, 시간대는 `Asia/Seoul`로 설정한다.

## 4. Volume·재시작 정책 구성

### 4.1. EBS 데이터 저장 경로

MySQL과 Qdrant 데이터는 EC2 Root Volume이 아닌 별도 EBS Volume에 저장한다.

| Service | EC2 EBS 경로 | Container 경로 |
| --- | --- | --- |
| MySQL | `/data/mysql` | `/var/lib/mysql` |
| Qdrant | `/data/qdrant` | `/qdrant/storage` |

```yaml
volumes:
  - type: bind
    source: /data/mysql
    target: /var/lib/mysql
    bind:
      create_host_path: false
```

`create_host_path: false`는 EBS 저장 경로가 없을 때 빈 폴더를 자동 생성하지 않고 오류를 내도록 하는 설정이다.

### 4.2. EBS Mount 준비

Compose 실행 전에 EBS가 `/data`에 Mount되어 있어야 한다.

```text
EBS 생성 → EC2 연결 → 파일시스템 준비 → /data Mount
→ /data/mysql·/data/qdrant 준비 → Compose 실행
```

EC2 재부팅 후에도 EBS가 자동 Mount되도록 `/etc/fstab`을 설정한다. Compose는 EBS 연결·Mount 작업을 대신하지 않는다.

### 4.3. 재시작 정책

모든 Service에는 아래 정책을 적용한다.

```yaml
restart: unless-stopped
```

비정상 종료된 Container는 자동으로 다시 시작한다. 운영자가 명시적으로 중지한 Container는 자동으로 시작하지 않는다.

### 4.4. 반복 재시작 대응

설정 오류나 잘못된 Image로 Container가 반복 종료되면 재시작만으로 해결할 수 없다.

```text
반복 재시작 감지 → CloudWatch Alarm → SNS Email
→ 운영자 확인 및 조치
```

재시작 횟수 수집과 Alarm은 모니터링 구성 단계에서 추가한다.

## 5. 실행 순서·상태 확인

Compose는 Container 실행 상태와 서비스 준비 상태를 구분한다. MySQL·Qdrant가 준비된 뒤 Backend와 AI 서비스를 실행하도록 `depends_on`과 Health Check를 사용한다.

| Service | 상태 확인 방식 | 초기 준비 대기 기준 |
| --- | --- | --- |
| MySQL | `mysqladmin ping` | 약 90초 |
| Qdrant | `GET /healthz` | 약 60초 |
| Embedding | `GET /health` | 약 120초 |
| AI FastAPI | `GET /health` | 약 80초 |
| Backend | 외부 `GET /api/actuator/health` | 배포 후 확인 |

Backend는 Container 내부 Docker Health Check 대신 운영 도메인인 `https://zipsai.co.kr/api/actuator/health`로 배포 완료 여부를 확인한다.