# Backend (apps/api) Commit History

> Source: `mortonCareer/bconnect` repository, `apps/api` path
> Period: 2026-02-09 ~ 2026-03-25
> Total commits: 100

---

## Summary

### Authors

| Author | Commits |
|--------|---------|
| fine-pine | 89 |
| Jangsu Son | 9 |
| Lee Song Mok | 2 |

### Commit Types

| Type | Count | Description |
|------|-------|-------------|
| chore | 34 | 설정, 빌드, 의존성 등 비기능 변경 |
| feat | 29 | 새로운 기능 추가 |
| refactor | 18 | 코드 리팩터링 |
| fix | 12 | 버그 수정 |
| test | 5 | 테스트 추가/수정 |
| docs | 1 | 문서 변경 |

### Commit Message Convention

```
<type>(<scope>): <subject>

<body>

Co-authored-by: ...
```

- **type**: `feat`, `fix`, `chore`, `refactor`, `test`, `docs`
- **scope**: 선택 사항 (`api`, `otp`, `career`, `infra`)
- **subject**: 소문자 시작, 명령형, 마침표 없음

### Package Structure (from commits)

```
so.morton.api
├── api.controller.v1          # REST Controller
│   ├── request/               # Request DTO
│   └── response/              # Response DTO
├── api.config/                # API 설정 (ControllerAdvice 등)
├── config/                    # App 설정 (AppProperties, EnvironmentValidator, MetricsConfig)
├── domain/                    # 도메인 서비스 계층
│   ├── chat/                  # Chat, ChatFinder, MessageFinder
│   ├── coworker/              # Coworker, CoworkerFinder, CoworkerService, CoworkerRequest, CoworkerRequestService
│   ├── credential/            # Credential, CredentialFinder, CredentialService
│   ├── member/                # Member, MemberFinder, MemberService, MemberExceptionCode
│   ├── post/                  # PostFinder, PostService
│   ├── profile/               # Profile, ProfileFinder, ProfileService, ProfileExceptionCode
│   └── task/                  # Task, TaskFinder, TaskService
├── support/                   # 공통 지원
│   ├── AuthExceptionCode      # 인증 예외 코드
│   ├── CommonExceptionCode    # 공통 예외 코드
│   ├── ExceptionCode          # 예외 코드 인터페이스
│   ├── CodeException          # 커스텀 예외
│   ├── auth/                  # Security 관련
│   │   ├── SecurityConfig
│   │   ├── User, UserService
│   │   ├── jwt/               # JWT 인증 (JwtProvider, JwtAuthenticationProvider, RefreshToken*)
│   │   └── otp/               # OTP 인증 (OtpService, SessionService, VerifyOtp*)
│   └── sms/                   # SMS 발송 (SmsProvider, SmsTemplate, LoggingSmsProvider)
└── storage/                   # 저장소 계층 (별도 모듈)
    ├── config/StorageJpaConfig
    ├── domain/
    │   ├── chat/              # ChatRepository, ParticipantRepository, MessageRepository
    │   ├── coworker/          # CoworkerEntity, CoworkerRepository, CoworkerRequestEntity, CoworkerRequestRepository
    │   ├── credential/        # CredentialEntity, CredentialRepository
    │   ├── member/            # MemberEntity, MemberRepository
    │   ├── otp/               # OtpEntity, OtpRepository
    │   ├── post/              # PostEntity, PostRepository
    │   ├── profile/           # ProfileEntity, ProfileRepository
    │   ├── session/           # SessionEntity, SessionRepository
    │   └── task/              # TaskEntity, TaskRepository
    ├── support/
    │   ├── Address            # 주소 Embeddable
    │   ├── BaseEntity         # 공통 엔티티 (auditing, soft delete)
    │   └── Regex              # 정규식 상수
    └── value/
        ├── CoworkerStatus
        ├── CredentialType
        ├── CredentialStatus
        ├── Role
        └── Trade
```

---

## Detailed Commit Log (Newest First)

---

### 2026-03-25

#### `f0241a3` chore: add cors pattern (#170) — *Lee Song Mok*

CORS 허용 패턴 추가.

**변경 파일:**
- `core/src/main/resources/application.yaml` (+1) — CORS 패턴 추가

---

### 2026-03-13

#### `1a55f32` fix(api): use sentry-spring-boot-4 for spring boot 4.x compatibility (#154) — *Jangsu Son*

sentry-spring-boot-starter-jakarta는 Spring Boot 3.x 전용. Spring Boot 4.x는 sentry-spring-boot-4 모듈 필요.

**변경 파일:**
- `core/build.gradle` (+1 -1) — sentry 의존성을 sentry-spring-boot-4로 변경

---

#### `7ee4696` fix(api): add sentry spring boot runtime SDK (#152) (#153) — *Jangsu Son*

Gradle plugin(io.sentry.jvm.gradle)은 빌드 타임 소스 업로드만 담당. 런타임 SDK(sentry-spring-boot-starter-jakarta)가 있어야 실제 에러를 캡처해서 Sentry로 전송 가능.

**변경 파일:**
- `core/build.gradle` (+1) — sentry-spring-boot-starter-jakarta 런타임 의존성 추가

---

#### `903649e` fix(api): skip sentry source upload when auth token is missing (#151) — *Jangsu Son*

SENTRY_AUTH_TOKEN은 CI에서만 사용 가능. includeSourceContext를 조건부로 설정하여 로컬 빌드에서 sentryUploadSourceBundleJava 실패 방지.

**변경 파일:**
- `core/build.gradle` (+1 -1) — sentry auth token 존재 여부에 따른 조건부 소스 업로드

---

### 2026-03-07

#### `2277003` chore: add batch fetch appconfig (#139) — *Lee Song Mok*

도메인 객체에 batch fetch 설정 추가. Hibernate 컬렉션 초기화 문제 해결.

**변경 파일:**
- `core/src/main/java/.../domain/post/Post.java` (+2) — batch fetch 어노테이션 추가
- `core/src/main/java/.../domain/profile/Profile.java` (+2) — batch fetch 어노테이션 추가
- `core/src/main/java/.../domain/task/Task.java` (+2) — batch fetch 어노테이션 추가
- `core/src/main/resources/application.yaml` (+1) — batch fetch 관련 설정
- `storage/src/main/java/.../domain/post/PostEntity.java` (+1) — 엔티티 매핑 업데이트
- `storage/src/main/java/.../domain/profile/ProfileEntity.java` (+1) — 엔티티 매핑 업데이트
- `storage/src/main/java/.../domain/task/TaskEntity.java` (+1) — 엔티티 매핑 업데이트

---

### 2026-03-06

#### `7111576` feat(api): add sentry error tracking (#131) — *Jangsu Son*

Sentry 에러 트래킹 통합. Gradle 플러그인으로 소스 컨텍스트 업로드. prod 환경 전용 설정.

**변경 파일:**
- `core/build.gradle` (+8) — sentry gradle plugin 및 의존성 추가
- `core/src/main/resources/application-prod.yaml` (+7 -1) — sentry dsn, traces-sample-rate 설정 (prod 전용)

---

### 2026-03-03

#### `3ce6548` fix(api): add deleted column for @SoftDelete on BaseEntity (#128) — *Jangsu Son*

모든 엔티티 테이블에 Hibernate @SoftDelete가 기대하는 `deleted` boolean 컬럼이 누락되어 PSQLException 발생.

**변경 파일:**
- `core/src/main/resources/schema.sql` (+9) — 각 테이블에 deleted 컬럼 추가 DDL

---

### 2026-03-02

#### `dc795cc` feat(api): enable actuator health endpoint with Railway healthcheck (#129) — *Jangsu Son*

Spring Boot Actuator로 /actuator/health 노출 (DB 상태 자동 포함). SecurityConfig에서 인증 없이 접근 허용. Railway healthcheck ON_FAILURE 재시작 정책 설정.

