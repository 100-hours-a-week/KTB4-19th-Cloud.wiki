# [M13] 현재 Docker Compose 기반 구조의 한계 분석

V1은 제한된 사용자 규모와 클라우드 담당자 1명이라는 조건에서, 하나의 EC2에 주요 Container를 모아 Docker Compose로 운영했다. 이 구조는 낮은 초기 비용으로 서비스를 빠르게 배포하고, 서비스의 핵심 가치를 검증하는 데 적합했다.

이제 V2에서는 서비스가 충청권 규모로 확장되고, 민원·대화·알림과 같은 운영 기록이 누적되며, 서비스에 대한 업무 의존도가 높아진 상황을 가정한다. 따라서 M13에서는 Docker Compose를 단순히 교체해야 할 기술로 보지 않고, **현재 단일 EC2 + Docker Compose 운영 구조가 V2 운영 요구사항을 충족할 수 있는지**를 확인한다.

분석은 현재 Cloud 저장소의 실제 구성, V1 운영·부하 테스트 결과, V2에서 정의한 성장 상황과 운영 요구사항을 연결해 진행한다.

## 설계·구현 연결 흐름

`01 현재 구조 확인` → `02 V1에서의 선택 이유` → `03 실측 한계 확인` → `04 성장 후 구조적 한계` → `05 단순 개선으로 해결 가능한지 비교` → `06 V2 구현 요구사항 도출`

---

## 1. 무엇을 기준으로 한계를 판단하는가?

이 문서의 목적은 기존 V2 설계의 결론을 다시 만드는 것이 아니다. V1에서 확인한 사실과 실측 결과를 기준으로, 이후 V2 구현이 어떤 한계를 해결해야 하는지 추적할 수 있는 기준선을 만드는 것이다.

따라서 각 판단은 다음과 같이 구분한다.

| 구분 | 의미 | 주요 근거 |
| --- | --- | --- |
| 확인된 구조 | 현재 코드·설정에서 직접 확인한 사실 | Cloud 저장소 `compose.yaml`, Nginx, GitHub Actions |
| 관측된 현상 | 실제 운영 또는 부하 테스트에서 확인한 결과 | M8, M11, M12 |
| 성장 가정 | V2 서비스 규모와 운영 조건 | `v2/서비스 성장 상황 및 V2 운영 요구사항 정의.md` |
| 설계 판단 | 사실·실측·가정을 연결해 도출한 V2 변경 방향 | `v2/V2 확장 구조 설계.md` |
| 미검증 항목 | 구현·장애 테스트 전에는 확정할 수 없는 내용 | V2 Task 사양, 실제 Failover 시간, 최종 Scaling 임계값 등 |

이 구분을 통해 구조적으로 발생 가능한 문제를 이미 발생한 장애처럼 표현하지 않고, 반대로 이미 관측된 한계를 단순한 가정으로 축소하지 않는다.

### 분석 범위

이 문서에서는 현재 Production의 다음 범위를 분석한다.

- 단일 EC2 안의 Nginx·Backend·MySQL·AI API·Embedding·Qdrant Container
- Docker Compose의 기동·상태 확인·재시작 범위
- GitHub Actions·ECR·SSM을 이용한 배포와 Rollback
- 단일 Host 자원 공유가 요청 처리에 미친 영향
- V2에서 Backend를 여러 실행 단위로 늘릴 때 발생하는 상태·배포·운영 문제

AI 모델·Embedding Model·Vector DB의 V2 내부 운영 방식은 AI 팀 범위이므로, 이 문서에서는 V1에서 Backend와 자원을 공유했을 때의 영향과 V2 Cloud 영역과의 연동 경계만 다룬다.

---

## 2. 현재 Production은 어떻게 실행되고 있는가?

한계를 판단하기 전에 문서상의 예정 구조가 아니라 실제 Cloud 저장소의 현재 구성을 기준으로 한다.

### 2.1 확인 기준

| 항목 | 확인 내용 |
| --- | --- |
| Cloud 저장소 | `/Users/max/Desktop/Project Repo/KTB4-19th-Cloud` |
| Remote | `100-hours-a-week/KTB4-19th-Cloud` |
| Branch | `main` |
| 기준 Commit | `09434a7` |
| 실행 설정 | `compose.yaml` |
| 요청 진입 설정 | `nginx/default.conf` |
| Cloud CI/CD | `.github/workflows/cloud-ci.yml`, `cloud-cd.yml` |

이 기준 Commit 이후에 Cloud 구성이 변경되면, M13의 현재 구조 설명과 실제 운영 구성의 차이를 다시 확인해야 한다.

### 2.2 실제 요청·저장 경로

```mermaid
flowchart LR
    user[입주민 · 관리자 Browser]
    s3fe[S3 Frontend]
    s3file[S3 업로드 파일]
    llm[외부 LLM]

    subgraph ec2[단일 EC2 · Docker Compose]
        nginx[Nginx]
        backend[Spring Backend]
        mysql[(MySQL)]
        ai[AI API]
        embedding[Embedding]
        qdrant[(Qdrant)]

        nginx --> backend
        backend --> mysql
        backend --> ai
        ai --> embedding
        embedding --> qdrant
        ai --> qdrant
    end

    user -->|HTTPS| nginx
    nginx -->|Frontend 정적 파일| s3fe
    backend --> s3file
    ai --> s3file
    ai --> llm
```

