## CLOVA Studio Function calling
> [참고자료](https://clova.ai/tech-blog/skill-function-calling)

<img width="860" height="844" alt="image" src="https://github.com/user-attachments/assets/36d0531a-fcd2-463a-b00d-dfb5a5f69d0d" />


- CLOVA Studio의 Function Calling은 AI가 사용자의 질문을 이해해 적절한 외부 함수를 자동으로 호출하고, 결과를 바탕으로 자연어로 응답해주는 서비스입니다.
- “서울 날씨 알려줘” → AI가 get_weather() 함수 호출 → 날씨 API 호출 → “서울은 맑고 27도입니다.” 라고 응답.
- 즉, 질문만 던지면 AI가 알아서 API까지 호출해 대답해주는 지능형 인터페이스입니다.



```mermaid
sequenceDiagram
    participant Client as 사용자(Python)
    participant CLOVA as CLOVA Studio
    participant Tool as 외부 함수(API)

    Client->>CLOVA: "서울 날씨 알려줘" + 함수 정의
    CLOVA-->>Client: get_weather(location="서울", ...)
    Client->>Tool: get_weather 호출 (예: https://weather.example.com)
    Tool-->>Client: 날씨 데이터 응답
    Client->>CLOVA: tool 응답 전달
    CLOVA-->>Client: 자연어 응답 "서울은 맑고 17도예요!"

```


### 🧪 예제 시나리오
- 사용자가 “서울 날씨 알려줘” 라고 입력하면, get_weather(location) 라는 외부 함수 호출 후 응답을 구성하는 흐름

### 🧠 정리

|단계 | 설명|
|-- | --|
|Step 1 | 사용자 질문과 함께 사용할 함수 정의를 전달|
|Step 2 | CLOVA가 호출할 함수와 인자를 알려줌|
|Step 3 | 클라이언트가 실제 외부 API 또는 함수 호출|
|Step 4 | 함수 실행 결과를 CLOVA에게 전달|
|Step 5 | CLOVA가 자연어로 응답 생성|