**변경 파일:**
- `core/src/main/java/.../support/auth/SecurityConfig.java` (+1) — /actuator/health permitAll 추가
- `core/src/main/resources/application.yaml` (+4) — actuator health endpoint 설정
- `railway.toml` (+2 -2) — healthcheck 및 restart policy 설정

---

### 2026-03-01

#### `b25acff` chore: unify method name — *fine-pine*

테스트 코드의 메서드 이름 통일.

**변경 파일:**
- `core/src/test/.../MemberControllerTest.java` (+17 -23) — 메서드명 통일 및 리팩터링
- `core/src/test/.../OtpControllerTest.java` (+3 -3) — 메서드명 통일
- `core/src/test/.../PostControllerTest.java` (+2 -2) — 메서드명 통일
- `core/src/test/.../TaskControllerTest.java` (+2 -2) — 메서드명 통일
- `core/src/test/.../ExceptionCodeTest.java` (+1 -1) — 메서드명 통일

---

#### `1726a1a` fix: unify variable name — *fine-pine*

Task 도메인의 변수명 통일. DDL/DML도 함께 수정.

**변경 파일:**
- `core/src/main/java/.../domain/task/Task.java` (+4 -4) — 변수명 변경
- `core/src/main/java/.../domain/task/TaskService.java` (+4 -4) — 변수명 변경
- `core/src/main/resources/data.sql` (+1 -1) — 변수명에 맞춰 DML 수정
- `core/src/main/resources/schema.sql` (+2 -2) — 변수명에 맞춰 DDL 수정

---

#### `8488705` Merge: branch 'main' into feat/sprint1.5-#99 — *fine-pine*

main 브랜치 병합. 다수의 충돌 해결 (REFERENCE.md, CreateTaskRequest, UpdateTaskRequest, TaskEntity, TaskRepository).

**주요 변경 파일 (22개):**
- `.claude/CLAUDE.md`, `ENV_VALIDATION.md` (삭제)
- `core/build.gradle` (+16 -5) — 의존성 대량 업데이트
- `config/AppProperties.java` (+24 -20) — 설정 구조 변경
- `config/CorsProperties.java` (삭제) — AppProperties로 통합
- `config/EnvironmentValidator.java` (+36 -13) — 검증 로직 확장
- `config/MetricsConfig.java` (삭제)
- `application-local.yaml` (신규), `application-test.yaml` (신규)
- `application.yaml` (+35 -7) — 프로필별 설정 분리
- `data.sql` (+85), `schema.sql` (+150) — DDL/DML 신규 추가
- `AppPropertiesTest.java` (+100) — 신규 테스트
- `Role.java` (+5 -2) — GUEST 역할 추가

---

#### `92336ef` fix: add semicolon in sql — *fine-pine*

SQL 파일의 세미콜론 누락 수정.

**변경 파일:**
- `core/src/main/resources/schema.sql` (+24 -24) — 세미콜론 추가

---

#### `6aff452` chore: add code reference guide — *fine-pine*

코드 참조 가이드 문서 추가 (1259줄). 에이전트 설정 업데이트.

**변경 파일:**
- `.claude/CLAUDE.md` (+8 -3) — 가이드 링크 추가
- `.claude/REFERENCE.md` (+1259) — 코드 참조 가이드 신규 생성
- `.claude/agents/architect.md` (+13) — 아키텍트 에이전트 설정 추가

---

#### `6076589` chore: remove application.properties — *fine-pine*

application.properties 파일 삭제 (yaml로 완전 이전).

**변경 파일:**
- `core/src/main/resources/application.properties` (삭제)

---

#### `e55c6dc` test: add ExceptionCodeTest — *fine-pine*

ExceptionCode 검증 테스트 추가 (62줄). 모든 예외 코드의 유효성 검사.

**변경 파일:**
- `core/src/test/.../support/ExceptionCodeTest.java` (+62) — 신규 테스트

---

#### `dbe5b10` fix: add validation logic and default value — *fine-pine*

ChatFinder 및 CoworkerRequestService에 유효성 검증 로직과 기본값 추가.

**변경 파일:**
- `core/src/main/java/.../domain/chat/ChatFinder.java` (+1 -1) — 기본값 추가
- `core/src/main/java/.../domain/coworker/CoworkerRequestService.java` (+2) — 유효성 검증 추가

---

#### `55a38ac` feat: add method security — *fine-pine*

컨트롤러에 메서드 수준 보안 추가 (@PreAuthorize 등).

**변경 파일:**
- `core/src/main/java/.../controller/v1/CredentialController.java` (+2) — 메서드 보안 어노테이션 추가
- `core/src/main/java/.../support/auth/SecurityConfig.java` (+2) — 메서드 보안 활성화

---

#### `32f1735` feat: validate update DTOs — *fine-pine*

Update 관련 Request DTO에 유효성 검증 어노테이션 추가.

**변경 파일:**
- `core/src/main/java/.../request/UpdateMemberRequest.java` (+4 -2) — 검증 어노테이션 추가
- `core/src/main/java/.../request/UpdatePostRequest.java` (+2 -1) — 검증 어노테이션 추가
- `core/src/main/java/.../request/UpdateProfileRequest.java` (+4 -3) — 검증 어노테이션 추가
- `core/src/main/java/.../request/UpdateTaskRequest.java` (+9 -7) — 검증 어노테이션 추가

---

#### `776b7e7` feat: change controller return type Entity to Long — *fine-pine*

컨트롤러 반환 타입을 Entity에서 Long(ID)으로 변경. 불필요한 엔티티 노출 방지.

**변경 파일:**
- `core/src/main/java/.../controller/v1/CoworkerRequestController.java` (+6 -4)
- `core/src/main/java/.../controller/v1/CredentialController.java` (+1 -1)
- `core/src/main/java/.../controller/v1/MemberController.java` (+2 -2)
- `core/src/main/java/.../controller/v1/PostController.java` (+2 -2)
- `core/src/main/java/.../controller/v1/ProfileController.java` (+2 -2)
- `core/src/main/java/.../controller/v1/TaskController.java` (+2 -2)

---

#### `b300e25` feat: optimize chat query — *fine-pine*

채팅 조회 쿼리 최적화. MessageRepository에 커스텀 쿼리 추가. 불필요한 메서드 제거.

**변경 파일:**
- `core/src/main/java/.../domain/chat/Chat.java` (+2 -2) — 도메인 모델 수정
- `core/src/main/java/.../domain/chat/ChatFinder.java` (+36 -30) — 조회 로직 최적화
- `core/src/main/java/.../domain/chat/MessageFinder.java` (−6) — 미사용 메서드 제거
- `storage/src/main/java/.../chat/MessageRepository.java` (+15 -3) — 최적화된 쿼리 추가
- `storage/src/main/java/.../chat/ParticipantRepository.java` (+2 -3) — 쿼리 수정

---

#### `3b47b63` refactor: update variable name — *fine-pine*

전체 도메인에 걸쳐 변수명 통일 (22개 파일). repository → 도메인별 구체 이름 등.

**변경 파일 (22개):**
- 모든 Controller, Service, Finder, Repository 파일의 변수명 일괄 변경
- `OtpService.java` (+15 -16), `SessionService.java` (+5 -6) 등
- `OtpEntity.java` (+2 -2) — 엔티티 필드명 변경

---

#### `980ddcc` feat: change credential entity not reusable — *fine-pine*

Credential 엔티티를 재사용 불가(immutable)로 변경. 삭제/재생성 API 제거.

**변경 파일:**
- `core/src/main/java/.../controller/v1/CredentialController.java` (−8) — 재사용 관련 API 제거
- `core/src/main/java/.../domain/credential/CredentialService.java` (+1 -13) — 재사용 로직 제거
- `storage/src/main/java/.../credential/CredentialEntity.java` (+1 -4) — reusable 필드 제거

---

#### `deec4c2` refactor: change method and parameter order — *fine-pine*