Nginx만 EC2의 `80`, `443` Port를 외부에 공개한다. Backend는 `proxy-tier`와 `service-tier`에 연결되고, MySQL·AI API·Embedding·Qdrant는 외부에 직접 노출하지 않는다. MySQL과 Qdrant의 Host Port는 `127.0.0.1`에만 바인딩해 SSM Port Forwarding을 통한 운영 조회에 사용한다.

인증·건물·민원·대화 등의 운영 데이터는 MySQL에 저장하고, MySQL 데이터는 EC2에 Mount된 `/data/mysql`을 Container에 Bind Mount한다. Qdrant 데이터도 `/data/qdrant`와 같은 Host 저장 경로에 의존한다.

### 2.3 Container 기동과 복구 범위

| 대상 | 현재 구성 | 의미 |
| --- | --- | --- |
| 재시작 | 모든 Service에 `restart: unless-stopped` | Container Process 종료 후 같은 Host에서 재시작 |
| MySQL | `mysqladmin ping` Health Check | DB가 연결을 받을 수 있는지 확인 |
| Qdrant | TCP Port Health Check | Qdrant Port 준비 여부 확인 |
| Embedding | `/health` | 모델 준비 상태 확인 |
| AI API | `/health` | AI API와 주요 의존성 준비 상태 확인 |
| Backend | Compose Health Check 없음 | Backend CD가 외부 Actuator Health로 배포 성공 판단 |
| Nginx | Backend `service_started` 이후 시작 | Backend의 실제 요청 처리 준비 완료까지는 보장하지 않음 |

이 구성은 Container Process 단위의 재시작과 준비 상태 확인을 제공한다. 다만 EC2, OS, Docker Daemon, EBS Mount, Host Network가 사용 불가능한 경우에는 재시작 대상이 되는 다른 실행 환경이 없다.

### 2.4 현재 배포 방식

V1은 Image를 `latest`로 배포하지 않고, 각 Repository의 Commit SHA Image를 ECR에 저장한다. Backend·AI API·Embedding CD는 운영자가 선택한 `main` Commit SHA를 반영하며, 배포 실패 시 Parameter Store에 기록한 직전 정상 SHA로 되돌린다.

Cloud CD는 선택한 Cloud Commit의 `compose.yaml`과 Nginx 설정을 SSM Run Command로 EC2에 전달하고, Parameter Store의 Secret으로 `/opt/zipsai/.env`를 재생성한 뒤 `docker compose up -d` 및 Nginx 재시작을 실행한다.

이로써 V1에서도 다음 보호 장치를 갖추고 있다.

- `main` 이력에 포함된 SHA만 운영 배포
- 변경된 Container만 `--no-deps`로 교체
- Image Pull·Container 기동·Health Check 실패 시 직전 Image SHA로 Rollback
- GitHub OIDC와 Service Repository별 IAM Role 분리
- Cloud 설정 문제 발생 시 이전 Cloud Commit을 지정한 수동 복구

즉 V2에서 제거해야 할 것은 Commit SHA 산출물·OIDC·수동 운영 배포 원칙이 아니다. 이 원칙은 유지하되, 단일 Container를 중지하고 교체하는 실행 방식을 여러 실행 단위의 Rolling 배포로 변경해야 한다.

---

## 3. Docker Compose 구조는 V1에서 왜 적절했는가?

현재 구조의 한계를 분석한다고 해서 V1의 선택을 실패로 해석하지 않는다. V1은 건물 10개, 가입자 약 145명, 평균 DAU 약 11명, 클라우드 담당자 1명을 기준으로 했다. 이 조건에서는 높은 가용성을 위한 복수 실행 환경보다, 낮은 비용으로 서비스 전체를 빠르게 운영하는 것이 더 중요했다.

| V1에서 얻은 것 | Docker Compose 구조의 기여 |
| --- | --- |
| 낮은 초기 비용 | 하나의 EC2 자원을 여러 Service가 공유 |
| 단순한 실행 구조 | 하나의 `compose.yaml`로 전체 의존성·Network·Volume 관리 |
| 재현 가능한 배포 | 이미지 Tag와 환경 변수를 통해 Container 교체 |
| 최소 한의 장애 복구 | Process 종료 시 Container 자동 재시작 |
| 낮은 운영 대상 수 | OS·Docker·Storage·Container를 하나의 Host에서 확인 |
| 서비스 경계 검증 | Docker Network로 공개 계층과 내부 계층 분리 |

즉 V1의 성공 기준은 여러 Host에서 자동으로 확장하는 것이 아니라, 하나의 환경을 팀이 반복 가능하게 배포·복구하는 것이었다. 현재 구조는 이 목적을 충족했다.

