# [M14] ECS 기반 배포 구조 설계

M13에서는 단일 EC2·Docker Compose 구조에서 Backend나 Host 하나의 장애가 API 전체 중단으로 이어지고, API와 비동기 작업을 독립적으로 확장하기 어렵다는 한계를 확인했다.

M14에서는 기존 서비스를 중단하지 않고 V2 실행 기반을 구성할 수 있도록 **CloudFront·ALB·ECS Fargate 기반의 확장 구조와 운영 기준**을 설계한다. 실제 AWS 자원은 M15에서 Terraform으로 생성하고 검증한다.

> **현재 상태: 구조 설계 완료**
>
> 부하 테스트가 필요한 용량과 Auto Scaling 임계값은 확정값으로 만들지 않고, M15 구현 후 측정 결과에 따라 조정한다.

## 설계 진행 흐름

`기존 구조 한계 확인` → `재사용 범위 결정` → `Network·요청 경로 설계` → `API·Worker 분리` → `운영·검증 기준 정의` → `M15 IaC 구현`

---

## 1. M14에서는 어디까지 결정하는가?

M14는 실제 운영 전환 단계가 아니다. 기존 V1 서비스를 유지한 상태에서 V2 자원의 관계와 초기 운영 기준을 확정하고, 구현과 Database 이전은 다음 단계로 분리한다.

| Milestone | 역할 |
| --- | --- |
| M14 | ECS 기반 배포 구조와 운영·검증 기준 설계 |
| M14-1 | EC2 MySQL Primary·Replica와 무중단 데이터 이전 계획 |
| M15 | Terraform 작성, 기존 자원 Import, 신규 자원 생성과 검증 |
| M16 | ECR Image를 ECS에 배포하는 CI/CD와 Rollback 흐름 구현 |

> **결정**
>
> M14의 완료 기준은 AWS 자원 생성이 아니라, M15에서 구조를 다시 결정하지 않고 Terraform으로 옮길 수 있는 수준까지 설계를 확정하는 것이다.

---

## 2. 기존 자원은 어떻게 다루는가?

V2를 검증하는 동안에도 V1 서비스는 계속 운영되어야 한다. 따라서 공통 기반은 재사용하되 V1 요청 경로를 바로 교체하지 않는다.

| 구분 | M14 판단 |
| --- | --- |
| Region | `ap-northeast-2` 유지 |
| VPC | `zipsai-prod-vpc`·`10.0.0.0/16` 재사용 |
| 기존 Public Subnet·IGW | 재사용 |
| Backend ECR | `zipsai-backend` 재사용 |
| Upload S3 | 기존 데이터가 있으므로 재사용 |
| V1 EC2·Frontend S3·DNS 경로 | V2 검증과 전환 완료 전까지 유지 |
| 신규 자원 | Subnet·NAT·ALB·ECS·CloudFront·Frontend S3 등을 V2 구조에 맞게 추가 |

기존 자원은 M15에서 Terraform State로 Import해 이후 V2 Terraform에서 관리한다. Import 전에는 기존 자원을 삭제하거나 변경하지 않는다.

---

## 3. 최종 요청과 작업 흐름은 어떻게 구성하는가?

사용자 요청을 처리하는 API와 시간이 오래 걸릴 수 있는 문서 작업을 분리한다. Frontend 정적 파일은 CloudFront가 전달하고, API 요청은 ALB를 거쳐 ECS API Service로 전달한다.

```mermaid
flowchart LR
    user[입주민 · 관리자] --> dns[Route 53]
    dns -->|zipsai.co.kr| cf[CloudFront]
    cf --> front[S3 Frontend<br/>Private]

    dns -->|api.zipsai.co.kr| alb[ALB]
    alb --> api[ECS API<br/>Task 2개]

    api --> db[(MySQL Primary)]
    api --> queue[SQS]
    queue --> worker[ECS Worker<br/>Task 1개]
    worker --> db
    worker --> runpod[RunPod AI API]
    worker --> valkey[(Valkey)]
```

| 흐름 | 경로 |
| --- | --- |
| Frontend | `zipsai.co.kr` → Route 53 → CloudFront → 비공개 Frontend S3 |
| API | `api.zipsai.co.kr` → Route 53 → ALB → ECS API |
| 비동기 작업 | API → SQS → ECS Worker → RunPod → MySQL·Valkey |