전체 컨트롤러/서비스의 메서드 순서 및 파라미터 순서 통일 (18개 파일). Request DTO 필드 순서 정리.

**변경 파일 (18개):**
- 모든 Controller (Coworker, CoworkerRequest, Credential, Member, Post, Profile, Task)
- 모든 Service (Member, Post, Profile, Task, Credential)
- `CreatePostRequest.java` (+6 -2) — 필드 순서 정리
- 테스트 파일 (Member, Post, Task ControllerTest)

---

### 2026-02-28

#### `b63a967` chore: update java version — *fine-pine*

Java 버전 업데이트.

**변경 파일:**
- `build.gradle` (+1 -1) — Java 버전 변경

---

#### `d4018c2` chore: config controller security — *fine-pine*

SecurityConfig에 컨트롤러별 접근 제어 규칙 추가.

**변경 파일:**
- `core/src/main/java/.../support/auth/SecurityConfig.java` (+6 -3) — URL 패턴별 권한 설정 추가

---

#### `30e9640` refactor: refactor task service — *fine-pine*

TaskService 리팩터링. CreateTaskRequest 필드 구조 변경.

**변경 파일:**
- `core/src/main/java/.../request/CreateTaskRequest.java` (+9 -7) — Request 필드 재구성
- `core/src/main/java/.../domain/task/TaskService.java` (+15 -20) — 서비스 로직 간소화

---

#### `8c084e0` refactor: refactor post service — *fine-pine*

PostService 리팩터링. 컨트롤러에서 불필요한 로직 제거.

**변경 파일:**
- `core/src/main/java/.../controller/v1/PostController.java` (+4 -11) — 컨트롤러 로직 단순화
- `core/src/main/java/.../request/UpdatePostRequest.java` (−3) — 불필요 필드 제거
- `core/src/main/java/.../domain/post/PostService.java` (+15 -22) — 서비스 로직 재구성

---

#### `e205fe0` feat: add credential controller — *fine-pine*

Credential CRUD 컨트롤러 신규 구현. Request/Response DTO 추가.

**변경 파일:**
- `core/src/main/java/.../controller/v1/CredentialController.java` (+71) — 신규 컨트롤러
- `core/src/main/java/.../request/CreateCredentialRequest.java` (+8) — 신규 Request DTO
- `core/src/main/java/.../response/CredentialResponse.java` (+30) — 신규 Response DTO
- `core/src/main/java/.../domain/credential/CredentialService.java` (+25 -38) — 서비스 리팩터링
- `storage/src/main/java/.../credential/CredentialEntity.java` (+2) — 매핑 추가

---

#### `df302c4` refactor: update profileFinder method name — *fine-pine*

ProfileFinder의 메서드명 변경. CoworkerRequestService, CoworkerService 내 호출부 반영.

**변경 파일:**
- `core/src/main/java/.../domain/coworker/CoworkerRequestService.java` (+4 -4)
- `core/src/main/java/.../domain/coworker/CoworkerService.java` (+2 -2)

---

#### `107a7ce` feat: add profile controller — *fine-pine*

Profile CRUD 컨트롤러 신규 구현. ProfileExceptionCode 추가. ProfileFinder/Service 확장.

**변경 파일:**
- `core/src/main/java/.../controller/v1/ProfileController.java` (+79) — 신규 컨트롤러
- `core/src/main/java/.../request/CreateProfileRequest.java` (+16) — 신규 Request DTO
- `core/src/main/java/.../request/UpdateProfileAboutRequest.java` (+5) — 신규 DTO
- `core/src/main/java/.../request/UpdateProfileRequest.java` (+14) — 신규 DTO
- `core/src/main/java/.../response/ProfileResponse.java` (+36) — 신규 Response DTO
- `core/src/main/java/.../domain/profile/ProfileExceptionCode.java` (+19) — 예외 코드 선언
- `core/src/main/java/.../domain/profile/ProfileFinder.java` (+29 -3) — 조회 메서드 확장
- `core/src/main/java/.../domain/profile/ProfileService.java` (+28 -20) — 서비스 로직 확장
- `storage/src/main/java/.../profile/ProfileEntity.java` (+5 -2) — 엔티티 매핑 추가

---

### 2026-02-27

#### `10fa375` refactor: split coworker and request domain — *fine-pine*

Coworker 도메인을 Coworker(확정된 협력관계)와 CoworkerRequest(요청)로 분리. 별도 Entity/Repository/Service 생성.

**변경 파일 (17개):**
- `core/src/main/java/.../controller/v1/CoworkerController.java` (+1 -28) — 요청 관련 로직 분리
- `core/src/main/java/.../controller/v1/CoworkerRequestController.java` (+54) — 신규 컨트롤러
- `core/src/main/java/.../response/CoworkerRequestResponse.java` (+18) — 신규 Response DTO
- `core/src/main/java/.../response/CoworkerResponse.java` (+4 -7) — 간소화
- `core/src/main/java/.../domain/coworker/Coworker.java` (+4 -7) — 도메인 분리
- `core/src/main/java/.../domain/coworker/CoworkerExceptionCode.java` (+5 -2) — 예외 코드 추가
- `core/src/main/java/.../domain/coworker/CoworkerFinder.java` (+9 -6) — 조회 로직 분리
- `core/src/main/java/.../domain/coworker/CoworkerRequest.java` (+18) — 신규 도메인 모델
- `core/src/main/java/.../domain/coworker/CoworkerRequestService.java` (+92) — 신규 서비스
- `core/src/main/java/.../domain/coworker/CoworkerService.java` (+2 -72) — 요청 로직 분리
- `storage/.../coworker/CoworkerEntity.java` (+7 -22) — 엔티티 간소화
- `storage/.../coworker/CoworkerRepository.java` (+4 -10) — 레포지토리 간소화
- `storage/.../coworker/CoworkerRequestEntity.java` (+32) — 신규 엔티티
- `storage/.../coworker/CoworkerRequestRepository.java` (+16) — 신규 레포지토리
- `storage/.../value/CoworkerStatus.java` (삭제) — 미사용 enum 제거
- `storage/.../value/CoworkerUtils.java` (삭제) — 미사용 유틸 제거

---

#### `c550913` feat: check user unique constraint — *fine-pine*

회원 등록 시 고유 제약 조건 검증 추가. MemberExceptionCode 신규 생성.

**변경 파일:**
- `core/src/main/java/.../request/UpdateMemberRequest.java` (+4 -2) — 검증 추가
- `core/src/main/java/.../domain/member/MemberExceptionCode.java` (+20) — 신규 예외 코드
- `core/src/main/java/.../domain/member/MemberService.java` (+9 -5) — 중복 검증 로직 추가

---

#### `12c6fb8` feat: implement coworker controller — *fine-pine*

Coworker CRUD 컨트롤러 신규 구현. CoworkerExceptionCode 추가.

**변경 파일:**
- `core/src/main/java/.../controller/v1/CoworkerController.java` (+70) — 신규 컨트롤러
- `core/src/main/java/.../request/CreateCoworkerRequest.java` (+7) — 신규 Request DTO
- `core/src/main/java/.../response/CoworkerResponse.java` (+21) — 신규 Response DTO
- `core/src/main/java/.../domain/coworker/CoworkerExceptionCode.java` (+21) — 신규 예외 코드
- `core/src/main/java/.../domain/coworker/CoworkerFinder.java` (+11 -21) — 조회 로직 개선
- `core/src/main/java/.../domain/coworker/CoworkerService.java` (+78 -29) — 서비스 확장
- `storage/.../coworker/CoworkerEntity.java` (+2 -4) — 엔티티 수정
- `storage/.../coworker/CoworkerRepository.java` (+9 -4) — 쿼리 메서드 추가
- `storage/.../value/CoworkerUtils.java` (+7) — 유틸 추가

---

#### `45949a0` feat: update entity requirements — *fine-pine*

엔티티 필드 요구사항 업데이트. CredentialType enum 확장, Address 구조 변경.

