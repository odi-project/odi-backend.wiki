### 1) MVC 서버(+ WebClient만 사용) — spring-boot-starter-web (+ webflux는 클라이언트 용도)
```mermaid
flowchart LR
    subgraph Client["외부 클라이언트(브라우저/모바일)"]
      RQ[HTTP Request]
    end

    subgraph SpringBoot["Spring Boot (MVC 모드)"]
      DS[DispatcherServlet]
      CTRL["@RestController (동기)"]
      SVC[Service]
      VAL["Bean Validation (@Valid, @NotBlank...)"]
      GEH1[GlobalExceptionHandler\n- MethodArgumentNotValidException\n- WebClientResponseException\n- Exception]
      WC["WebClient (클라이언트)"]
    end

    EXT[외부 API 서버]

    RQ --> DS --> CTRL --> VAL
    VAL -->|검증 OK| SVC --> WC --> EXT --> WC --> SVC
    VAL -->|검증 실패| GEH1
    SVC --> DS
    GEH1 --> DS
    DS --> RP[HTTP Response]

    %% 주석
    click CTRL " " _blank
```

#### 특징/흐름
- 서버 처리: MVC 경로(DispatcherServlet) → @RestController 동기 처리.
- 검증 에러: MethodArgumentNotValidException → @RestControllerAdvice(MVC용)에서 처리.
- 외부 호출: WebClient(리액티브 클라이언트)로 호출.
    - 외부가 4xx/5xx면 WebClientResponseException 발생 → 글로벌 핸들러에서 변환.
    - 외부가 200 + 바디 실패면 직접 바디 보고 예외 승격 필요(안 하면 그냥 200 흐름).

### WebFlux 리액티브 서버 — spring-boot-starter-webflux (서버 자체가 논블로킹)
```mermaid
flowchart LR
    subgraph Client["외부 클라이언트(브라우저/모바일)"]
      RQ[HTTP Request]
    end

    subgraph SpringBoot["Spring Boot (WebFlux 모드)"]
      HH[HttpHandler/Netty]
      CTRL2["@RestController (Mono/Flux)"]
      SVC2["Service (리액티브)"]
      VAL2["Reactive Validation (@Valid)"]
      GEH2["GlobalExceptionHandler\n- WebExchangeBindException\n- WebClientResponseException\n- Exception"]
      WC2["WebClient (클라이언트)"]
    end

    EXT2[외부 API 서버]

    RQ --> HH --> CTRL2 --> VAL2
    VAL2 -->|검증 OK| SVC2 --> WC2 --> EXT2 --> WC2 --> SVC2
    VAL2 -->|검증 실패| GEH2
    SVC2 --> HH
    GEH2 --> HH
    HH --> RP[HTTP Response]

    %% 주석
    click CTRL2 " " _blank

```

#### 특징/흐름
- 서버 처리: Netty 기반 논블로킹(리액티브 체인 전체 Mono/Flux).
- 검증 에러: WebExchangeBindException → WebFlux용 글로벌 핸들러에서 처리.
- 외부 호출: 동일하게 WebClient 사용.
    - 4xx/5xx → WebClientResponseException으로 에러.
    - 200 + 바디 실패는 역시 명시적 예외 승격 필요.



구분 | MVC 서버 + WebClient | WebFlux 리액티브 서버
-- | -- | --
의존성 | spring-boot-starter-web (+ 필요시 spring-webflux 또는 WebClient만) | spring-boot-starter-webflux
서버 런타임 | DispatcherServlet (Tomcat/Jetty/Undertow) | HttpHandler + Netty (논블로킹)
컨트롤러 시그니처 | 동기 메서드 ResponseEntity<...> 또는 Mono<...>(Mono는 내부적으로 동기로 처리) | 완전 리액티브 Mono<...> / Flux<...>
검증 실패 예외 | MethodArgumentNotValidException | WebExchangeBindException
글로벌 예외 핸들러 | @ExceptionHandler(MethodArgumentNotValidException.class) | @ExceptionHandler(WebExchangeBindException.class)
외부 API 호출 | WebClient 사용 가능 (비동기 가능) | WebClient 사용 가능 (리액티브 체인 자연스러운 연동)
외부 API 에러 (4xx/5xx) | WebClientResponseException | WebClientResponseException
외부 API 논리 실패 (200+바디 실패) | 바디 파싱 후 직접 예외 승격 필요 | 바디 파싱 후 직접 예외 승격 필요
장점 | 기존 MVC 앱 유지 가능, 진입 장벽 낮음 | 논블로킹 I/O, 고성능 처리, 리액티브 스트리밍 가능
단점 | 리액티브의 장점 제한적 사용 | 리액티브 패러다임 학습 곡선, 일부 라이브러리 호환성 문제
권장 케이스 | 전통적인 웹앱, 마이그레이션 초기 단계, 동기 로직 많음 | API 게이트웨이, 고성능 API, SSE/WebSocket, R2DBC 기반 서비스