> **판단 기준**
>
> Docker Compose를 사용했다는 이유만으로 V2 전환을 결정하지 않는다.
>
> V2 전환은 V1에서 감수했던 단일 실행 환경·자원 공유·짧은 배포 중단이 성장한 서비스에서도 수용 가능한지를 기준으로 판단한다.

---

## 4. 실제 운영과 부하 테스트에서 무엇이 한계로 확인되었는가?

앞에서는 현재 구조와 V1에서의 선택 이유를 확인했다. 이제 구조적으로 발생할 수 있는 문제를 나열하기 전에, 실제 운영과 부하 테스트에서 확인된 현상을 먼저 구분한다.

### 4.1 AI 작업 부하가 일반 API와 같은 Host 자원을 공유했다

M8의 실제 AI 기능 포함 부하 테스트에서 20 VU부터 규정 질의 AI의 Embedding `encode` Timeout과 `503 / AI_UNAVAILABLE`이 발생했다. 부하를 50 VU와 100 VU로 높이자 실패 비율이 커졌다.

| 부하 | 규정 질의 AI 결과 | 해석 |
| ---: | --- | --- |
| 10 VU | HTTP 오류 0% | 오류가 없었던 관측값이며 확정 용량은 아님 |
| 20 VU | 69건 중 3건 실패 | Embedding Timeout 첫 관측 |
| 50 VU | 175건 중 25건 실패 | AI 품질 기준에서 안정 구간으로 볼 수 없음 |
| 100 VU | 252건 중 251건 실패 | 현재 구성의 AI 기능 실패 경계가 명확히 드러남 |

100 VU 구간에서 EC2 CPU는 `99.99%`, AI API Container CPU는 최대 `101.74%`, Embedding Container CPU는 최대 `59.20%`였다. 같은 구간에서 MySQL CPU는 `19.12%`, Qdrant CPU는 `1.37%`로 관측되어 해당 시나리오의 선행 병목으로 보기 어렵다.

이 결과는 단순히 AI 기능만 느려진 것으로 끝나지 않았다. 첫 100 VU 시험에서 관리자 일반 API는 실패하지 않았지만 p95가 약 `2.4~2.9초`로 증가했다. AI API 개선 후 부하가 줄어들자 일반 API p95도 `1초` 아래로 개선되었다. 이는 AI 처리 부하가 같은 Host의 CPU를 점유하면, AI를 직접 호출하지 않는 민원 조회·상태 변경 흐름의 응답성까지 영향받을 수 있음을 보여 준다.

> **확인된 한계**
>
> 현재는 Container별 실행 경계는 있지만, `compose.yaml`에 CPU·Memory 예약과 제한이 정의되어 있지 않고 모든 주요 Workload가 하나의 EC2 자원을 공유한다.
>
> 하나의 구성요소에서 부하가 커지면 같은 Host의 다른 핵심 흐름까지 지연이 전파될 수 있다.

### 4.2 Backend-only 경로에서는 DB Connection 획득 대기가 선행 한계로 관측되었다

M12의 Backend-only Open Model 시험에서는 외부 AI·Embedding·Qdrant 호출을 제외했을 때 `50 RPS`까지 10분 동안 HTTP 오류와 Dropped Iteration 없이 안정적으로 처리했다. 반면 `75 RPS`에서는 모든 주요 API의 p95가 `1초`를 넘고, HikariCP `pending`과 최대 약 `4.9~5.7초`의 Connection 획득 대기가 발생했다.

| 부하 | HTTP p95 | 오류율 | 현재 판단 |
| ---: | ---: | ---: | --- |
| 10 RPS | 37.73ms | 0% | 안정 기준선 |
| 50 RPS | 76.86ms | 0% | 안정 처리 구간 |
| 75 RPS | 1.48~5.76초 | 0% | Connection 획득 대기와 예정 요청 누락 발생 |

HikariCP 최대 Pool을 `10`에서 `20`으로 늘려도 대기와 p95 증가가 해소되지 않았다. 따라서 단순히 Backend Container 수나 Connection Pool을 늘리는 것을 해결책으로 삼지 않는다. Transaction 범위, Connection 점유 경로, MySQL Lock·Slow Query·연결 수를 확인한 뒤 Backend와 MySQL의 적정 용량을 각각 결정해야 한다.

이 결과는 V2의 평상시 예상 피크 평균 `5.5 RPS`와 단기 피크 `22.4 RPS`만으로 즉시 대규모 Compute 확장이 필요하다고 결론 내릴 근거가 부족함을 뜻한다. V2의 핵심 문제는 평상시 RPS 처리 부족보다 **장애 영향 범위, 자원 경합, 운영 데이터, 배포·복구 방식**에 가깝다.

### 4.3 알림은 요청을 막지 못했다

단일 클라이언트의 반복 요청 검증에서 Nginx 요청 급증 Alarm은 정상적으로 발생했지만, 이 알림은 유입되는 요청을 제한하거나 차단하지는 못했다. 요청이 계속 들어오는 동안 EC2 CPU는 약 `98%`까지 증가했고 Backend 500과 Nginx 499·500이 함께 관측되었다.