**변경 파일:**
- `core/src/main/java/.../domain/coworker/Coworker.java` (+2 -9) — 필드 정리
- `core/src/main/java/.../domain/credential/Credential.java` (+3) — 필드 추가
- `storage/.../coworker/CoworkerEntity.java` (+15 -16) — 매핑 수정
- `storage/.../coworker/CoworkerRepository.java` (+6 -3) — 쿼리 수정
- `storage/.../credential/CredentialEntity.java` (+4) — 필드 추가
- `storage/.../member/MemberEntity.java` (+2 -2) — 필드 수정
- `storage/.../post/PostEntity.java` (+1 -2) — 매핑 수정
- `storage/.../support/Address.java` (+6 -3) — Embeddable 구조 변경
- `storage/.../value/CoworkerStatus.java` (+1 -2) — enum 수정
- `storage/.../value/CredentialType.java` (+24 -3) — 자격증 타입 대폭 확장

---

#### `6c00b94` refactor: implement soft delete using @SoftDelete annotation — *fine-pine*

기존 수동 soft delete를 Hibernate `@SoftDelete` 어노테이션으로 대체. BaseEntity에서 status 필드 제거, deleted boolean 사용. 모든 Finder/Repository에서 status 필터 조건 제거.

**변경 파일 (15개):**
- 모든 Finder (Chat, Message, Credential, Member, Post, Profile, Task) — status 조건 제거
- 모든 Repository — status 기반 쿼리 제거
- `BaseEntity.java` (+3 -6) — @SoftDelete 적용, status 필드 제거

---

### 2026-02-26

#### `927ee37` feat: add co-worker, credential service — *fine-pine*

Coworker/Credential 서비스 계층 신규 구현. ProfileService도 추가.

**변경 파일:**
- `core/src/main/java/.../domain/coworker/CoworkerFinder.java` (+40) — 신규 조회 서비스
- `core/src/main/java/.../domain/coworker/CoworkerService.java` (+68) — 신규 비즈니스 서비스
- `core/src/main/java/.../domain/credential/CredentialFinder.java` (+31) — 신규 조회 서비스
- `core/src/main/java/.../domain/credential/CredentialService.java` (+95) — 신규 비즈니스 서비스
- `core/src/main/java/.../domain/profile/ProfileService.java` (+71) — 신규 프로필 서비스

---

#### `ff61495` feat: add co-worker, credential repository — *fine-pine*

Coworker/Credential JPA 레포지토리 추가.

**변경 파일:**
- `storage/.../coworker/CoworkerRepository.java` (+16) — 신규 레포지토리
- `storage/.../credential/CredentialRepository.java` (+10) — 신규 레포지토리

---

#### `e440c4b` feat: add co-worker, credential domain — *fine-pine*

Coworker/Credential 도메인 모델 추가.

**변경 파일:**
- `core/src/main/java/.../domain/coworker/Coworker.java` (+28) — 신규 도메인 모델
- `core/src/main/java/.../domain/credential/Credential.java` (+27) — 신규 도메인 모델

---

#### `522fd93` feat: add co-worker, credential entity — *fine-pine*

Coworker/Credential JPA 엔티티 및 관련 enum 추가.

**변경 파일:**
- `storage/.../coworker/CoworkerEntity.java` (+50) — 신규 엔티티
- `storage/.../credential/CredentialEntity.java` (+46) — 신규 엔티티
- `storage/.../value/CoworkerStatus.java` (+7) — 신규 enum
- `storage/.../value/CredentialStatus.java` (+7) — 신규 enum
- `storage/.../value/CredentialType.java` (+7) — 신규 enum

---

#### `06d01e3` refactor: extract resolving logic profile id by member id — *fine-pine*

Task.foremanId를 profileId로 변경. ProfileFinder에 memberId → profileId 변환 로직 추가. PostService에서 프로필 조회 로직 추출.

**변경 파일:**
- `core/src/main/java/.../response/TaskResponse.java` (+2 -2) — foremanId → profileId
- `core/src/main/java/.../domain/post/PostService.java` (+11 -16) — 프로필 조회 위임
- `core/src/main/java/.../domain/profile/ProfileFinder.java` (+5 -2) — memberId→profileId 변환
- `core/src/main/java/.../domain/task/Task.java` (+2 -2) — foremanId → profileId
- `core/src/main/java/.../domain/task/TaskService.java` (+11 -6) — 프로필 조회 위임
- `storage/.../task/TaskEntity.java` (+3 -3) — 컬럼명 변경

---

#### `e14f958` refactor: replace BaseEntity.status to deleted — *fine-pine*

BaseEntity의 EntityStatus enum 기반 상태 관리를 boolean deleted로 교체. 모든 Finder/Repository에서 status 대신 deleted 사용.

**변경 파일 (16개):**
- 모든 Finder (Chat, Message, Member, Post, Profile, Task) — status → deleted
- 모든 Repository — 쿼리 조건 변경
- `BaseEntity.java` (+3 -4) — deleted 필드로 변경
- `storage/.../value/EntityStatus.java` (삭제)

---

#### `af11a41` test: add Member, Post, Task controller test — *fine-pine*

Member, Post, Task 컨트롤러 통합 테스트 추가 (총 666줄).

**변경 파일:**
- `core/src/test/.../controller/v1/MemberControllerTest.java` (+192) — 신규 테스트
- `core/src/test/.../controller/v1/PostControllerTest.java` (+228) — 신규 테스트
- `core/src/test/.../controller/v1/TaskControllerTest.java` (+246) — 신규 테스트

---

#### `71f2b83` feat: add Member, Post, Task controller — *fine-pine*

Member, Post, Task CRUD 컨트롤러 및 Response DTO 추가.

**변경 파일:**
- `core/src/main/java/.../controller/v1/MemberController.java` (+53) — 신규 컨트롤러
- `core/src/main/java/.../controller/v1/PostController.java` (+69) — 신규 컨트롤러
- `core/src/main/java/.../controller/v1/TaskController.java` (+69) — 신규 컨트롤러
- `core/src/main/java/.../response/MemberResponse.java` (+30) — 신규 Response DTO
- `core/src/main/java/.../response/PostResponse.java` (+28) — 신규 Response DTO
- `core/src/main/java/.../response/TaskResponse.java` (+39) — 신규 Response DTO
- `core/src/main/java/.../support/auth/SecurityConfig.java` (+1) — URL 패턴 추가

---

#### `06ba851` feat: add Task.foremanId and check ownership — *fine-pine*

Task에 foremanId(현장소장) 필드 추가. Post/Task 서비스에 소유권 검증 로직 추가.

**변경 파일:**
- `core/src/main/java/.../request/CreatePostRequest.java` (−1) — 필드 제거
- `core/src/main/java/.../domain/member/MemberService.java` (+1 -1) — 소유권 검증
- `core/src/main/java/.../domain/post/PostService.java` (+12 -4) — 소유권 검증 추가
- `core/src/main/java/.../domain/task/Task.java` (+2 -1) — foremanId 추가
- `core/src/main/java/.../domain/task/TaskService.java` (+12 -3) — 소유권 검증 추가
- `storage/.../task/TaskEntity.java` (+5 -1) — foremanId 컬럼 추가

---

#### `573b6e1` chore: add log level in exception code — *fine-pine*

ExceptionCode 인터페이스에 로그 레벨 필드 추가. AuthExceptionCode, CommonExceptionCode에 로그 레벨 지정. ControllerAdvice에서 로그 레벨별 출력.

**변경 파일:**
- `core/src/main/java/.../api/controller/ApiControllerAdvice.java` (+7 -5) — 레벨별 로깅
- `core/src/main/java/.../support/AuthExceptionCode.java` (+12 -10) — 로그 레벨 추가
- `core/src/main/java/.../support/CommonExceptionCode.java` (+9 -7) — 로그 레벨 추가
- `core/src/main/java/.../support/ExceptionCode.java` (+2) — logLevel 메서드 추가

---

### 2026-02-25

