# Zipsai Cloud Wiki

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