전환 전에는 `zipsai.co.kr`이 V1을 계속 가리키고, `v2.zipsai.co.kr`로 신규 Frontend를 검증한다. 검증 완료 후 `zipsai.co.kr`만 신규 CloudFront로 전환한다. `v2.zipsai.co.kr`은 전환용 주소이며 최종 구조의 필수 Domain은 아니다.

---

## 4. VPC와 Subnet은 어떻게 확장하는가?

ALB는 서로 다른 AZ의 Public Subnet 두 개에 배치하고, ECS와 Database는 외부에서 직접 접근할 수 없는 Private Subnet에 배치한다.

| 용도 | AZ | CIDR | 판단 |
| --- | --- | --- | --- |
| 기존 Public Subnet | `ap-northeast-2c` | `10.0.1.0/24` | 재사용 |
| 신규 Public Subnet | `ap-northeast-2a` | `10.0.2.0/24` | ALB의 두 번째 AZ |
| Private App Subnet | `ap-northeast-2c` | `10.0.10.0/24` | ECS API·Worker |
| Private DB Primary Subnet | `ap-northeast-2c` | `10.0.20.0/24` | M14-1 대상 |
| Private DB Replica Subnet | `ap-northeast-2a` | `10.0.21.0/24` | M14-1 대상 |

| 대상 | 외부 통신 방식 |
| --- | --- |
| Public Subnet | Internet Gateway |
| Private App Subnet | NAT Gateway를 통한 ECR·외부 API 접근 |
| Private App Subnet의 S3 통신 | S3 Gateway Endpoint |
| Private DB Subnet | 인터넷 기본 Route 없음 |

NAT Gateway는 기존 `2c` Public Subnet에 한 개만 둔다. 비용을 줄이는 대신 NAT 또는 `2c` AZ 장애 시 Backend Outbound가 영향을 받는 한계를 수용한다.

> **결정**
>
> ECS Task는 Public IP 없이 Private App Subnet에서 실행한다. 외부 Inbound는 ALB까지만 허용하고, Database는 Private DB Subnet에서만 운영한다.

---

## 5. Domain·HTTPS·Frontend는 어떻게 전환하는가?

가비아는 Domain 등록 기관으로 유지하고, DNS Record 관리는 Route 53으로 이전한다. 기존 A·CNAME·MX·TXT Record를 Hosted Zone에 먼저 복제한 뒤 가비아에 Route 53 Name Server를 등록한다.

| 대상 | 구성 |
| --- | --- |
| Frontend HTTPS | `us-east-1` ACM 인증서 → CloudFront |
| API HTTPS | `ap-northeast-2` ACM 인증서 → ALB |
| HTTP 요청 | ALB `80`에서 `443`으로 Redirect |
| V2 Frontend S3 | `zipsai-prod-frontend-origin`, Public Access 차단, CloudFront OAC만 허용 |
| Upload S3 | 기존 `zipsai-prod-uploads`와 데이터 재사용 |

운영 Domain 전환 뒤에도 기존 EC2와 Frontend Bucket은 바로 삭제하지 않고 Rollback 기간 동안 보존한다.

---

## 6. API와 Worker는 어떻게 분리하는가?

API와 Worker는 같은 Backend Image를 사용하더라도 부하 원인과 확장 기준이 다르다. 따라서 Task Definition과 ECS Service를 분리하고 실행 Mode만 다르게 설정한다.

| 구분 | API Service | Worker Service |
| --- | --- | --- |
| 역할 | 사용자 요청, Outbox 발행 | SQS 작업 처리와 RunPod 호출 |
| 초기 Task 수 | `2` | `1` |
| 초기 사양 | `1 vCPU / 2 GiB` | `0.5 vCPU / 1 GiB` |
| ALB 연결 | 연결 | 연결하지 않음 |
| Network | Private App Subnet, Public IP 없음 | Private App Subnet, Public IP 없음 |
| 확장 기준 | 응답 지연·CPU·Memory·DB Connection | SQS 대기량·대기 시간·처리 시간 |

API의 Outbox Publisher는 별도 ECS Service로 만들지 않고 API 내부에서 실행한다. API Task가 두 개이므로 같은 Event를 중복 발행하지 않도록 Database의 원자적 선점 또는 Lock 처리가 필요하다.

