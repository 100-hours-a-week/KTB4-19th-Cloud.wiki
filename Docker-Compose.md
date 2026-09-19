```yaml
# V1 운영 Service 구성.
# Image SHA와 Secret 값은 CD가 실행 시점에 환경변수로 전달한다.
services:
  nginx:
    # 외부 요청 수신·S3 Frontend·Backend 전달·HTTPS 처리.
    image: nginx:1.30.4-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      # EC2 호스트 Certbot이 발급한 인증서를 읽기 전용으로 연결한다.
      - /etc/letsencrypt:/etc/letsencrypt:ro
    # Nginx는 공개 API를 담당하는 Backend만 Upstream으로 사용한다.
    depends_on:
      backend:
        condition: service_started
    networks:
      - proxy-tier

  mysql:
    # Backend에서 정한 MySQL 8.4.11 사용. 개발·배포 환경의 버전을 맞춘다.
    image: mysql:8.4.11
    restart: unless-stopped
    # Container 내부 Port 표시. EC2 외부로 공개하지 않는다.
    expose:
      - "3306"
    environment:
      MYSQL_DATABASE: zipsai
      MYSQL_USER: zipsai_app
      # 비밀번호는 배포 시 Parameter Store에서 조회하여 전달한다.
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?MYSQL_PASSWORD를 지정해야 합니다}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?MYSQL_ROOT_PASSWORD를 지정해야 합니다}
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -uroot --password=\"$${MYSQL_ROOT_PASSWORD}\" --silent"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 30s
    networks:
      - service-tier
    volumes:
      - type: bind
        source: /data/mysql
        target: /var/lib/mysql
        bind:
          create_host_path: false

  qdrant:
    image: qdrant/qdrant:v1.19.1
    restart: unless-stopped
    expose:
      - "6333"
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:6333/healthz || exit 1"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    networks:
      - service-tier
    volumes:
      - type: bind
        source: /data/qdrant
        target: /qdrant/storage
        bind:
          create_host_path: false

  backend:
    image: 929368845727.dkr.ecr.ap-northeast-2.amazonaws.com/zipsai-backend:${BACKEND_IMAGE_TAG:?배포할 Backend SHA를 지정해야 합니다}
    restart: unless-stopped
    expose:
      - "8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      DB_URL: jdbc:mysql://mysql:3306/zipsai?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&allowPublicKeyRetrieval=true&useSSL=false
      DB_USERNAME: zipsai_app
      DB_PASSWORD: ${MYSQL_PASSWORD:?MYSQL_PASSWORD를 지정해야 합니다}
      JWT_SECRET: ${JWT_SECRET:?JWT_SECRET을 지정해야 합니다}
      AUTH_SECURE_COOKIE: ${AUTH_SECURE_COOKIE:-true}
      CORS_ALLOWED_ORIGINS: https://zipsai.co.kr
      BACKEND_PORT: "8080"
      AI_API_URL: http://ai-api:8000
      TZ: Asia/Seoul
    depends_on:
      mysql:
        condition: service_healthy
      ai-api:
        condition: service_healthy
    networks:
      - proxy-tier
      - service-tier

  ai-api:
    image: 929368845727.dkr.ecr.ap-northeast-2.amazonaws.com/zipsai-ai-api:${AI_API_IMAGE_TAG:?배포할 AI API SHA를 지정해야 합니다}
    restart: unless-stopped
    expose:
      - "8000"
    environment:
      EMBEDDING_API_URL: http://embedding:8000
      LLM_BASE_URL: ${LLM_BASE_URL:?LLM_BASE_URL을 지정해야 합니다}
      OPENROUTER_API_KEY: ${OPENROUTER_API_KEY:?OPENROUTER_API_KEY를 지정해야 합니다}
      TZ: Asia/Seoul
    depends_on:
      embedding:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 20s
    networks:
      - service-tier

  embedding:
    image: 929368845727.dkr.ecr.ap-northeast-2.amazonaws.com/zipsai-embedding:${EMBEDDING_IMAGE_TAG:?배포할 Embedding SHA를 지정해야 합니다}
    restart: unless-stopped
    expose:
      - "8000"
    environment:
      QDRANT_URL: http://qdrant:6333
      QDRANT_COLLECTION: documents
      TZ: Asia/Seoul
    depends_on:
      qdrant:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 60s
    networks:
      - service-tier

# Nginx는 Backend에만 연결하고, AI·DB·Qdrant에는 직접 연결하지 않는다.
networks:
  proxy-tier:
    driver: bridge
  service-tier:
    driver: bridge
```