#### `e4f72ba` chore: setup sql app config by profiles — *fine-pine*

프로필별 SQL 설정 분리. application-local.yaml에 SQL 초기화 설정 추가.

**변경 파일:**
- `core/src/main/java/.../config/EnvironmentValidator.java` (+1) — 검증 추가
- `core/src/main/resources/application-local.yaml` (+8) — SQL 초기화 설정
- `core/src/main/resources/application.yaml` (+4 -3) — 공통 설정 조정
- `storage/.../task/TaskRepository.java` (−1) — 미사용 import 제거

---

#### `7b4ac20` refactor: move api controller advice — *fine-pine*

ApiControllerAdvice의 패키지 위치 변경 (api.controller → api.config).

**변경 파일:**
- `core/src/main/java/.../api/config/ApiControllerAdvice.java` (renamed, +1 -1)

---

#### `84053b0` chore: remove MetricsConfig — *fine-pine*

MetricsConfig 클래스 삭제 (27줄).

**변경 파일:**
- `core/src/main/java/.../config/MetricsConfig.java` (삭제, −27)

---

#### `bb7e746` chore: ddl and init data — *fine-pine*

DDL(schema.sql, 150줄)과 초기 데이터(data.sql, 85줄) 추가.

**변경 파일:**
- `core/src/main/resources/data.sql` (+85) — 초기 데이터
- `core/src/main/resources/schema.sql` (+150) — 테이블 DDL

---

#### `36b6d14` refactor: change task field name — *fine-pine*

Task 엔티티 필드명 변경. Request DTO, 서비스, 엔티티 일괄 수정.

**변경 파일:**
- `core/src/main/java/.../request/CreateTaskRequest.java` (+2 -2)
- `core/src/main/java/.../request/UpdateTaskRequest.java` (+2 -2)
- `core/src/main/java/.../domain/task/Task.java` (+4 -4)
- `core/src/main/java/.../domain/task/TaskService.java` (+4 -4)
- `core/src/main/java/.../support/auth/jwt/RefreshTokenAuthenticationFilter.java` (+1 -1)
- `storage/.../task/TaskEntity.java` (+8 -8)

---

#### `d558d24` chore: add local jwt and disable socketio — *fine-pine*

로컬 환경용 JWT 설정 추가. Socket.IO 의존성 비활성화.

**변경 파일:**
- `core/build.gradle` (+2 -2) — socket.io 의존성 비활성화
- `core/src/main/resources/application-local.yaml` (+5 -1) — JWT 로컬 설정 추가

---

#### `d8bb729` chore: change db from mysql to postgresql — *fine-pine*

데이터베이스를 MySQL에서 PostgreSQL로 전환.

**변경 파일:**
- `core/build.gradle` (+2 -2) — mysql → postgresql 드라이버 변경
- `core/src/main/resources/application-local.yaml` (+1 -2) — PostgreSQL URL 형식
- `core/src/main/resources/application-test.yaml` (+1 -1) — testcontainer PostgreSQL
- `core/src/main/resources/application.yaml` (+1 -1) — dialect 변경

---

#### `3d7c8d6` chore: disabled aws — *fine-pine*

AWS 관련 의존성 및 설정 비활성화.

**변경 파일:**
- `core/build.gradle` (+5 -5) — AWS 의존성 주석 처리
- `core/src/main/java/.../config/EnvironmentValidator.java` (+1 -9) — AWS 검증 제거
- `core/src/main/resources/application.yaml` (+8 -7) — AWS 설정 제거

---

#### `589c81f` docs: remove ENV_VALIDATION (code instead) — *fine-pine*

환경변수 유효성 검증 문서를 삭제하고 코드로 대체.

**변경 파일:**
- `ENV_VALIDATION.md` (삭제, −178)

---

#### `6787d50` test: add test for AppProperties — *fine-pine*

AppProperties 설정 바인딩 테스트 개선.

**변경 파일:**
- `core/src/test/.../config/AppPropertiesTest.java` (+56 -28) — 테스트 케이스 확장
- `core/src/test/.../support/auth/otp/SessionServiceTest.java` (+1 -1) — 테스트 수정

---

#### `d7d413e` chore: 임시 AuthenticationToken 생성을 위한 Role.GUEST 추가 — *fine-pine*

**변경 파일:**
- `storage/.../value/Role.java` (+1) — GUEST 역할 추가

---

#### `4f92ffc` chore: validate appconfig and env vars — *fine-pine*

AppProperties 구조 변경 (CorsProperties 통합). EnvironmentValidator 검증 로직 대폭 확장. JwtProvider 설정 외부화 반영.

**변경 파일 (8개):**
- `ENV_VALIDATION.md` (+102 -51) — 문서 업데이트
- `config/AppProperties.java` (+24 -20) — 설정 구조 변경
- `config/CorsProperties.java` (삭제) — AppProperties로 통합
- `config/EnvironmentValidator.java` (+43 -13) — 검증 로직 확장
- `config/MetricsConfig.java` (−5) — 미사용 코드 제거
- `support/auth/SecurityConfig.java` (+4 -4) — AppProperties 기반으로 변경
- `support/auth/jwt/JwtProvider.java` (+12 -14) — 외부 설정 참조로 변경
- `AppPropertiesTest.java` (+72) — 신규 테스트

---

#### `98df46c` chore: jwt 설정 외부화 — *fine-pine*

JWT 관련 하드코딩 설정을 application.yaml로 이동.

**변경 파일:**
- `core/src/main/resources/application.properties` (삭제)
- `core/src/main/resources/application.yaml` (+5) — JWT 설정 추가

---

#### `ce08cd5` chore: remove application-test.yamp in test module — *fine-pine*

test 모듈의 중복 설정 파일 제거. core 모듈의 application-test.yaml로 통합.

**변경 파일:**
- `core/src/main/resources/application-test.yaml` (+5 -1) — 설정 통합
- `core/src/test/resources/application-test.yaml` (삭제, −11)

---

#### `f4533f9` chore: update role enum — *fine-pine*

Role enum 값 업데이트.

**변경 파일:**
- `storage/.../value/Role.java` (+5 -3) — enum 값 변경

---

#### `20c7284` chore: add aws and testcontainer dependencies — *fine-pine*

AWS SDK 및 Testcontainers 의존성 추가.

**변경 파일:**
- `core/build.gradle` (+14 -3) — 의존성 추가

---

#### `6ec9740` chore: config app properties by profiles — *fine-pine*

프로필별 설정 파일 분리 (local, test, prod).

**변경 파일:**
- `core/src/main/resources/application-local.yaml` (+9) — 로컬 설정 신규
- `core/src/main/resources/application-prod.yaml` (+1 -2) — 프로덕션 설정 수정
- `core/src/main/resources/application-test.yaml` (+3) — 테스트 설정 신규
- `core/src/main/resources/application.yaml` (+28 -7) — 공통 설정 확장

---

#### `1519e9a` chore: add code reference doc — *fine-pine*

REFERENCE.md 코드 참조 문서 추가 (1126줄).

**변경 파일:**
- `.claude/CLAUDE.md` (+1) — 참조 링크 추가
- `.claude/REFERENCE.md` (+1126) — 코드 참조 가이드 신규

---

### 2026-02-20

#### `5f521ac` feat(career): connect frontend auth API (#93) — *Jangsu Son*

프론트엔드 인증 API 연동. User→Member 전환. CORS에 Vercel 프리뷰 도메인 추가.

**변경 파일 (API 관련만):**
- `config/CorsProperties.java` (+3 -1) — 허용 도메인 확장
- `support/auth/SecurityConfig.java` (+1) — 패턴 추가
- `application.yaml` (+3) — Vercel 도메인 추가

---

### 2026-02-19

#### `21d1e85` fix: exclude SystemMetricsAutoConfiguration bean conflict (#91) — *Jangsu Son*