현재 Backend의 일부 Rate Limit은 원격 IP·HTTP Method·Path 기준의 Process Memory에 보관한다. 단일 Backend에서는 일관된 Counter를 볼 수 있지만, V2에서 Backend를 여러 Task로 늘리면 요청이 다른 Task로 분산되어 제한 기준이 Task별로 나뉘어질 수 있다.

따라서 Monitoring은 문제를 확인하는 수단으로 유지하되, 요청을 제한하는 제어 수단과는 분리해야 한다. 또한 여러 Backend가 동작해도 같은 사용자에게 같은 제한을 적용할 수 있는 공용 Counter가 필요하다.

### 4.4 배포 자체는 복구되어도 서비스 연속성은 보장하지 못한다

V1의 SHA Image·Health Check·직전 정상 SHA Rollback은 새 버전이 기동하지 못했을 때 복구 가능성을 높였다. 하지만 운영 Backend는 하나이므로, 현재 Container를 중지하고 새 Container가 준비될 때까지 같은 요청을 받아 줄 대체 Backend가 없다.

또한 Health Check는 Process·Port·주요 의존성의 준비 여부를 확인하지만, 민원 접수·조회·상태 변경·알림·AI 응답과 같은 실제 사용자 흐름을 모두 검증하지는 않는다. Cloud 설정 Rollback은 이전 Commit을 사람이 다시 지정해야 하며, 잘못된 SSM Parameter 값은 Cloud Commit만 되돌려서는 복구되지 않는다.

즉 V1은 **실패한 버전을 되돌리는 절차**는 갖추고 있지만, **배포 중에도 정상 버전이 요청을 계속 처리하는 구조**는 아니다.

---

## 5. 서비스 성장 후 어떤 구조적 한계가 중요해지는가?

앞에서는 실제 테스트와 운영에서 관측된 현상을 확인했다. 이제 V2에서 관리 건물·입주민·운영 데이터·장애 영향 범위가 커진 상황에 현재 구조를 적용한다.

### 5.1 하나의 Host 장애가 핵심 흐름 전체를 중단시킨다

현재 Nginx, Backend, MySQL, AI API, Embedding, Qdrant는 모두 하나의 EC2에 있다. EC2·OS·Docker Daemon·Host Network·EBS Mount 중 공통 계층에 문제가 발생하면, Container 재시작 정책은 해당 Host 밖에서 대체 실행 환경을 만들지 못한다.

```text
EC2 사용 불가
→ Nginx 요청 진입 불가
→ Backend 민원·대화 처리 불가
→ MySQL 운영 기록 조회·저장 불가
→ AI 연동 불가
```

V1에서는 이 중단이 영향을 주는 사용자와 건물 수가 작았다. V2에서는 같은 한 번의 장애가 여러 건물의 민원 접수·관리자 처리·입주민 문의에 동시에 영향을 준다. 사용자가 전화·문자로 되돌아가면 서비스 도입 가치자체가 낮아질 수 있다.

> **구조적 한계**
>
> Container 자동 재시작은 Process 장애의 복구 시간을 줄일 수 있지만, 단일 Host라는 공통 장애 지점을 제거하지는 못한다.

### 5.2 실행 단위와 확장 단위가 서비스 특성에 맞게 나뉘어 있지 않다

Backend, MySQL, AI API, Embedding은 부하의 원인과 확장 기준이 다르다.

| Workload | 확장을 판단할 신호 | 현재 구조의 한계 |
| --- | --- | --- |
| API Backend | 지속 RPS, p95, CPU·Memory, HikariCP 대기 | 수평 확장하려면 Host·Nginx·DB 연결 구조까지 함께 변경 |
| MySQL | Connection, Lock, Slow Query, Storage, Write 부하 | Compute Container와 같은 Host에 묶여 독립적 운영·복구 어려움 |
| AI API·Embedding | 모델 처리 시간, 대기열, Timeout, 동시성 | 자원 증가가 일반 API와 DB에 전파 |
| 문서 색인 | SQS 대기 작업, 최고 대기 시간, RunPod 동시 처리 | V1에서는 AI Process 내부 Background Task에 작업 수명이 묶임 |

Docker Compose에서도 하나의 Host 안에 Container를 추가로 실행하거나 Service를 분리할 수는 있다. 하지만 현재 운영 구조에서 Host 자원이 포화되면 같은 Host의 Container 수를 늘리는 것으로는 새로운 용량을 만들 수 없다. 또한 여러 Host에 Compose를 반복하려면 어떤 Service를 어느 Host에 얼마나 배치할지를 팀이 별도로 관리해야 한다.

### 5.3 다중 Backend에서 필요한 정상 실행 수와 배포 상태를 관리하지 않는다

Docker Compose의 현재 역할은 **현재 EC2에 정의된 Container를 기동**하는 것이다. V2에서 필요한 것은 **API Backend 정상 실행 수를 최소 2개로 유지**하고, 하나가 실패하면 다른 실행 단위가 요청을 계속 처리하는 동안 정상 수를 복구하는 것이다.

