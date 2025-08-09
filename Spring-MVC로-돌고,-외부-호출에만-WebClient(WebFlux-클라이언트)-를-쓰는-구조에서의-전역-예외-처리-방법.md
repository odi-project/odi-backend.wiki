- 전역 예외 처리는 MVC 방식(@RestControllerAdvice + 동기 ResponseEntity) 로 가는 게 정석

### 왜 MVC 방식인가?
- 클래스패스에 spring-boot-starter-web이 있으면 런타임은 MVC 모드
- WebClient에서 던지는 예외도 결국 컨트롤러/서비스 스택을 타고 올라와 MVC의 @RestControllerAdvice가 잡습니다.
- 따라서 전역 예외 핸들러 메서드는 Mono<>가 아닌 동기 ResponseEntity<> 를 반환


```java
@RestControllerAdvice
@Order(Ordered.HIGHEST_PRECEDENCE)
public class GlobalExceptionHandler {

  // 요청 검증/바인딩 에러 (컨트롤러 진입 전)
  @ExceptionHandler(MethodArgumentNotValidException.class)
  public ResponseEntity<ApiResponse<Object>> handleValidation(MethodArgumentNotValidException ex) { ... }

  @ExceptionHandler(HttpMessageNotReadableException.class)
  public ResponseEntity<ApiResponse<Object>> handleUnreadable(HttpMessageNotReadableException ex) { ... }

  // 외부 API 4xx/5xx
  @ExceptionHandler(WebClientResponseException.class)
  public ResponseEntity<ApiResponse<Object>> handleWebClientStatus(WebClientResponseException ex) { ... } // 보통 502로 매핑

  // 외부 API 네트워크/타임아웃
  @ExceptionHandler(WebClientRequestException.class)
  public ResponseEntity<ApiResponse<Object>> handleWebClientNetwork(WebClientRequestException ex) { ... } // 504/502 등 정책

  // 외부 API가 200이지만 바디가 실패(논리 실패 승격)
  @ExceptionHandler(ExternalApiException.class)
  public ResponseEntity<ApiResponse<Object>> handleExternalLogic(ExternalApiException ex) { ... } // 502 권장

  // 기타
  @ExceptionHandler(Exception.class)
  public ResponseEntity<ApiResponse<Object>> handleGeneral(Exception ex) { ... } // 500
}

```


### WebClient 쪽 필수 설정
```java
webClient.post().uri("/api/v1/chat/simple")
  .bodyValue(req)
  .retrieve()
  // 4xx/5xx → 표준 예외로
  .onStatus(HttpStatusCode::isError, resp -> resp.createException())
  .bodyToMono(ExternalChatRes.class)
  // 200이라도 실패 바디면 예외 승격
  .flatMap(res -> res.isSuccess() ? Mono.just(res)
                                  : Mono.error(new ExternalApiException("논리 실패", res)))
  // MVC 경계에서 block
  .block(Duration.ofSeconds(5));

```

### 정리
-  전역 예외 핸들러는 동기 ResponseEntity 반환
-  WebClientResponseException / WebClientRequestException 전용 핸들러 포함
-  “200 + 바디 실패”는 서비스/클라이언트에서 커스텀 예외로 승격
-  컨트롤러에 @Valid 사용 시, 검증 실패는 외부 호출 전에 400 응답
