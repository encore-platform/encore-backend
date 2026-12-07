# Encore

콘서트 티켓팅 서비스입니다. 공연 조회, 대기열, 좌석 선택, 예매, 결제, 티켓 발급 기능을 제공하는 것을 목표로 합니다.

## 디렉터리 구조

```text
encore/
├── backend/   # Spring Boot 백엔드
├── frontend/  # React + TypeScript (추후 구성)
└── infra/     # Docker 및 인프라 설정 (추후 구성)
```

## 기술 스택 (Backend)

- Java 21
- Spring Boot 4.2 (Web MVC, Data JPA, Validation, Actuator)
- PostgreSQL
- Gradle (Groovy)
- Lombok

## 백엔드 패키지 구조

`com.encore` 아래에 도메인별 패키지를 둡니다.

| 패키지 | 설명 |
| --- | --- |
| `member` | 회원 |
| `concert` | 공연 |
| `session` | 공연 회차 |
| `seat` | 좌석 |
| `queue` | 예매 대기열 |
| `booking` | 예매 |
| `payment` | 결제 |
| `ticket` | 티켓 |
| `global` | 공통 설정, 예외 처리, 유틸리티 |

## 실행 방법

### 1. PostgreSQL 준비

로컬에 PostgreSQL을 실행하고 데이터베이스와 계정을 만듭니다. 기본 접속 정보는 다음과 같습니다.

| 항목 | 기본값 | 환경 변수 |
| --- | --- | --- |
| URL | `jdbc:postgresql://localhost:5432/encore` | `DB_URL` |
| 사용자 | `encore` | `DB_USERNAME` |
| 비밀번호 | `encore` | `DB_PASSWORD` |

Docker를 사용한다면 다음 명령으로 바로 띄울 수 있습니다.

```bash
docker run -d --name encore-postgres -p 5432:5432 \
  -e POSTGRES_DB=encore -e POSTGRES_USER=encore -e POSTGRES_PASSWORD=encore \
  postgres:17
```

### 2. 애플리케이션 실행

```bash
cd backend
./gradlew bootRun        # Windows: gradlew.bat bootRun
```

### 3. 동작 확인

```bash
curl http://localhost:8080/actuator/health
```

### 빌드 및 테스트

```bash
cd backend
./gradlew build
```