여러 EC2에 Compose를 배포하고 ALB를 연결하면 기술적으로 다중 Backend를 만들 수는 있다. 다만 다음은 Docker Compose와 ASG가 자동으로 결정해 주지 않는다.

- 새 EC2가 어떤 Backend Image SHA와 설정을 실행할지
- 배포 중 구·신 Container를 어떤 순서로 ALB에서 제외·등록할지
- 일부 Host에만 배포가 실패했을 때 버전 혼재를 어떻게 복구할지
- Host별 CPU·Memory 여유와 Container 배치 가능 수를 어떻게 판단할지
- Scale-in·배포 시 SSE 연결과 진행 중인 요청을 어떻게 종료할지

이 절차를 CI/CD와 Script로 직접 구현할 수는 있지만, Host와 Backend 수가 늘어날수록 팀이 유지해야 하는 자체 조정 시스템이 된다.

### 5.4 Process Memory에 있는 상태는 Backend를 늘리면 분리된다

현재 Backend의 일부 Rate Limit Counter와 같은 Process 상태는 하나의 Backend에서는 하나의 기준으로 동작한다. 하지만 V2에서 ALB가 요청을 두 개 이상의 API Task로 보내면, 각 Task의 Memory는 서로 공유되지 않는다.

```text
동일 사용자의 요청
├─ API Task A → Counter A
└─ API Task B → Counter B
```

이 상태에서는 사용자가 어느 Task로 전달되는지에 따라 Rate Limit 결과가 달라질 수 있다. V2에서 추가하는 SSE 실시간 알림도 이벤트를 생성한 Task와 사용자의 SSE 연결을 가진 Task가 다를 수 있어, Task 간 이벤트 전달 경로가 필요하다.

이는 Docker Compose의 결함이 아니라, 단일 Process를 다중 실행 환경으로 변경할 때 필수적으로 해결해야 할 Application 상태 분리 문제다. 다만 현재 Compose 구조를 그대로 복제하는 것만으로는 해결되지 않는다.

### 5.5 지속되어야 할 문서 작업의 수명이 AI Process에 묶여 있다

V1의 문서 색인은 Backend가 AI API에 요청하고 `202 Accepted`를 받은 뒤, AI API Process 내부 Background Task가 S3 다운로드·파싱·청킹·Embedding·Vector DB 저장을 수행한다.

이 방식은 HTTP 요청을 색인 완료까지 유지하지 않는 장점이 있다. 하지만 작업을 수행하는 AI Process가 종료되면, 완료되지 않은 작업을 다른 Process가 이어받거나 재시도할 작업 보관 경로가 명확하지 않다. `202 Accepted`도 색인 완료를 의미하지 않는다.

V2에서는 원본 문서와 색인 작업 상태를 AI Process의 수명과 분리해, 일시 실패·Process 종료·배포 후에도 작업을 완료 또는 실패 상태까지 추적할 수 있어야 한다.

### 5.6 Stateful Data와 Compute의 장애·배포 범위가 결합되어 있다

MySQL은 Backend와 동일한 EC2에서 실행되고, `/data/mysql`을 Container에 Mount한다. Container를 다시 만들어도 EBS 데이터는 유지될 수 있으므로 Container 교체가 즉시 데이터 유실을 의미하지는 않는다.

하지만 현재 구조에서는 다음이 하나의 운영 경계에 묶인다.

- EC2 장애와 Backend 중단
- MySQL Process 장애와 모든 운영 데이터 접근 중단
- EBS Mount·여유 공간·Backup·Restore 운영
- Application 배포와 Flyway Migration의 호환성
- Host 자원 포화가 MySQL 응답성에 미치는 영향

V2의 민원·처리 이력·대화·알림은 단순한 Cache가 아니라 건물 운영 기록이다. 따라서 Compute Task를 다시 시작하는 방식과 Database를 복구하는 방식을 분리하고, 백업 시점·복구 순서·전환 조건을 별도로 정의해야 한다.

### 5.7 Host가 늘어나면 운영 대상도 같이 늘어난다

현재 V1은 하나의 Host에 대해 다음을 운영한다.

- OS·Docker·Disk 상태
- Container 재시작 횟수·CPU·Memory
- CloudWatch Agent와 Host Systemd Timer
- Nginx·TLS 인증서
- ECR Login·Image 정리
- SSM 접근과 배포 명령
- `/opt/zipsai/.env` 및 서비스 설정
- `/data` Volume 용량·Mount·Backup

같은 Compose를 여러 EC2에 반복하면 사용 가능한 용량은 늘어나지만, OS Patch·Docker Version·Metric Collector·인증서·Disk·설정 일관성을 유지할 대상도 같이 늘어난다. 클라우드 담당자가 2명으로 늘어나더라도 관리 건물·데이터·기능의 증가와 같은 비율로 운영 인력을 늘릴 수는 없다.

