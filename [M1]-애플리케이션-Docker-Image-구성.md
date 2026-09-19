# [M1] 애플리케이션 Docker Image 구성

Backend 실행 Image의 Build·실행 구성을 정리한다.

- [Backend Dockerfile](Backend-Dockerfile)

## 1. Backend Dockerfile

### 1.1. 구성 기준

| 항목 | 구성 |
| --- | --- |
| Java | 25 |
| Build 도구 | Gradle Wrapper (`gradlew`) |
| JAR Build 명령 | `./gradlew bootJar` |
| Build 결과물 | `build/libs/zipsai-0.0.1-SNAPSHOT.jar` |
| 실행 Port | `8080` |

JAR는 Dockerfile의 Builder 단계에서 생성한다. CI와 로컬에서 같은 Dockerfile을 사용하고, Gradle Wrapper를 기준으로 Build 환경을 통일한다.

### 1.2. Multi-stage Build 구성

Build에는 JDK·Gradle·소스 코드가 필요하고, 실행에는 JRE와 JAR만 필요하다. 따라서 Builder와 Runtime을 분리한다.

| 단계 | 구성 | 역할 |
| --- | --- | --- |
| Builder | Java 25 JDK, Gradle Wrapper, 소스 코드 | `bootJar`로 실행 가능한 JAR 생성 |
| Runtime | JRE, Builder에서 복사한 JAR | `java -jar /app/app.jar`로 Backend 실행 |

최종 Image는 Runtime 단계이며, Build 도구와 소스 코드는 포함하지 않는다.

### 1.3. Test 처리

Test는 CI의 별도 단계에서 수행하고, 통과한 경우에만 `docker build`를 실행하도록 정했다. Test 실패와 Image Build 실패를 구분하고, 동일한 Test를 반복하지 않기 위해서다.

Dockerfile에서는 `./gradlew bootJar -x test --no-daemon`으로 JAR를 생성한다. `-x test`는 이 Build에서 Test를 제외하는 옵션이며, Test는 CI에서 `./gradlew test`로 별도 실행한다.

```text
CI에서 Test → docker build로 JAR 생성 및 Runtime Image 구성 → ECR Push
```

CI에서 Test가 통과한 경우에만 Docker Image를 Build한다. Dockerfile에서는 Test를 중복 실행하지 않는다.

### 1.4. Build Context와 Cache

불필요한 파일을 복사하지 않고, Build에 필요한 파일과 의존성 Cache를 관리하도록 구성했다.

| 구성 | 선택한 이유 |
| --- | --- |
| Gradle 설정 → 의존성 다운로드 → 소스 코드 순서 | 소스만 변경되면 의존성 다운로드 Layer를 재사용 |
| Gradle Cache Mount | Build가 다시 실행되어도 다운로드한 의존성을 재사용 |
| 필요한 파일만 COPY하고 `.dockerignore` 적용 | Build 결과물, Git 정보, `.env` 등이 Build Context에 섞이지 않도록 제외 |
| 실행 JAR 파일명을 `zipsai-0.0.1-SNAPSHOT.jar`로 명시 | `plain.jar`나 다른 JAR가 잘못 포함되는 것을 방지 |