### Worker는 작업을 어떻게 처리하는가?

1. SQS에서 `indexing_job_id`를 받는다.
2. MySQL에서 작업을 `PENDING`에서 `PROCESSING`으로 원자적으로 변경한다.
3. MySQL에서 문서의 S3 Object Key를 조회한다.
4. 처리 시점에 짧은 만료 시간의 Presigned GET URL을 생성한다.
5. URL을 RunPod에 전달하고 결과를 기다린다.
6. 성공하면 MySQL을 `COMPLETED`로 변경하고 Valkey Event를 발행한 뒤 SQS Message를 삭제한다.
7. 실패하면 Message를 삭제하지 않아 재시도되도록 하고, 최종 실패 상태를 기록한다.

Worker Task Role은 문서 Object Prefix의 `s3:GetObject`만 허용하며 `PutObject`와 `DeleteObject`는 허용하지 않는다.

---

## 7. 운영에 필요한 최소 기준은 무엇인가?

구조 구현 전에 장애 판정, 재시도, 설정 관리와 로그 기준을 함께 정해야 실제 Backend를 연결한 뒤 동작을 검증할 수 있다.

### Health Check와 종료 처리

| 구분 | 초기 기준 |
| --- | --- |
| ALB Readiness | `GET /api/actuator/health/readiness` |
| ECS Liveness | `GET /api/actuator/health/liveness` |
| ALB 주기·Timeout | `30초`·`5초` |
| 정상·비정상 Threshold | 각각 `2회` |
| Health Check Grace Period | `60초` |
| ALB Deregistration Delay | `60초` |
| Spring Graceful Shutdown | `30초` |
| ECS Stop Timeout | `60초` |

Health Check에는 MySQL·Valkey·RunPod·S3·SQS 상태를 포함하지 않는다. 외부 의존성의 일시 장애가 모든 Task 재시작으로 번지는 것을 막기 위한 판단이다.

SSE는 Backend가 `30초`마다 Heartbeat를 전송하고 ALB Idle Timeout은 `120초`로 둔다. 연결이 끊어지면 Frontend의 `EventSource`가 재연결한다.

### SQS 재시도와 DLQ

| 설정 | 초기값 |
| --- | ---: |
| Visibility Timeout | `30초` |
| 처리 중 연장 | `ChangeMessageVisibility` 사용 |
| `maxReceiveCount` | `3회` |
| DLQ 보관 기간 | `14일` |
| Alarm | DLQ Visible Message가 `1개 이상`이면 알림 |

DLQ 이동만으로 MySQL 작업 상태가 자동 변경되지는 않는다. Worker가 정상적인 최종 실패를 `FAILED`로 기록하고, Process 종료처럼 기록이 누락되는 경우는 DLQ 운영 절차 또는 정합성 보정 작업으로 처리한다.

### 설정과 로그

| 구분 | 관리 방식 |
| --- | --- |
| Secret | 기존 SSM Parameter Store의 `SecureString` 유지 |
| Secret 실제 값 | Terraform에 넣지 않고 운영자가 직접 등록 |
| 일반 설정 | ECS Task Definition의 Environment |
| AWS 권한 | Access Key 환경변수 대신 Task Role 사용 |
| API Log | `/ecs/zipsai-prod-api`, `30일` 보관 |
| Worker Log | `/ecs/zipsai-prod-worker`, `30일` 보관 |

Parameter Store 값을 변경한 뒤에는 새 ECS Deployment로 Task를 교체한다. PLG Stack은 현재 구현 범위에서 제외하고, 우선 CloudWatch Logs·ECS Event·ALB/ECS 기본 지표로 검증한다.

---

## 8. 초기 용량과 Auto Scaling은 어떻게 결정하는가?

처음부터 근거 없는 임계값으로 Auto Scaling을 활성화하지 않는다. 먼저 API `2개`, Worker `1개`의 고정 Task 수로 구조를 배포한 뒤 부하 테스트 결과를 기준으로 같은 Terraform에 Scaling 정책을 추가한다.

API Task는 각각 독립된 HikariCP Pool을 가진다. 초기 후보는 Task당 최대 `10개`, API 전체 `20개`지만 확정값은 아니다. MySQL Primary의 시작 사양인 `t4g.small`과 Worker·복제·운영 Connection까지 함께 고려해야 한다.