Docker Compose의 단순성은 Host가 하나일 때 큰 장점이지만, 동일한 운영 책임을 여러 Host에 반복하면 팀의 수동 조정 부담으로 변할 수 있다.

### 5.8 Service별 최소 권한 경계를 더 잘게 나누기 어렵다

현재 Backend와 AI API는 EC2 Instance Role을 통해 S3에 접근하고, CD는 Parameter Store의 여러 서비스 Secret을 읽어 하나의 Host `/opt/zipsai/.env`를 재생성한다. Compose는 각 Service에 필요한 환경 변수만 넘기지만, IAM의 기본 실행 정체성과 Secret 저장 경계는 Host 단위에 가깝다.

이 구조는 하나의 Host를 운영할 때는 단순하지만, API Backend·Document Worker·Database가 서로 다른 AWS 자원에 접근하는 V2에서는 권한을 역할별로 분리하기 어렵다. V2에서는 API Task와 Worker Task의 IAM Role, Secret 조회 범위, Network 접근 대상을 실행 역할별로 나눌 필요가 있다.

---

## 6. Scale-Up이나 Compose 복제로 해결할 수 있는가?

현재 구조의 한계가 확인되었다고 바로 새로운 Container Orchestrator를 선택하지 않는다. 기존 구조를 최소 범위로 변경해 해결할 수 있는지 먼저 확인한다.

| 후보 | 해결할 수 있는 문제 | 남는 한계 | 현재 판단 |
| --- | --- | --- | --- |
| EC2 Scale-Up | CPU·Memory 여유 확보, 동일 구성의 일시적 용량 증가 | 단일 Host 장애, 배포 중단, Workload 간 자원 영향, DB·Compute 결합 | 단기 완화책은 될 수 있지만 V2 핵심 문제를 해결하지 못함 |
| Container Resource Limit | 하나의 Container가 Host 전체를 과도하게 점유하는 것을 일부 완화 | 제한을 낮게 주면 해당 기능이 먼저 실패하며, 새 Host 용량·대체 경로는 생기지 않음 | 국소 보호 설정이지 확장 구조는 아님 |
| AI 환경만 분리 | M8에서 관측된 AI→일반 API 자원 영향 축소 | Backend·MySQL 단일 Host, Backend 대체 실행 환경, 배포 중단은 유지 | V1 M12의 우선 개선으로는 타당하지만 V2 완성 구조로는 부족 |
| 같은 Compose를 여러 EC2에 복제 | Nginx·Backend의 대체 처리 경로 생성 가능 | MySQL·Qdrant까지 복제하면 상태가 나뉘고, Host별 버전·설정·배포 조정을 직접 구현 | 전체 Compose 복제는 적합하지 않음 |
| EC2 + ASG + Compose | Host 장애 시 EC2 수 복구, Backend 수평 확장 가능 | Container 정상 수·버전·배치·Rolling·Host OS 운영을 팀이 연결 | 기술적으로 가능하지만 성장 후 자체 운영 부담이 크다 |

EC2 Scale-Up은 실제 용량 부족이 확인될 때 의미 있는 대응이다. 하지만 V2에서 먼저 해결해야 할 문제는 평상시 RPS 처리량이 아니라, 하나의 실행 환경 장애와 배포가 핵심 흐름 전체를 중단시키는 구조이다. 따라서 사양만 높이는 방식은 핵심 요구사항을 충족하지 못한다.

또한 전체 Compose를 복제하면 불필요한 Stateful Service까지 복제된다. V2에서는 **Backend만 독립적으로 늘리고, MySQL·공용 상태·작업 Queue는 Backend 실행 환경 밖에 두는 구조**가 필요하다.

---

## 7. V2에서 어떤 구현 경계로 분리해야 하는가?

앞의 분석에서는 단순 Scale-Up과 전체 Compose 복제가 V2의 주요 문제를 함께 해결하지 못함을 확인했다. 따라서 V2 구현은 부하·상태·복구·배포 단위가 다른 구성요소를 다음과 같이 나눈다.

```mermaid
flowchart TB
    user[입주민 · 관리자]
    frontend[S3 Frontend]
    alb[ALB]
    api[ECS API Service<br/>최소 2 Tasks]
    mysql[(EC2 MySQL<br/>Primary · Replica)]
    redis[(Valkey<br/>공용 상태)]
    sqs[SQS Standard<br/>DLQ]
    s3[(S3 원본)]
    worker[Document Worker]
    ai[RunPod AI API]

    user --> frontend
    user --> alb --> api
    api --> mysql
    api --> redis
    api --> s3
    api -->|챗봇 요청| ai
    api -->|문서 색인 작업| sqs
    sqs --> worker
    worker --> ai
    worker --> mysql
```

이 Diagram에서 API Task 두 개는 하나의 ECS Service로 묶어 표현했다. 문서 작업을 SQS에 등록하는 구간은 흐름을 간단히 보이기 위해 축약했으며, 실제 구현에서는 MySQL Outbox와 Publisher를 통해 작업 등록을 보장한다.

