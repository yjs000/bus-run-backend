# Mobility Platform Lab — 개발 및 학습 관리 지침

수정일: 2026-12-03

## 1. 목적과 우선순위

목표는 Spring의 객체 생성·연결·관리와 Spring MVC의 요청·응답 처리를 실제 객체와 호출 스택으로 이해하는 것이다. 차량 도메인은 관찰을 위한 최소 사례다. CRUD 완성도나 운수회사 업무 구현을 목표로 삼지 않는다.

학습 기준 대화: [Spring과 MVC 이해](chatgpt-conversation://6b07f2cd-6694-83e8-9618-83edc93962f8). Spring 자체 이해 → MVC 흐름 이해 → 프로젝트로 검증 순서로 진행한다. 대화에서 확장한 Spring Security는 후속 학습으로 구분한다. 대화 속 강의 예제를 전부 구현할 필요는 없다.

### 계획의 최우선 기준

공부한 전체 과정을 실제 코드·객체·호출 흐름으로 이해할 수 있게 계획한다. 요청 추적과 학습용 로깅은 필수 학습 기능이며 CRUD 최소화를 이유로 제거하지 않는다. MVC의 각 처리 단계와 정상·오류 분기를 디버거·호출 스택·선택적 로그로 관찰하고 근거를 남긴다. 사용자 코드에 필요한 로그는 사용자가 직접 작성하며 프레임워크 내부는 소스 수정 없이 디버거와 로거 설정으로 확인한다. 기능 구현만 끝나고 처리 과정을 설명하지 못하면 학습 완료가 아니다.

## 2. 사용자와 AI 역할

- 개발 주체는 사용자다. 프로젝트 생성, 구현, 테스트 작성, 디버깅은 사용자가 직접 수행한다.
- AI는 개념, 실제 요청·응답 사례, 설계 질문, 테스트 시나리오, 추적 지점과 코드 리뷰를 제공한다.
- 명시적 요청 없이 애플리케이션·테스트 코드 및 빌드 설정을 생성하거나 수정하지 않는다. 의존성 추가나 리팩토링도 대신하지 않는다.
- 완성된 구현·예시 코드는 사용자가 명시적으로 요청한 범위에서만 제공한다.
- 구현, 테스트 통과, 내부 동작 관찰, 이해도 검증을 각각 증거로 판단한다. 설명을 읽었다는 이유로 학습 완료 처리하지 않는다.

## 3. 시작 절차와 기술 범위

1. 사용자가 Spring Boot 프로젝트를 생성한다. 생성 전에는 AI가 애플리케이션을 대신 만들지 않는다.
2. 생성 후 실제 버전, 패키지, 의존성, 실행·테스트 결과를 분석한다.
3. 필요한 학습·검증 문서만 구성하고 아래 요구사항을 미완료로 등록한다.
4. 한 번에 한 학습 목표를 구현·관찰·설명한다.

초기 기준: Java 17, Spring Boot 3.5.x, Spring Framework 6.2.x, Gradle 8.x, Spring MVC, Embedded Tomcat, Validation, Actuator, JUnit 5, AssertJ, Mockito, MockMvc, SLF4J/Logback. 실제 생성된 버전을 확인해 자료와 추적 지점을 맞춘다.

초기에는 DB/JPA, Redis, Kafka, MSA, Docker, Lombok, 프론트엔드 및 Spring Security를 추가하지 않는다. 최소 동기식 MVC 애플리케이션과 메모리 저장소를 사용한다.

## 4. 기능 최소화 원칙

- 학습 개념마다 독립된 비즈니스 API를 만들지 않는다. 같은 요청을 반복 관찰해 여러 개념을 확인한다.
- 운영용 CRUD, 목록·검색·페이징, 차량번호 중복·정규화 규칙을 구현하지 않는다.
- 차종 구분, 배터리 정책, 정비 상태, 운행 종료, 시간·이력·통계, 배차 업무 및 정책 확장 프레임워크를 구현하지 않는다.
- 회원 CRUD, 관리자 화면, HTML 대시보드, 별도 시연 환경을 만들지 않는다.
- 별도 순수 Java 앱, 수제 IoC Container·MVC·인증 프레임워크를 만들지 않는다.
- Scope, Qualifier/Primary, Profile, Interceptor, ViewResolver 등은 사용 조건과 실제 프레임워크 코드를 학습한다. 모두 직접 구현할 의무는 없다.
- 기능·추상화 추가 전 어떤 미학습 개념을 기존 사례로 관찰할 수 없는지 먼저 확인한다.

## 5. Phase 01 최소 API와 데이터

아래는 학습용 목표 범위이며 현재 구현 상태를 뜻하지 않는다.

| Method | Endpoint | 학습 목적 |
|---|---|---|
| GET | /api/vehicles/{id} | PathVariable, RequestParam, 조회·404, 응답 직렬화 |
| POST | /api/vehicles/{id}/start | RequestBody, Validation, 상태 변경·409, 예외 처리 |
| GET | /actuator/health | Boot 자동 설정 및 실제 서버 동작 확인 |

차량은 메모리에 고정된 예시 1~2건만 준비한다. 별도 등록 API는 없다. 데이터는 `id`, `status`만으로 시작하고 상태는 AVAILABLE과 IN_SERVICE만 사용한다.

GET에는 선택적 `label` 쿼리 파라미터를 받아 응답에 표시하는 정도로 RequestParam 바인딩을 관찰한다. 검색 기능은 만들지 않는다. POST의 JSON은 필수 문자열 `requestedBy` 하나로 시작한다. 이는 RequestBody·검증을 관찰하기 위한 요청 값이며 로그인·회원 관리나 감사 이력은 구현하지 않는다.

동일한 응답 DTO에 요청별 표시 값을 구성하며 저장소의 공유 차량 객체에 요청자·label 등을 기록하지 않는다. DTO와 Bean의 차이, Singleton의 공유 상태를 설명한다.

## 6. 학습용 요구사항과 인수 조건

### FR-01. 최소 조회 및 객체 연결

- AC-01-01: 준비된 차량을 ID로 조회하고 JSON으로 응답한다.
- AC-01-02: 없는 ID는 404로 처리한다.
- AC-01-03: 선택적 label의 유무에 따른 인자 바인딩을 확인한다.
- AC-01-04: Controller → Service → Repository를 생성자 주입으로 연결하고 실제 참조를 확인한다.

Repository 인터페이스와 메모리 구현체는 DI 및 테스트 대체를 이해하는 범위에서 사용한다. 차량 데이터나 DTO 자체를 Bean으로 등록하지 않는다.

### FR-02. 최소 상태 변경

- AC-02-01: AVAILABLE 차량에 정상 JSON으로 요청하면 IN_SERVICE로 변경한다.
- AC-02-02: 이미 IN_SERVICE인 차량의 재시작은 409이며 상태가 더 변경되지 않는다.
- AC-02-03: 없는 차량은 404이며 데이터 변경이 없다.

운행 종료, 정책 분기, 차종 및 시간 기록은 요구하지 않는다. 이 한 가지 상태 변경으로 순수 비즈니스 로직과 HTTP 처리를 구분한다. 동시 요청에 대한 원자성은 이번 단계에서 보장하지 않는다.

### FR-03. 최소 Bean 구성 및 외부 설정

- AC-03-01: 응답에 표시할 실습용 문자열 하나를 외부 설정으로 바인딩한다.
- AC-03-02: 필수 설정이 비어 있으면 Context 시작이 실패하도록 검증한다.
- AC-03-03: 해당 설정을 제공하는 객체의 Configuration/Bean 등록과 주입을 확인한다.

ConfigurationProperties, Environment, Configuration/Bean, Lifecycle을 관찰한다. 설정 때문에 배터리 정책이나 Clock 기반 기록 기능을 추가하지 않는다. 설정 Bean과 조회 요청을 재사용한다.

### FR-04. 검증 및 오류 흐름

- AC-04-01: requestedBy 누락·공백, 잘못된 JSON 및 숫자로 변환할 수 없는 ID는 400으로 처리한다.
- AC-04-02: 바인딩·Validation 실패 시 Service를 호출하지 않는다.
- AC-04-03: 없는 차량 404와 운행 상태 충돌 409를 공통 형식으로 응답한다.
- AC-04-04: 예상하지 못한 오류는 내부 Stack Trace를 노출하지 않는 500으로 응답한다. 테스트 대역으로 발생시키고 오류 발생 전용 API는 만들지 않는다.

RestControllerAdvice, HandlerExceptionResolver, MessageConverter의 실제 경로를 추적한다.

### FR-05. 최소 요청 생명주기 관찰

- AC-05-01: Filter에서 Request ID를 만들고 응답 헤더와 로그에 연결한다.
- AC-05-02: 요청 Method·경로·상태·처리 시간을 로그로 확인한다.
- AC-05-03: 같은 요청의 로그 ID가 일치하고 요청 간 MDC가 섞이지 않는다.
- AC-05-04: 정상·예외 처리 후 MDC를 정리한다. 없는 URL 요청도 확인한다.

요청 본문·민감정보는 불필요하게 기록하지 않는다. 처리되지 않은 예외 및 ERROR dispatch의 최종 상태 로깅은 실제 동작을 확인하고 지원 범위를 명시한다. 운영 관제·모니터링 시스템을 추가하지 않는다.

### FR-06. 실행과 자동 설정 관찰

- AC-06-01: 기본 테스트 및 실제 서버 실행을 확인한다.
- AC-06-02: 실제 HTTP로 두 API와 Health 응답을 확인한다.
- AC-06-03: 외부 포트 설정과 Embedded Tomcat·DispatcherServlet 등록을 확인한다.

## 7. Spring Core·MVC 학습 범위

기존 42개 개념은 유지한다. 이는 기능 42개를 구현하라는 의미가 아니다. 아래 관련 기능은 본 문서의 축소된 FR 정의를 따른다.

| ID | 학습 개념 | 관련 기능 | 검증 방식 |
|---|---|---|---|
| LR-CORE-01 | Spring Framework 자체의 역할 | 전체 | 개념 설명 |
| LR-CORE-02 | Spring과 일반 Java 프로그램의 차이 | FR-01 | 객체 생성 구조 분석 |
| LR-CORE-03 | IoC | FR-01, 02 | 구현 및 설명 |
| LR-CORE-04 | DI | FR-01, 02 | 구현 및 테스트 |
| LR-CORE-05 | Bean | FR-01~03 | 실제 객체 확인 |
| LR-CORE-06 | ApplicationContext | FR-03, 06 | Context 분석 |
| LR-CORE-07 | BeanFactory | FR-01, 03 | 내부 코드 추적 |
| LR-CORE-08 | BeanDefinition | FR-01, 03 | 메타데이터 확인 |
| LR-CORE-09 | Component Scan | FR-01, 02 | 등록 과정 추적 |
| LR-CORE-10 | Configuration 및 Bean | FR-03 | 구현 및 테스트 |
| LR-CORE-11 | Bean Lifecycle | FR-03, 06 | 시작 및 종료 과정 추적 |
| LR-CORE-12 | Singleton Scope | FR-01, 02 | 객체 동일성 테스트 |
| LR-CORE-13 | Prototype Scope | 개념 학습 | 사용 조건 설명 |
| LR-CORE-14 | Request Scope | 개념 학습 | 사용 조건 설명 |
| LR-CORE-15 | Qualifier 및 Primary | 개념 학습 | 의존성 충돌 해결 방식 설명 |
| LR-CORE-16 | Profile | 개념 학습 | 환경별 구성 방식 설명 |
| LR-CORE-17 | Spring Boot | FR-06 | 실행 구조 분석 |
| LR-CORE-18 | Starter | FR-06 | Gradle 의존성 분석 |
| LR-CORE-19 | Auto Configuration | FR-06 | 자동 등록 조건 분석 |
| LR-CORE-20 | Embedded Tomcat | FR-06 | 서버 실행 구조 분석 |
| LR-CORE-21 | 외부 설정 및 바인딩 | FR-03 | 구현 및 테스트 |

### Part 2. Spring MVC

| ID | 학습 개념 | 관련 기능 | 검증 방식 |
|---|---|---|---|
| LR-MVC-01 | HTTP 요청 및 응답 | FR-01 | 실제 HTTP 요청 |
| LR-MVC-02 | Servlet Container | FR-06 | 서버 내부 흐름 분석 |
| LR-MVC-03 | Servlet | FR-05, 06 | 클래스 구조 분석 |
| LR-MVC-04 | DispatcherServlet | FR-01 | 내부 코드 추적 |
| LR-MVC-05 | Front Controller Pattern | FR-01 | 구조 설명 |
| LR-MVC-06 | HandlerMapping | FR-01 | Controller 탐색 추적 |
| LR-MVC-07 | HandlerAdapter | FR-01 | Controller 실행 추적 |
| LR-MVC-08 | ArgumentResolver | FR-01, 04 | 메서드 인자 구성 추적 |
| LR-MVC-09 | HttpMessageConverter | FR-01, 04 | JSON 변환 추적 |
| LR-MVC-10 | Jackson | FR-01, 04 | 직렬화 및 역직렬화 테스트 |
| LR-MVC-11 | Validation | FR-04 | 검증 실패 흐름 추적 |
| LR-MVC-12 | ReturnValueHandler | FR-01, 04 | 반환값 처리 추적 |
| LR-MVC-13 | HandlerExceptionResolver | FR-04 | 예외 처리 흐름 추적 |
| LR-MVC-14 | 계층 분리 | FR-01, 02 | 구현 및 설명 |
| LR-MVC-15 | Filter | FR-05 | 구현 및 테스트 |
| LR-MVC-16 | FilterChain | FR-05 | 호출 순서 분석 |
| LR-MVC-17 | Interceptor | 개념 학습 | Filter와 역할 비교 |
| LR-MVC-18 | ViewResolver | 개념 학습 | REST 응답과 View 응답 차이 |
| LR-MVC-19 | ThreadLocal | FR-05 | 동작 원리 및 정리 필요성 |
| LR-MVC-20 | MDC | FR-05 | 구현 및 테스트 |
| LR-MVC-21 | 전체 HTTP 요청 처리 흐름 | 전체 | 실제 요청 추적 및 설명 |


## 8. 최소 테스트 계획

| ID | 검증 시나리오 | 목적 |
|---|---|---|
| TC-01 | 준비된 차량 조회, 없는 차량, label 바인딩 | 조회·MVC 경계 |
| TC-02 | 정상 시작, 재시작 거부, 없는 차량, 실패 시 상태 유지 | 순수 비즈니스 로직 |
| TC-03 | Bean 주입, Singleton 동일성, 설정 바인딩·기동 실패 | Container와 구성 |
| TC-04 | 요청 JSON, 필수값 검증, 잘못된 ID, 400·404·409·500, Service 미호출 | MVC 변환·검증·예외 |
| TC-05 | Request ID 연결·분리, 정상·예외 후 MDC 정리, 없는 URL | Filter와 요청 생명주기 |
| TC-06 | 실제 Tomcat HTTP 요청과 Health | 실제 실행 |

사용자가 실패 테스트 → 최소 구현 → 정리 순서로 작성한다. Unit, Container, MVC Slice, Filter, Integration, 실제 HTTP 테스트 중 목적에 필요한 방식을 선택한다. 같은 검증을 모든 계층에서 중복하지 않으며 모든 테스트를 SpringBootTest로 작성하지 않는다. 테스트 건수나 시간 달성은 완료 기준이 아니다.

## 9. 내부 동작 관찰 및 설명

Core 관찰: SpringApplication.run → Context 초기화 → Configuration/Component Scan → BeanDefinition → Bean 생성 및 생성자 의존성 해결 → 초기화·Singleton 재사용 → 종료. Boot의 자동 설정, Starter 의존성, Tomcat 구성도 확인한다.

MVC 관찰: Tomcat → FilterChain → DispatcherServlet → HandlerMapping → HandlerAdapter → ArgumentResolver/MessageConverter → Validation → Controller → Service → Repository → ReturnValueHandler/MessageConverter → Filter 종료 → 응답. 실제 호출 순서와 정상·오류 경로 차이는 선택한 버전의 디버거로 확인한다.

핵심 질문:

- 어떤 객체를 누가 언제 생성하며, 주입받은 참조는 무엇인가?
- BeanDefinition과 Bean, ApplicationContext와 BeanFactory는 어떻게 다른가?
- 같은 Bean을 재사용해도 요청 데이터가 섞이지 않으려면 무엇을 분리해야 하는가?
- Framework와 Boot는 각각 어떤 일을 대신하는가?
- Controller 메서드를 누가 호출하고 각 인자를 누가 만드는가?
- JSON 변환·검증·Service 예외는 어느 시점에서 어떤 객체가 처리하는가?
- Filter와 Interceptor는 어디에서 동작하며 왜 ThreadLocal/MDC 정리가 필요한가?

주요 추적 후보: AbstractApplicationContext, DefaultListableBeanFactory, AbstractAutowireCapableBeanFactory, ConstructorResolver, ConfigurationClassPostProcessor, ServletWebServerApplicationContext, DispatcherServlet, RequestMappingHandlerAdapter, RequestResponseBodyMethodProcessor, HandlerMethodArgumentResolverComposite, ExceptionHandlerExceptionResolver, OncePerRequestFilter. 모든 클래스에 중단점을 걸 필요는 없다.

## 10. 진행·문서·완료 기준

한 학습 목표마다 필요성 확인 → 개념 학습 → 사용자 설계 → 실패 테스트 → 최소 구현 → 리뷰 → 내부 추적 → 사용자 설명 → 증거 확인 순서로 진행한다.

학습 상태: NOT_STARTED / STUDYING / OBSERVED / NEEDS_REVIEW / VERIFIED.
구현 상태: NOT_STARTED / DESIGNING / IMPLEMENTING / IMPLEMENTED / BLOCKED.
테스트 상태: NOT_WRITTEN / NOT_RUN / PASS / FAIL / SKIPPED.

핵심 개념은 실제 코드·호출 흐름으로 설명하는 Level 3 이상, 직접 사용하지 않는 개념은 필요성과 사용 조건을 설명하는 Level 2 이상을 목표로 한다. 사용자 답변을 확인하지 않고 점수를 부여하지 않는다.

필요한 문서만 관리한다:

- AGENTS.md: AI 역할 및 제한.
- NEXT_STEPS.md: 지금 할 작업과 설계·관찰 질문.
- 루트 ARCHITECTURE.md: 현재 실제 구현과 모든 로직·분기·예외 흐름, 근거 경로. 계획을 포함하지 않는다.
- 프로젝트 생성 후 docs/phases/01-spring-core-mvc/: 요구사항, 최소 테스트 계획, 42개 학습 항목과 증거, 사용자 이해도 검증. 작은 문서는 합쳐도 된다.
- docs/PROGRESS.md: 구현·테스트·학습 상태를 분리한 요약.
- docs/learning/ 및 docs/decisions/: 실제로 확인한 내용과 중요한 결정만 기록.

정해진 일일 보고 양식, 문서 수, 기능 수 또는 고정 일정을 채우기 위한 작업은 요구하지 않는다. Phase 완료는 최소 인수 조건 검증, 필요한 테스트 통과, 실제 HTTP 동작, 내부 흐름 관찰, 사용자 설명과 현재 상태 문서가 모두 갖춰졌을 때 판단한다. Git Tag는 사용자 확인 후 생성한다.

## 11. 후속 학습 범위

현재 Core·MVC를 이해한 뒤 Security 학습을 진행한다. 기존 두 API를 재사용해 공개 조회와 권한이 필요한 상태 변경을 비교한다. 회원 CRUD·회원가입·관리자 화면은 추가하지 않는다.

학습 주제: 인증과 인가, DelegatingFilterProxy, FilterChainProxy, SecurityFilterChain 선택, HttpSecurity 구성 시점, Authentication, SecurityContext/Holder, ThreadLocal과 정리, 인증 처리 구성 요소, 인증 실패·권한 부족 응답. JWT·Refresh Token은 필요한 인증 흐름을 정한 후 별도 범위로 구체화하며 지금 구현하지 않는다.

DB·Transaction·동시성·성능·Cache·MSA·Kafka·MQTT·실시간 통신·부하 테스트·시스템 설계는 장기 학습 후보로 남긴다. 현재 단계의 완료 조건이나 선행 구현 요구사항이 아니다. 해당 학습을 시작할 때 최소 사례와 검증 조건을 다시 정의한다.
