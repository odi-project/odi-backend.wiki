```
25년 8월 9일 기준
```

## 오디(ODI) API 명세서 📋
> 오늘 어디 갈까를 도와주는 맞춤형 추천 서비스 API

### 목차
1. 기본 정보
2. 에러 처리
3. 메인 페이지 API
4. 유형 선택 페이지 API
5. 추천 서비스 API
6. 위치 & 날씨 API 

### 1. 🌐 기본 정보
- Base URL: https://api.odi-app.com/v1
- Content-Type: application/json
- API Version: v1
- 인증: 없음 (Public API)

### 2. 📄 공통 응답 포맷
- 모든 API는 다음과 같은 통일된 응답 포맷을 사용합니다.

#### 성공 응답 (HTTP 2xx)
```json
{
  "success": true,
  "code": 200,
  "message": "요청이 성공적으로 처리되었습니다.",
  "data": {
    /* 실제 데이터 */
  }
}
```

#### 실패 응답 (HTTP 4xx, 5xx)
```json
{
  "success": false,
  "code": 400,
  "message": "오류 메시지",
  "data": null
}
```

### 3. 🏠 메인 페이지 API
- 메인 페이지의 인사말과 현재 정보를 가져옵니다.


```http
GET /home/info
```


```json
{
  "success": true,
  "code": 200,
  "message": "메인 페이지 정보를 성공적으로 조회했습니다.",
  "data": {
    "greeting": {
      "message": "좋은 아침이에요!"
    }
  }
}
```

### 4. 🎯 유형 선택 페이지 API
- 유형 선택 페이지의 현재 상황 정보를 가져옵니다.
- ,,,


작성 중 ...