| 구현 경계 | 분리 이유 | V2 기준 |
| --- | --- | --- |
| API Backend | 요청 처리·배포·수평 확장 단위 | ECS Fargate Service, 최소 2 Tasks |
| MySQL | 영구 운영 데이터의 보존·복구 단위 | EC2 MySQL Multi-AZ 비동기 복제 |
| 공용 상태 | 다중 API Task의 Rate Limit·SSE 이벤트 공유 | ElastiCache Serverless Valkey |
| 문서 작업 | HTTP·Process 수명과 작업 수명 분리 | MySQL Outbox + SQS Standard + Document Worker |
| AI 처리 | 일반 API Compute와 모델 Workload 분리 | RunPod AI API 연동 |
| 배포 | 단일 Container 교체 중단 해소 | ECS Rolling, Commit SHA Image |
| 개발 환경 | 팀의 빠른 통합 확인 유지 | 기존 V1 EC2·Docker Compose 활용 |

이 분리는 모든 구성요소를 무조건 관리형 서비스로 바꾸는 결정이 아니다. API Backend는 정상 실행 수·Rolling·Host 운영 부담을 줄이기 위해 Fargate로 분리하지만, MySQL은 비용과 학습·운영 목표를 고려해 EC2에서 직접 운영한다. Docker Compose는 개발·통합 확인의 단순한 실행 도구로 유지한다.

---

## 8. M13의 한계는 어떤 V2 구현 항목으로 연결되는가?

M13의 결론이 이후 구현에서 실제로 해결되는지 확인할 수 있도록, 각 한계를 V2 대응 구조와 검증 항목으로 연결한다.

| M13에서 확인한 한계 | V2 대응 | 구현 후 검증할 내용 |
| --- | --- | --- |
| 단일 Backend·Host 장애 | ALB + ECS API Service 최소 2 Tasks | Task 1개 종료 중에도 API 성공, Desired Count 자동 복구 |
| 배포 중 대체 Backend 부재 | ECS Rolling 배포 | 배포 중 정상 Task 2개 유지, ALB Drain, Circuit Breaker Rollback |
| AI·API·DB 자원 경합 | API·DB·AI 실행 환경 분리 | AI 부하 중 일반 API p95·오류율과 DB 지표 관측 |
| 단일 MySQL·수동 복구 한계 | MySQL Primary·Replica, Backup·Restore·Failover 절차 | 복제 상태, Primary 장애 전환, 백업 복구, RPO·RTO 측정 |
| Task별로 나뉘는 Rate Limit | Valkey Key·TTL Counter | 요청이 다른 Task로 분산되어도 동일 제한 결과 |
| Task 간 SSE 이벤트 전달 필요 | Valkey Pub/Sub + MySQL 알림 기록 | 이벤트 생성 Task와 연결 Task가 달라도 실시간 수신, 재연결 후 알림함 조회 |
| AI Process에 묶인 문서 작업 | MySQL Transactional Outbox + SQS + Worker | API·Publisher·Worker 종료 후 재시도, 중복 방어, DLQ, 최종 상태 |
| Host 수에 비례하는 운영 부담 | Fargate Task·Service 단위 운영 | Host Patch·Docker·Disk 운영 없이 Task 배포·교체 |
| Host 단위 IAM·Secret 경계 | ECS Task Role·Execution Role·Service별 Secret | API·Worker가 필요한 AWS 자원에만 접근, 불필요한 접근 거절 |

### V2 구현이 완료되었다고 판단할 수 있는 최소 조건

V2 자원이 생성되었다는 사실만으로 M13의 한계가 해결되었다고 판단하지 않는다. 최소한 다음 흐름을 실제로 검증해야 한다.

1. 정상 API Task 2개가 ALB 뒤에서 같은 요청을 처리한다.
2. API Task 1개를 종료해도 나머지 Task가 핵심 API를 계속 처리한다.
3. ECS Service가 종료된 Task를 대체해 최소 실행 수를 다시 만든다.
4. Rolling 배포 중 구·신 Task가 함께 실행되어도 API·DB·Event·Message 호환성이 유지된다.
5. 서로 다른 API Task를 거쳐도 Rate Limit과 SSE 이벤트가 일관되게 동작한다.
6. 문서 색인 중 Worker가 종료되어도 작업이 유실되지 않고 재시도 또는 DLQ로 종료된다.
7. MySQL 장애·오조작 시 정의한 Backup·Restore·Failover 절차를 통해 데이터를 복구할 수 있다.
8. 배포 실패 시 직전 ECS Task Definition Revision으로 되돌릴 수 있고, Database Migration·Queue·이미 완료된 AI 작업의 비자동 Rollback 범위는 별도로 식별된다.

---

## 9. 아직 구현·검증이 필요한 내용은 무엇인가?

이 문서는 현재 구조의 한계와 V2의 구현 방향을 연결하지만, 아래 값을 임의로 확정하지 않는다.

