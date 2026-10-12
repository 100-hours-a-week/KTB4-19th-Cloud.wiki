# Zipsai Cloud Wiki

## 트러블 슈팅 기록

배포 이후 발생한 오류·성능 저하·운영 이슈의 원인 분석과 대응 과정을 날짜순으로 기록한다.\
새 기록은 문서 상단에 추가하며, 동일한 문제가 재발했을 때 원인·대응·검증 결과를 빠르게 확인하는 용도로 사용한다.

(마지막 업데이트 : 2026-10-05)

[트러블슈팅 로그](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)

---

Zipsai V1 운영 환경의 Container 구성, 서비스 실행 환경, CI/CD 설정을 정리한다.

## 1. [M1] 애플리케이션 Docker Image 구성

Backend 서비스를 Docker Image로 Build·실행하기 위한 기준이다.  
Java·Gradle 기반 Build 방식, Multi-stage 구성, Test 처리, Build Cache 전략을 정리한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM1%5D-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-Docker-Image-%EA%B5%AC%EC%84%B1)

## 2. [M2] Docker Compose 기반 서비스 실행 환경 구성

EC2에서 Nginx, Backend, AI API, Embedding, MySQL, Qdrant Container를 함께 실행하기 위한 구성이다.  
서비스 간 통신, Docker Network, 환경변수, EBS 데이터 저장 경로와 Nginx 요청 처리를 정리한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM2%5D-Docker-Compose-%EA%B8%B0%EB%B0%98-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%8B%A4%ED%96%89-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1)

## 3. [M3] CI/CD 파이프라인 구성

Cloud·Frontend·Backend 레포의 CI/CD 흐름과 수동 SHA 배포 방식을 정리한다.  
GitHub Actions OIDC, IAM Role, Parameter Store, ECR·S3·EC2 배포 권한 구성을 포함한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM3%5D-CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%84%B1)

## 4. [M4] 운영 접근 권한 및 로그 조회 체계

팀원의 S3·MySQL·Qdrant·CloudWatch 접근 권한을 업무별로 분리해 정리한다.  
SSM Port Forwarding 기반 데이터 조회, MySQL·Qdrant 읽기 전용 권한, 서비스별 CloudWatch Logs 조회 범위와 최소 권한 원칙을 포함한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM4%5D-%EC%9A%B4%EC%98%81-%EC%A0%91%EA%B7%BC-%EA%B6%8C%ED%95%9C-%EB%B0%8F-%EB%A1%9C%EA%B7%B8-%EC%A1%B0%ED%9A%8C-%EC%B2%B4%EA%B3%84)

## 5. [M5] SLI/SLO 설계 및 문서화

V1 운영 환경에서 일반 API·민원 변경·AI 요청별로 측정할 SLI와 초기 SLO를 정리한다.  
최근 7일 기준의 응답 시간 목표, 민원 데이터 저장 누락 방지, 외부 LLM 장애 시 Timeout·대체 흐름 기준을 포함한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM5%5D-SLI-SLO-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EB%AC%B8%EC%84%9C%ED%99%94)

## 6. [M6] 배포 검증 및 롤백 프로세스 정립

Frontend·Backend·AI API·Embedding·Cloud 설정 배포의 성공 판단 기준과 실패 시 복구 절차를 정리한다.\
Health Check, Parameter Store의 마지막 정상 SHA, 서비스별 자동 롤백 및 이전 Cloud Commit을 이용한 설정 수동 롤백 방식을 포함한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM6%5D-%EB%B0%B0%ED%8F%AC-%EA%B2%80%EC%A6%9D-%EB%B0%8F-%EB%A1%A4%EB%B0%B1-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%A0%95%EB%A6%BD)

## 7. [M7] 장애 알림 시스템 구축

V1 운영 환경에서 요청 급증·API 5xx·AI 단계 실패 및 timeout·Container 반복 재시작·EC2 CPU·메모리·상태 검사 이상을 감지하고, CloudWatch Alarm과 SNS를 통해 Discord로 알리는 체계를 구성한다.\
Alarm 발생 후에는 CloudWatch Dashboard와 Logs Insights, 구조화 로그 및 `trace_id`를 사용해 영향 범위와 원인을 분석한다. Alarm은 이상 징후를 탐지·통지하는 역할이며, 요청 차단은 Nginx Rate Limit·연결 제한·WAF 등 별도 방어 정책으로 보완한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM7%5D-%EC%9E%A5%EC%95%A0-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95)

## 8. [M8] 부하 테스트 시나리오 설계 및 구현