| 대상 | 확인할 지표 | 조정할 값 |
| --- | --- | --- |
| API | 응답 지연, CPU·Memory, Hikari Active·Pending·Acquire 시간 | Task 수, Task 사양, Hikari Pool |
| MySQL | Connection 수, Memory, Query 처리 상태 | Hikari 총량, 최대 API Task 수 |
| Worker | SQS 대기량·대기 시간, 작업 처리 시간, RunPod 제한 | Worker Task 수와 Scaling 기준 |

> **결정**
>
> 첫 Apply에서는 API `2개`, Worker `1개`를 고정 실행한다. Auto Scaling의 최대 Task 수와 Scale-out·in 임계값은 V2 부하 테스트 후 확정한다.

---

## 9. 구현 후 무엇을 검증하는가?

M15에서 Terraform을 적용한 뒤 다음 기준으로 배포 기반을 검증한다. 실제 Backend·MySQL·AI를 모두 연결하지 않은 결과는 운영 전환 완료가 아니라 **배포 기반 검증 완료**로 표현한다.

| 검증 대상 | 완료 기준 |
| --- | --- |
| 기존 서비스 보호 | V2 검증 중 `zipsai.co.kr`의 V1 경로가 유지됨 |
| Frontend | CloudFront가 비공개 S3의 검증 파일을 HTTPS로 제공함 |
| API 분산 | API Task 2개가 Healthy이고 양쪽의 응답·Log가 확인됨 |
| 장애 복구 | Task 하나가 종료되어도 요청이 계속되고 대체 Task가 생성됨 |
| Private 배치 | Task에 Public IP가 없고 ALB 이외의 직접 Inbound가 차단됨 |
| Worker 성공 | SQS 수신, 상태 변경, RunPod 요청, Message 삭제 흐름이 확인됨 |
| Worker 실패 | 재전달과 3회 실패 후 DLQ 이동이 확인됨 |
| 종료·SSE | 배포 중 요청 Drain과 SSE 재연결이 확인됨 |
| Connection | API 전체 Hikari 후보값이 MySQL 한도 내에서 동작함 |

---

## 10. M15에는 무엇을 넘기는가?

M15에서는 이 설계를 Terraform Resource와 State 관리 방식으로 옮기고, Plan을 검토한 뒤 단계적으로 Apply한다.

| 구분 | M15 처리 방향 |
| --- | --- |
| State | `zipsai-v2-terraform-state` Bucket, Versioning·암호화·S3 Lockfile |
| 기존 자원 | VPC·Public Subnet·IGW·Route Table·ECR·Route 53·Upload S3를 확인 후 Import |
| 신규 Network | Public·Private Subnet, NAT, S3 Endpoint, Security Group |
| 전달 계층 | ACM, Route 53 Record, CloudFront, ALB, Frontend S3 |
| 실행 계층 | ECS Cluster, API·Worker Task Definition과 Service, IAM Role |
| 비동기 계층 | SQS, DLQ, Redrive 정책과 Alarm |
| 운영 계층 | Parameter Store 참조, API·Worker Log Group |
| 실행 방식 | Git Push 자동 Apply가 아니라 Plan 검토 후 승인된 변경만 단계별 Apply |

Terraform의 파일 구조, Import 명령, 변수·Output, 실제 Plan·Apply 결과와 Drift 처리는 M14에 중복 작성하지 않고 M15 문서에서 관리한다.

---

## 11. 이 설계에서 남는 한계는 무엇인가?

**얻은 것**

- API Task 하나가 종료되어도 다른 Task가 요청을 처리할 수 있다.
- API와 Worker를 독립적으로 배포하고 확장할 수 있다.
- ECS와 Database를 Private Network에 배치할 수 있다.
- SQS 재시도와 DLQ로 비동기 작업 유실 가능성을 줄인다.

**한계**

- ECS와 NAT가 `2c`에 집중되어 AZ 또는 NAT 장애에 취약하다.
- Auto Scaling과 Hikari 값은 실제 부하 테스트 전까지 확정할 수 없다.
- DLQ와 MySQL 상태가 어긋날 수 있어 운영 절차 또는 보정 작업이 필요하다.
- Database 장애 전환과 데이터 이전은 M14-1에서 별도로 해결해야 한다.
