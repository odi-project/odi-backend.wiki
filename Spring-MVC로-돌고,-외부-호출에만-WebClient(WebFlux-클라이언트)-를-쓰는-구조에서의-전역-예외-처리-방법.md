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
```