V1의 핵심 사용자 흐름을 기준으로 일반 Backend API와 민원 AI·규정 질의 AI를 분리해 부하를 검증한다.\
VU를 단계적으로 증가시키며 API별 성공률·p95 응답 시간·AI 단계별 처리 시간·EC2 및 Container 자원 사용률을 함께 확인하고, 병목 구간을 분석한다.

- [부하 테스트 시나리오 설계 및 구현](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM8%5D-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84)

- [부하 테스트 실행 결과](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM8%5D-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%A4%ED%96%89-%EA%B2%B0%EA%B3%BC)

## 11. [M11] 배포 이후 이슈 리포트 작성

배포 이후 발생한 설정 누락, Container 재시작, AI 요청 timeout, 반복 API 호출로 인한 자원 포화, Docker 이미지 레이어 누적 등 운영 이슈를 기록하고 분석한다.\
각 이슈에서 발생 상황·영향·원인·확인 과정·해결·재발 방지를 정리해, 동일한 문제가 재발했을 때 원인 파악과 대응 시간을 줄이는 것을 목표로 한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM11%5D-%EB%B0%B0%ED%8F%AC-%EC%9D%B4%ED%9B%84-%EC%9D%B4%EC%8A%88-%EB%A6%AC%ED%8F%AC%ED%8A%B8)

## 12. [M12] 병목 지점 분석 및 비용 예측

부하 테스트·CloudWatch 지표·구조화 로그를 바탕으로 실제 AI 포함 경로와 Backend-only 경로의 병목을 구분해 분석한다.  
현재 안정 처리량 경계와 HikariCP 커넥션 획득 대기 등 확인된 병목 후보를 정리하고, 코드·설정 개선, 인스턴스 증설, 서비스 분리 등 개선 대안별 비용과 운영 부담을 비교한다. 이를 통해 다음 구조 개선의 우선순위와 근거를 마련하는 것을 목표로 한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM12%5D-%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%B9%84%EC%9A%A9-%EC%98%88%EC%B8%A1)

## 13. [M13] 현재 Docker Compose 기반 구조의 한계 분석

현재 운영 중인 단일 EC2·Docker Compose 구조와 V1 부하 테스트 결과를 바탕으로 서비스 연속성, 자원 경합, 독립 확장, 배포·복구 측면의 한계를 분석한다.\
Docker Compose 자체의 문제가 아니라 여러 Workload를 하나의 Host에서 운영하는 구조의 한계를 구분하고, Scale-Up·Compose 복제 등의 대안을 비교한다. 이를 통해 API Backend, Database, 공용 상태, 비동기 작업을 분리해야 하는 이유와 V2 구현 후 검증 기준을 마련하는 것을 목표로 한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM13%5D-%ED%98%84%EC%9E%AC-Docker-Compose-%EA%B8%B0%EB%B0%98-%EA%B5%AC%EC%A1%B0%EC%9D%98-%ED%95%9C%EA%B3%84-%EB%B6%84%EC%84%9D)

## 14. [M14] ECS 기반 배포 구조 설계

M13에서 확인한 단일 EC2 구조의 장애 영향과 독립 확장 한계를 바탕으로 CloudFront·ALB·ECS Fargate 기반의 V2 배포 구조를 설계한다.\
API와 Worker를 별도의 ECS Service로 분리하고, Private Subnet·SQS·DLQ·Health Check·Graceful Shutdown 등 운영에 필요한 기준을 정의한다. 이를 통해 기존 서비스를 유지하면서 V2 인프라를 구성하고, 이후 Terraform IaC로 구현하기 위한 기준을 마련하는 것을 목표로 한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM14%5D-ECS-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%A1%B0-%EC%84%A4%EA%B3%84)

## 14-1. [M14-1] 데이터베이스 무중단 마이그레이션

현재 Docker Container MySQL의 데이터와 변경분을 신규 EC2 MySQL Primary·Replica 구조로 이전하는 무중단 마이그레이션 방식을 설계한다.\
논리 Dump와 GTID 기반 비동기 복제로 초기 데이터를 동기화하고, 전환 방식들을 비교해 Dual Write·Transactional Outbox 기반의 단계적 전환 방향을 정의한다. 이를 통해 서비스 요청과 데이터 정합성을 유지하면서 신규 Database로 전환하고, 장애 발생 시 안전하게 Rollback할 수 있는 기준을 마련하는 것을 목표로 한다.

[구현 문서](https://github.com/100-hours-a-week/KTB4-19th-Cloud/wiki/%5BM14%E2%80%901%5D-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98)