Spring Boot 4.0에서 @ConditionalOnMissingBean이 processorMetrics에 없어 Bean 이름 충돌 발생. auto-config를 excludeName으로 제외.

**변경 파일:**
- `core/src/main/java/.../ApiApplication.java` (+1 -1) — @SpringBootApplication exclude 추가

---

#### `822ac3b` fix: graceful degradation for ProcessorMetrics in container environment (#90) — *Jangsu Son*

컨테이너(cgroup v2)에서 ProcessorMetrics Bean 생성 시 크래시 발생. try-catch로 감싸서 실패 시 no-op MeterBinder로 대체.

**변경 파일:**
- `core/build.gradle` (+3) — micrometer 의존성 추가
- `core/src/main/java/.../config/MetricsConfig.java` (+32) — 신규 graceful degradation 설정
- `core/src/main/resources/application-prod.yaml` (−9) — 기존 metrics 설정 제거

---

### 2026-02-18

#### `a11e299` fix: railway process metrics issues — *fine-pine*

Railway 환경에서 프로세스 메트릭 관련 이슈 수정.

**변경 파일:**
- `core/src/main/resources/application.yaml` (+6) — 메트릭 설정 추가

---

### 2026-02-16

#### `761c2ec` refactor: split member class to member and profile — *fine-pine*

Member 클래스를 Member(계정 정보)와 Profile(프로필 정보)로 분리. ProfileEntity/Repository 신규 생성.

**변경 파일 (10개):**
- `request/RegisterMemberRequest.java` (+1 -13) — 프로필 관련 필드 제거
- `request/UpdateMemberRequest.java` (+1 -12) — 프로필 관련 필드 제거
- `domain/member/Member.java` (+1 -27) — 프로필 필드 분리
- `domain/member/MemberService.java` (+8 -20) — 프로필 로직 분리
- `domain/profile/Profile.java` (+44) — 신규 도메인 모델
- `domain/profile/ProfileFinder.java` (+21) — 신규 조회 서비스
- `storage/.../member/MemberEntity.java` (+2 -51) — 프로필 컬럼 제거
- `storage/.../profile/ProfileEntity.java` (+66) — 신규 엔티티
- `storage/.../profile/ProfileRepository.java` (+13) — 신규 레포지토리
- `SessionServiceTest.java` (−3) — 불필요 import 제거

---

#### `38927be` chore: update trade enum — *fine-pine*

Trade(직종) enum 값 대폭 확장.

**변경 파일:**
- `storage/.../value/Trade.java` (+33 -17) — 직종 목록 확장

---

#### `a9a65c2` chore: update refresh token api endpoint — *fine-pine*

Refresh token API 엔드포인트 경로 변경.

**변경 파일:**
- `support/auth/jwt/RefreshTokenAuthenticationFilter.java` (+1 -1) — URL 패턴 변경

---

#### `6e9bf04` refactor: introduce dto class in security filter and handlers — *fine-pine*

Security 필터/핸들러에서 사용하는 DTO를 별도 클래스로 추출. 가독성 및 타입 안전성 향상.

**변경 파일 (11개):**
- `controller/v1/OtpController.java` (+2 -2)
- `request/RegisterMemberRequest.java` (+15 -8) — DTO 구조 변경
- `request/SendCodeRequest.java` (renamed, +1 -1) — 이름 변경
- `request/VerifyCodeRequest.java` (+15) — 신규 DTO
- `response/RefreshTokenResponse.java` (+3) — 신규 Response DTO
- `response/VerifyOtpLoginResponse.java` (+11) — 신규 Response DTO
- `response/VerifyOtpSignupResponse.java` (+10) — 신규 Response DTO
- `RefreshTokenAuthenticationSuccessHandler.java` (+2 -4)
- `VerifyOtpAuthenticationFilter.java` (+4 -4)
- `VerifyOtpAuthenticationSuccessHandler.java` (+4 -15)
- `OtpControllerTest.java` (+4 -4)

---

### 2026-02-15

#### `f6a35e4` chore: add signup exception code — *fine-pine*

회원가입 관련 예외 코드 추가. JwtAuthenticationProvider 에러 처리 개선.

**변경 파일:**
- `support/AuthExceptionCode.java` (+3 -1) — 회원가입 예외 코드 추가
- `support/auth/jwt/JwtAuthenticationProvider.java` (+8 -3) — 에러 처리 개선
- `support/auth/jwt/JwtProvider.java` (−1) — 미사용 코드 제거

---

#### `49a2ca6` feat: reimplement session service — *fine-pine*

SessionService 재구현. 세션 생성/검증/갱신 로직 변경. SessionEntity 확장.

**변경 파일:**
- `support/auth/SecurityConfig.java` (+2 -2) — 설정 변경
- `support/auth/jwt/RefreshTokenAuthenticationSuccessHandler.java` (+11 -11) — 세션 갱신 로직
- `support/auth/otp/SessionService.java` (+49 -16) — 재구현
- `SessionServiceTest.java` (+31 -5) — 테스트 확장
- `storage/.../session/SessionEntity.java` (+10 -1) — 필드 추가

---

#### `26257e4` feat: introduce signup token and update method name — *fine-pine*

Signup token 개념 도입. OTP 검증 후 회원가입용 토큰 발급. OtpService 대폭 리팩터링. SmsTemplate 추가.

**변경 파일 (12개):**
- `controller/v1/OtpController.java` (+6 -3) — signup token 반환
- `response/SendOtpResponse.java` (+5) — 신규 DTO
- `otp/OtpAuthenticationProvider.java` (+1 -1) — 메서드명 변경
- `otp/OtpService.java` (+40 -28) — signup token 로직 추가
- `otp/VerifyOtpAuthenticationFilter.java` (+2 -7) — 필터 간소화
- `otp/VerifyOtpAuthenticationSuccessHandler.java` (+27 -23) — signup/login 응답 분기
- `sms/SmsTemplate.java` (+11) — 신규 SMS 템플릿
- `OtpControllerTest.java` (+2 -2), `OtpAuthenticationProviderTest.java` (+3 -3)
- `OtpServiceTest.java` (+14 -17) — 테스트 업데이트
- `storage/.../otp/OtpEntity.java` (+26 -9) — 필드 확장
- `storage/.../otp/OtpRepository.java` (+2) — 쿼리 메서드 추가

---

#### `e487095` chore: add guide in CLAUDE.md — *fine-pine*

**변경 파일:**
- `.claude/CLAUDE.md` (+3 -1) — 에이전트 가이드 추가

---

#### `a6eb6cd` chore: add auditing — *fine-pine*

JPA Auditing 활성화. BaseEntity에 createdAt/updatedAt 자동 관리.

**변경 파일:**
- `storage/.../config/StorageJpaConfig.java` (+2) — @EnableJpaAuditing 추가
- `storage/.../support/BaseEntity.java` (+2 -1) — auditing 어노테이션 추가

---

#### `1fdb51e` chore: update api path — *fine-pine*

API 엔드포인트 경로 변경.

**변경 파일:**
- `controller/v1/OtpController.java` (+1 -1) — 경로 변경
- `support/auth/jwt/RefreshTokenAuthenticationFilter.java` (+1 -1) — 경로 변경
- `support/auth/otp/VerifyOtpAuthenticationFilter.java` (+2 -2) — 경로 변경
- `OtpControllerTest.java` (+4 -4) — 테스트 경로 수정

---

### 2026-02-13

#### `a551ea6` refactor: remove unused code and use regex pattern — *fine-pine*

미사용 코드 정리: JwtProvider의 불필요 메서드, Otp 도메인 클래스, UsernamePasswordAuthenticationSuccessHandler 삭제. DTO와 필터에 정규식 패턴 적용.

**변경 파일:**
- `request/SendOtpRequest.java` (+7 -1) — 정규식 검증 추가
- `UsernamePasswordAuthenticationSuccessHandler.java` (삭제, −56)
- `support/auth/jwt/JwtProvider.java` (+7 -29) — 미사용 메서드 제거
- `support/auth/otp/Otp.java` (삭제, −33) — 미사용 도메인 삭제
- `otp/VerifyOtpAuthenticationFilter.java` (+16 -2) — 정규식 검증 추가