| 미확정·미검증 항목 | 후속 확인 방법 |
| --- | --- |
| API·Worker Task CPU·Memory | V2 Image 기동 실측과 부하 테스트 |
| API Auto Scaling 임계값·최대 Task 수 | 최소 2 Tasks 기준 지속 부하 검증 |
| SQS Visibility Timeout·`maxReceiveCount` | RunPod 색인 처리 시간·실패 유형 측정 |
| `PROCESSING` 작업의 만료·재선점 조건 | Worker 강제 종료·중복 전달 통합 테스트 |
| Rate Limit 대상·시간 창·허용 횟수 | 서비스 정책 합의 후 다중 Task 테스트 |
| SSE Heartbeat·재연결·유실 허용 범위 | 연결 단절·Task 교체·ALB Idle Timeout 테스트 |
| MySQL 실제 RPO·RTO | 복제 지연·Primary 중단·승격·연결 전환 훈련 |
| MySQL 용량·Connection 설정 | V1 데이터 용량·Slow Query·Lock·HikariCP 실측 |
| V1→V2 데이터 이전 중 중단 범위 | 이전 방식·점검 창·Rollback 절차 설계 |
| 월 실제 비용 | Terraform Plan·AWS Pricing·초기 관측값으로 재산정 |

특히 V2의 예상 RPS가 낮다는 이유로 Task 사양과 Scaling 기준을 추정해 확정하지 않는다. Task 수 `2`는 처리량보다 하나의 Backend 장애 중 대체 처리 경로를 유지하기 위한 최소 가용성 기준이다. 실제 사양과 최대 수는 구현 후 측정해야 한다.

---

## 10. 최종 판단

V1의 Docker Compose 구조는 작은 사용자 규모와 제한된 운영 인력 조건에서, 낮은 비용으로 전체 서비스를 빠르게 배포·운영하는 목적을 충족했다. Commit SHA Image, OIDC, SSM 배포, Health Check, 직전 정상 SHA Rollback과 같은 V1의 운영 원칙은 V2에서도 유지할 가치가 있다.

하지만 V1의 실제 부하 결과에서 AI·Embedding의 처리 부하가 일반 API의 응답성에도 영향을 줄 수 있음을 확인했고, Backend-only 경로에서는 단순한 Container 증설 전에 DB Connection 점유 원인을 먼저 확인해야 함을 확인했다. 또한 단일 EC2와 단일 Backend은 하나의 Host 장애·Container 교체·자원 포화가 핵심 사용자 흐름 전체에 영향을 주는 공통 장애 경계를 만든다.

EC2 사양만 높이면 단기 용량은 늘어나지만 단일 장애 지점과 배포 중단은 남는다. 같은 Compose를 여러 EC2에 복제하면 대체 경로를 만들 수는 있지만, Stateful Service의 분리, Host별 버전·설정, Rolling 배포, Container 배치와 용량 관리를 팀이 직접 연결해야 한다.

> **결정**
>
> Docker Compose는 V2에서 제거할 기술이 아니라, **개발·통합 확인 환경에서 단순한 서비스 실행 도구**로 계속 사용한다.
>
> 반면 성장한 Production에서는 API Backend·MySQL·AI Workload를 하나의 EC2에 함께 배치하는 구조를 유지하지 않는다. API Backend는 최소 두 개의 ECS Fargate Task로 분리하고, 운영 데이터·공용 상태·비동기 작업을 Backend 실행 환경 밖에서 독립적으로 운영한다.
>
> 이 결정은 평상시 RPS가 단일 EC2 처리량을 넘었기 때문이 아니라, 하나의 장애·배포·자원 문제의 영향 범위를 줄이고 서비스별로 독립적인 복구·확장 경로를 만들기 위한 선택이다.

### 얻은 것

- Backend 하나의 종료가 전체 API 중단으로 이어지지 않는 대체 처리 경로
- API·Database·AI·문서 작업을 서비스 특성에 맞게 복구·확장하는 구조
- Rolling 배포와 Task 정상 수 유지
- 다중 Backend에서 일관된 Rate Limit·SSE 이벤트 처리
- Process 종료 후에도 유지되는 문서 색인 작업과 상태
- API·Worker 역할별 IAM·Secret·Network 경계

### 수용하는 한계·Trade-off

- ECS Fargate는 평소 트래픽이 낮아도 최소 API Task 2개와 Worker Task를 유지하는 비용이 발생한다.
- Backend Compute는 단일 AZ 범위를 사용하므로, AZ 전체 장애에 대한 상시 무중단은 보장하지 않는다.
- MySQL을 EC2에서 직접 운영하므로 OS·Patch·Replication·Backup·Failover 책임은 팀에 남는다.
- Valkey·SQS·Outbox·Worker가 추가되어 시스템 구성요소와 장애 유형이 늘어난다.
- Rolling 배포로 Application 중단을 줄여도, Database Schema·Queue Message·이미 완료된 AI 결과는 Image Rollback만으로 되돌려지지 않는다.
- 최종 Task 사양·Scaling 임계값·Failover 시간은 설계 문서가 아니라 구현 후 테스트로 확정해야 한다.

