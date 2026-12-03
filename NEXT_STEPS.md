# Spring·MVC 학습 요구사항 체크리스트

수정일: 2026-12-03

목표는 최소 API로 Spring·MVC의 전체 처리 과정을 직접 구현하고 추적해서 이해하는 것이다. 아래는 완료 여부를 확인할 체크리스트이며, 확인한 항목만 체크한다.

## 1. 프로젝트 생성·실행

- [ ] Spring Boot 프로젝트를 직접 생성한다.
- [ ] 실제 Java·Spring Boot·Spring Framework·Gradle 버전을 확인한다.
- [ ] 기본 테스트를 실행한다.
- [ ] 서버를 실행하고 `/actuator/health` 응답을 확인한다.
- [ ] `SpringApplication.run`부터 Context 초기화와 Tomcat 실행까지 추적한다.

## 2. 최소 비즈니스 기능

- [ ] 메모리에 예시 차량 1~2건을 준비한다.
- [ ] 차량 데이터는 `id`, `status`로 시작한다.
- [ ] `GET /api/vehicles/{id}`로 차량을 조회한다.
- [ ] 선택적 `label` 쿼리 파라미터로 인자 바인딩을 확인한다.
- [ ] `POST /api/vehicles/{id}/start`에서 JSON의 `requestedBy`를 받는다.
- [ ] 운행 시작 시 `AVAILABLE → IN_SERVICE`로 변경한다.
- [ ] 없는 차량은 `404`, 이미 운행 중이면 `409`로 응답한다.
- [ ] 실패한 요청은 차량 상태를 변경하지 않는다.

등록·목록·검색·수정·삭제, 배터리·차종 정책, 운행 종료·이력·통계는 구현하지 않는다.

## 3. Spring 객체 관리 이해

- [ ] Controller → Service → Repository를 생성자 주입으로 연결한다.
- [ ] Component Scan이 클래스를 발견하는 과정을 확인한다.
- [ ] BeanDefinition 등록과 실제 Bean 생성을 구분한다.
- [ ] 생성자 의존성을 찾아 주입하는 과정을 추적한다.
- [ ] Singleton Bean이 재사용되는 것을 확인한다.
- [ ] Bean과 요청별 DTO·차량 데이터 객체의 차이를 설명한다.
- [ ] 외부 설정 문자열 하나의 바인딩을 확인한다.
- [ ] Configuration·Bean 등록과 초기화·종료 과정을 확인한다.
- [ ] 잘못된 필수 설정으로 Context 시작이 실패하는 것을 검증한다.

## 4. MVC 전체 흐름 추적

각 항목은 실제 클래스·메서드·호출 스택·주요 인자와 결과를 확인한다.

- [ ] Tomcat의 HTTP 요청 수신
- [ ] Servlet FilterChain 진입
- [ ] DispatcherServlet 실행
- [ ] HandlerMapping의 Controller 탐색
- [ ] HandlerAdapter의 실행 준비
- [ ] ArgumentResolver의 `PathVariable`·`RequestParam` 인자 구성
- [ ] HttpMessageConverter·Jackson의 JSON → Java 변환
- [ ] Validation 실행과 실패 처리
- [ ] Controller → Service → Repository 호출
- [ ] ReturnValueHandler의 반환값 처리
- [ ] Java → JSON 응답 변환
- [ ] HandlerExceptionResolver·Advice의 예외 처리
- [ ] Filter로 복귀하고 HTTP 응답을 마치는 과정

## 5. 추적·로깅 기능

- [ ] Filter에서 요청별 Request ID를 생성한다.
- [ ] Request ID를 응답 헤더와 로그에 연결한다.
- [ ] 필요한 계층에 학습용 로그를 넣어 호출 흐름을 확인한다.
- [ ] 요청 Method·경로·응답 상태·처리 시간을 기록한다.
- [ ] 같은 요청의 로그가 같은 ID로 연결되는지 확인한다.
- [ ] 서로 다른 요청의 MDC가 섞이지 않는지 확인한다.
- [ ] 정상·예외 종료 후 MDC가 정리되는지 확인한다.
- [ ] 없는 URL과 처리되지 않은 예외의 흐름도 관찰한다.
- [ ] 프레임워크 내부는 디버거·선택적 로거 설정으로 관찰한다.

## 6. 정상·실패 경로 검증

- [ ] 정상 조회와 운행 시작
- [ ] 없는 차량의 `404`
- [ ] 중복 운행 시작의 `409`
- [ ] `requestedBy` 누락·공백의 `400`
- [ ] 잘못된 JSON·ID의 `400`
- [ ] 바인딩·검증 실패 시 Service 미호출
- [ ] 테스트 대역으로 발생시킨 예상하지 못한 오류의 `500`
- [ ] 일관된 오류 응답과 내부 스택 비노출
- [ ] 정상·실패 경로에서 어느 처리 단계가 실행되거나 생략되는지 비교

## 7. 테스트·설명·기록

- [ ] 시나리오마다 실패 테스트 → 최소 구현 → 재실행으로 진행한다.
- [ ] 목적에 맞게 단위·Container·MVC·Filter·실제 HTTP 테스트를 선택한다.
- [ ] 42개 학습 개념을 실제 관찰 대상과 개념 학습 대상으로 구분한다.
- [ ] 핵심 개념을 실제 코드와 호출 흐름으로 직접 설명한다.
- [ ] 구현·테스트·관찰·이해도 결과를 따로 기록한다.
- [ ] 루트 다이어그램에 현재 구현된 구조와 모든 분기·예외 흐름만 반영한다.

Security는 Core·MVC 검증 이후 기존 API를 재사용해 학습한다. 지금은 추가 구현 대상이 아니다.

관련 문서: [전체 지침](PROJECT_GUIDELINES.md), [AI 작업 원칙](AGENTS.md), [현재 상태](ARCHITECTURE.md).