---

#### `ef11705` refactor: use object mapper as singleton — *fine-pine*

ObjectMapper를 SecurityConfig에서 싱글톤 Bean으로 관리. 핸들러/필터에서 DI로 주입.

**변경 파일:**
- `support/auth/SecurityConfig.java` (+8 -13) — ObjectMapper Bean 등록 및 주입
- `RefreshTokenAuthenticationSuccessHandler.java` (+3 -3) — ObjectMapper DI
- `VerifyOtpAuthenticationFilter.java` (+2 -2) — ObjectMapper DI
- `VerifyOtpAuthenticationSuccessHandler.java` (+3 -3) — ObjectMapper DI
- `OtpControllerTest.java` (+1 -1) — 테스트 수정

---

#### `b5ac5d0` feat: encrypt refresh token — *fine-pine*

Refresh token 저장 시 암호화 처리. SessionService에 암호화/복호화 로직 추가.

**변경 파일:**
- `support/auth/jwt/JwtAuthenticationProvider.java` (+1 -1) — 암호화된 토큰 사용
- `support/auth/otp/SessionService.java` (+9 -6) — 암호화/복호화 로직 추가
- `SessionServiceTest.java` (+9) — 암호화 테스트 추가
- `storage/.../session/SessionEntity.java` (+1 -1) — 암호화 필드 타입 변경
- `storage/.../session/SessionRepository.java` (−2) — 미사용 쿼리 제거

---

### 2026-02-12

#### `2ca1f5d` chore: add exception handler and stack tracer — *fine-pine*

ControllerAdvice에 예외 핸들러 추가. CodeException에 스택 트레이스 기능 추가.

**변경 파일:**
- `api/controller/ApiControllerAdvice.java` (+9) — 예외 핸들러 추가
- `support/CodeException.java` (+6 -1) — 스택 트레이스 기능

---

#### `cbf024c` refactor: add test util functions — *fine-pine*

테스트 유틸리티 추가. CodeExceptionAssert, TestUtils 신규 생성.

**변경 파일:**
- `OtpControllerTest.java` (+7 -9) — 유틸 사용으로 리팩터링
- `support/CodeExceptionAssert.java` (+32) — 신규 테스트 유틸
- `support/TestUtils.java` (+24) — 신규 테스트 유틸
- `OtpServiceTest.java` (+15 -28) — 유틸 사용으로 리팩터링

---

#### `c5128cf` chore: adjust the tone and manner of messages — *fine-pine*

예외 코드 메시지 톤앤매너 조정.

**변경 파일:**
- `support/AuthExceptionCode.java` (+3 -3) — 메시지 수정
- `support/CommonExceptionCode.java` (+2 -2) — 메시지 수정
- `ApiApplicationTests.java` (+2) — 테스트 수정

---

#### `c1c251a` test: add Otp & Session test — *fine-pine*

OTP 및 Session 관련 테스트 대폭 추가/개선. 기존 OtpTest 삭제 후 재작성.

**변경 파일:**
- `OtpControllerTest.java` (+27 -8) — 테스트 확장
- `OtpAuthenticationProviderTest.java` (+37 -22) — 테스트 재작성
- `OtpServiceTest.java` (+52 -33) — 테스트 재작성
- `OtpTest.java` (삭제, −36) — 기존 테스트 삭제
- `SessionServiceTest.java` (+22 -25) — 테스트 재작성

---

#### `66e6328` chore: remove app properties test — *fine-pine*

AppPropertiesTest 삭제 (117줄). 설정 변경에 따른 테스트 제거.

**변경 파일:**
- `config/AppPropertiesTest.java` (삭제, −117)

---

#### `a797b98` chore: add test guide to agents — *fine-pine*

에이전트(coder, designer)에 테스트 가이드 추가.

**변경 파일:**
- `.claude/agents/coder.md` (+5)
- `.claude/agents/designer.md` (+8 -2)

---

### 2026-02-11

#### `b2c8e06` fix: check session only for refresh token — *fine-pine*

세션 검증을 refresh token 사용 시에만 수행하도록 변경. 에러 정보 보존 수정.

**변경 파일:**
- `config/EnvironmentValidator.java` (−2) — 불필요 검증 제거
- `support/auth/jwt/JwtAuthenticationProvider.java` (+1 -1) — 조건부 세션 검증
- `support/auth/jwt/JwtProvider.java` (+2 -6) — 코드 간소화

---

#### `aef2c46` fix: prevent brute-force — *fine-pine*

OTP brute-force 공격 방지 로직 추가.

**변경 파일:**
- `support/auth/otp/OtpService.java` (+1) — 시도 횟수 제한 추가

---

#### `2b40f5a` feat: invalidate otp after verify — *fine-pine*

OTP 검증 후 즉시 무효화. AuthExceptionCode 재구성.

**변경 파일:**
- `support/AuthExceptionCode.java` (+9 -8) — 예외 코드 재구성
- `support/auth/otp/OtpService.java` (+12 -5) — OTP 무효화 로직
- `support/auth/otp/SessionService.java` (+1 -1) — 메서드 수정
- `storage/.../otp/OtpEntity.java` (+4) — verified/invalidated 필드 추가
- `storage/.../session/SessionRepository.java` (+1 -1) — 쿼리 수정

---

### 2026-02-10

#### `ee8cd77` chore: add exception code and config security — *fine-pine*

AuthExceptionCode 추가. SecurityConfig 대폭 확장 (29줄 추가).

**변경 파일:**
- `core/build.gradle` (+1) — 의존성 추가
- `support/AuthExceptionCode.java` (+2 -1) — 예외 코드 추가
- `support/auth/SecurityConfig.java` (+29 -9) — 필터 체인 설정 확장

---

#### `335c928` feat: add sms interface — *fine-pine*

SMS 발송 인터페이스 추가. LoggingSmsProvider로 개발 환경 대응.

**변경 파일:**
- `support/sms/LoggingSmsProvider.java` (+17) — 개발용 SMS 프로바이더 (로그 출력)
- `support/sms/SmsProvider.java` (+5) — SMS 인터페이스

---

#### `3165394` test: otp send and verify — *fine-pine*

OTP 전송/검증 테스트 추가. 컨트롤러, AuthenticationProvider, Service, 도메인 테스트.

**변경 파일:**
- `OtpControllerTest.java` (+79) — 신규 컨트롤러 테스트
- `OtpAuthenticationProviderTest.java` (+118) — 신규 Provider 테스트
- `OtpServiceTest.java` (+11 -8) — 서비스 테스트 확장
- `OtpTest.java` (+36) — 신규 도메인 테스트
- `SessionServiceTest.java` (+72) — 신규 세션 서비스 테스트

---

#### `626a847` feat: implement session check when using refresh token — *fine-pine*

Refresh token 사용 시 세션 유효성 검증 추가.

**변경 파일:**
- `support/auth/jwt/JwtAuthenticationProvider.java` (+7) — 세션 검증 로직 추가
- `storage/.../session/SessionRepository.java` (+1 -1) — 쿼리 수정

---

#### `a8f7ad5` feat: implement otp verify — *fine-pine*

OTP 검증 전체 구현. Otp 도메인, OtpAuthenticationProvider, VerifyOtpAuthenticationSuccessHandler 추가. SessionService 신규.

**변경 파일 (10개):**
- `support/auth/User.java` (+1 -1) — 필드 수정
- `support/auth/UserService.java` (+6) — 사용자 조회 로직 추가
- `support/auth/otp/Otp.java` (+33) — 신규 도메인 모델
- `support/auth/otp/OtpAuthenticationProvider.java` (+58) — 신규 인증 Provider
- `support/auth/otp/OtpService.java` (+25 -20) — 검증 로직 추가
- `support/auth/otp/SessionService.java` (+36) — 신규 세션 서비스
- `otp/VerifyOtpAuthenticationFilter.java` (+11 -15) — 필터 리팩터링
- `otp/VerifyOtpAuthenticationSuccessHandler.java` (+80) — 신규 성공 핸들러
- `storage/.../otp/OtpEntity.java` (+19 -5) — 엔티티 확장
- `storage/.../otp/OtpRepository.java` (+1 -1) — 쿼리 수정

---

#### `0b9a261` refactor: move send otp logic from filter to controller base — *fine-pine*

OTP 전송 로직을 Security Filter에서 Controller로 이동. SendOtpAuthenticationFilter 삭제.

**변경 파일:**
- `controller/v1/OtpController.java` (+25) — 신규 컨트롤러
- `request/SendOtpRequest.java` (+5) — 신규 Request DTO
- `otp/OtpAuthenticationToken.java` (−8) — 토큰 간소화
- `otp/SendOtpAuthenticationFilter.java` (삭제, −53) — 필터 삭제
- `storage/.../session/SessionEntity.java` (+14 -1) — 엔티티 확장

---

### 2026-02-09

#### `1f43aea` feat(otp): implement OtpService send and verify business logic — *fine-pine*

OtpService 핵심 비즈니스 로직 구현 (전송/검증). 테스트 171줄.

**변경 파일:**
- `support/auth/otp/OtpService.java` (+75) — 신규 서비스
- `OtpServiceTest.java` (+171) — 신규 테스트

---

#### `2081e2d` refactor: externalize cors configurations to properties — *fine-pine*

CORS 설정을 코드에서 프로퍼티로 외부화. CorsProperties 클래스 추가. Regex 상수 클래스 추가.

**변경 파일:**
- `config/CorsProperties.java` (+14) — 신규 CORS 설정 클래스
- `UsernamePasswordAuthenticationSuccessHandler.java` (+1) — import 수정
- `storage/.../support/Regex.java` (+8) — 신규 정규식 상수

---

#### `27f3c13` chore: add package-lock.json — *fine-pine*

기타 설정 변경. .gitignore 업데이트, StorageJpaConfig 스캔 경로 수정.

**변경 파일:**
- `.claude/settings.local.json` (+4 -1) — 설정 변경
- `core/src/test/resources/application-test.yaml` (+3) — 테스트 설정 추가
- `storage/.../config/StorageJpaConfig.java` (+2 -2) — 스캔 경로 수정
- `storage/.../member/MemberEntity.java` (+1) — 필드 추가

---

#### `daa5682` feat: declare AuthExceptionCode — *fine-pine*

인증 관련 예외 코드 선언. ExceptionCode 인터페이스 구현.

**변경 파일:**
- `support/AuthExceptionCode.java` (+21) — 신규 예외 코드 enum

---

#### `06d1b36` feat: add role — *fine-pine*

Role enum에 역할 추가.

**변경 파일:**
- `storage/.../value/Role.java` (+6 -2) — FOREMAN, WORKER 등 역할 추가

---

## Development Timeline

### Phase 1: 초기 설정 및 인증 기반 (2026-02-09 ~ 2026-02-10)
- Role, AuthExceptionCode 선언
- CORS 설정 외부화 (CorsProperties)
- OTP 서비스 구현 (send, verify) + 테스트
- OTP → Controller 패턴 전환 (Filter에서 이동)
- Session 기반 refresh token 검증
- SMS 인터페이스 (SmsProvider + LoggingSmsProvider)

### Phase 2: 인증 강화 및 안정화 (2026-02-11 ~ 2026-02-16)
- Brute-force 방지 (OTP 시도 횟수 제한)
- OTP 1회 사용 후 무효화
- Refresh token 암호화
- ObjectMapper 싱글톤 패턴
- 미사용 코드 정리 (Otp 도메인, UsernamePasswordAuthenticationSuccessHandler 등)
- Exception handler + stack tracer
- Signup token 도입 (OTP 검증 → signup token → 회원가입)
- Session 서비스 재구현
- Member/Profile 분리 (계정 정보 vs 프로필 정보)
- Security 필터/핸들러 DTO 클래스 추출
- Trade enum 확장

### Phase 3: 도메인 구현 Sprint (2026-02-25 ~ 2026-03-01)
- 인프라 전환: MySQL → PostgreSQL, AWS 비활성화
- 프로필별 설정 분리 (local, test, prod)
- DDL/DML 작성 (schema.sql 150줄, data.sql 85줄)
- Soft Delete: EntityStatus → deleted boolean → @SoftDelete 어노테이션 (3단계 진화)
- Member, Post, Task 컨트롤러 + 테스트 (666줄)
- Co-worker 도메인 전체 구현 (Entity → Repository → Finder → Service → Controller)
- Credential 도메인 전체 구현
- Coworker/CoworkerRequest 분리 (요청 vs 확정 관계)
- Profile 컨트롤러 + ExceptionCode
- 컨트롤러 반환 타입 Entity → Long 변경
- DTO 유효성 검증 추가
- Method Security 추가
- Chat 쿼리 최적화
- 전체 변수명/메서드 순서 통일 리팩터링

### Phase 4: 운영 안정화 (2026-03-02 ~ 2026-03-25)
- Actuator health endpoint + Railway healthcheck
- Sentry error tracking (Gradle plugin + prod 전용)
- @SoftDelete deleted 컬럼 DDL 누락 수정
- Spring Boot 4.x Sentry 호환성 (sentry-spring-boot-4 모듈)
- Batch fetch 설정 (N+1 방지)
- CORS 패턴 추가

---

## Key Architectural Decisions

| Decision | Commit | Detail |
|----------|--------|--------|
| DB 전환 | `d8bb729` | MySQL → PostgreSQL |
| Soft Delete 1단계 | `e14f958` | EntityStatus enum → boolean deleted |
| Soft Delete 2단계 | `6c00b94` | Hibernate `@SoftDelete` 어노테이션 도입 |
| Soft Delete 3단계 | `3ce6548` | DDL에 deleted 컬럼 추가 (누락 수정) |
| Member/Profile 분리 | `761c2ec` | 계정 정보(Member)와 프로필 정보(Profile) 분리 |
| Coworker/Request 분리 | `10fa375` | 협력 요청(Request)과 확정된 관계(Coworker) 분리 |
| OTP Filter→Controller | `0b9a261` | OTP 전송을 Security Filter에서 Controller로 이동 |
| Signup Token | `26257e4` | OTP 검증 → signup token 발급 → 회원가입 2단계 |
| Refresh Token 암호화 | `b5ac5d0` | DB 저장 시 암호화 |
| ObjectMapper 싱글톤 | `ef11705` | SecurityConfig에서 Bean으로 관리 |
| Spring Boot 4.x | `1a55f32` | sentry-spring-boot-4 모듈 사용 |
| Error Tracking | `7111576` | Sentry 통합 (prod 환경 전용) |
| Health Check | `dc795cc` | Actuator + Railway healthcheck (ON_FAILURE restart) |
| 설정 외부화 | `4f92ffc` | CorsProperties → AppProperties 통합, JWT 설정 외부화 |
| 프로필별 설정 | `6ec9740` | application-{local,test,prod}.yaml 분리 |

---

## Tech Stack (from commits)

- **Framework**: Spring Boot 4.x (Java)
- **Database**: PostgreSQL (initially MySQL)
- **ORM**: Hibernate (with @SoftDelete, JPA Auditing)
- **Auth**: JWT + OTP (SMS) + Session-based refresh token + Signup token
- **Security**: Spring Security (Filter chain, Method Security)
- **Monitoring**: Sentry (error tracking), Spring Boot Actuator (health)
- **Testing**: JUnit, Testcontainers (PostgreSQL)
- **Infra**: Railway (hosting, healthcheck), AWS (비활성화)
- **CI/CD**: GitHub Actions
- **SMS**: SmsProvider interface + LoggingSmsProvider (dev)
