
<hr>
<h1>📘 API 명세서 (Markdown)</h1>
<h2>✅ 공통 정보</h2>
<ul>
<li>
<p>모든 API는 <code inline="">JSON</code> 응답</p>
</li>
<li>
<p>좌표는 WGS84 사용</p>
</li>
<li>
<p>거리 단위: <code inline="">미터(m)</code></p>
</li>
<li>
<p>평점: <code inline="">5점 만점</code></p>
</li>
</ul>
<hr>
<h2>🧾 공통 응답 포맷</h2>
<h3>✔️ 성공</h3>
<pre><code class="language-json">{
  "success": true,
  "code": 200,
  "message": "요청이 성공적으로 처리되었습니다.",
  "data": { /* 데이터 */ }
}
</code></pre>
<h3>❌ 실패</h3>
<pre><code class="language-json">{
  "success": false,
  "code": 400,
  "message": "오류 메시지",
  "data": null
}
</code></pre>
<hr>
<h2>📂 API 목록</h2>

분류 | API 명 | Method | Endpoint | 필수 파라미터 | 설명
-- | -- | -- | -- | -- | --
메인 페이지 | 메인 페이지 데이터 조회 | GET | /api/main | latitude, longitude | 메인 페이지에 표시될 데이터 전체 조회
추천 유형 | 추천 유형 조회 | GET | /api/recommendation-types | latitude, longitude | 추천할 타입(식당, 장소 등) 목록 및 추천 이유 조회
추천 결과 | 식당 추천 | GET | /api/recommendations/restaurants | latitude, longitude | 현재 위치 기반 식당 추천 결과
추천 결과 | 장소 추천 | GET | /api/recommendations/places | latitude, longitude | 현재 위치 기반 장소 추천 결과
추천 결과 | 추천 상세 정보 | GET | /api/recommendations/{type}/{id} | type, id | 식당 또는 장소 상세 정보
위치 기반 | 현재 위치 주소 변환 | POST | /api/location/reverse-geocoding | latitude, longitude | 좌표를 주소로 변환
위치 기반 | 날씨 정보 조회 | GET | /api/weather | latitude, longitude | 현재 위치의 날씨와 예보 조회


<hr>

<html><head></head><body><h1>오디(ODI) API 명세서 📋</h1>
<p>오늘 어디 갈까를 도와주는 맞춤형 추천 서비스 API</p>
<h2>📖 목차</h2>
<ul>
<li><a href="https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EA%B8%B0%EB%B3%B8-%EC%A0%95%EB%B3%B4">기본 정보</a></li>
<li><a href="https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%9D%B8%EC%A6%9D">인증</a></li>
<li><a href="https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%97%90%EB%9F%AC-%EC%B2%98%EB%A6%AC">에러 처리</a></li>
<li><a href="https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EB%A9%94%EC%9D%B8-%ED%8E%98%EC%9D%B4%EC%A7%80-api">메인 페이지 API</a></li>
<li><a href="https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%9C%A0%ED%98%95-%EC%84%A0%ED%83%9D-%ED%8E%98%EC%9D%B4%EC%A7%80-api">유형 선택 페이지 API</a></li>
<li><a href="https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%B6%94%EC%B2%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-api">추천 서비스 API</a></li>
<li><a href="https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%9C%84%EC%B9%98--%EB%82%A0%EC%94%A8-api">위치 &amp; 날씨 API</a></li>
</ul>
<hr>
<h2>🌐 기본 정보</h2>
<p><strong>Base URL</strong>: <code>https://api.odi-app.com/v1</code><br>
<strong>Content-Type</strong>: <code>application/json</code><br>
<strong>API Version</strong>: <code>v1</code></p>
<h2>🔐 인증</h2>
<p>현재는 API Key 방식으로 인증합니다.</p>
<pre><code class="language-http">Authorization: Bearer YOUR_API_KEY
</code></pre>
<hr>
<h2>⚠️ 에러 처리</h2>
<h3>공통 에러 응답 형식</h3>
<pre><code class="language-json">{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지",
    "details": "상세 에러 정보 (선택적)"
  },
  "timestamp": "2025-01-08T12:00:00Z"
}
</code></pre>
<h3>에러 코드표</h3>

HTTP Status | Error Code | 설명
-- | -- | --
400 | INVALID_REQUEST | 잘못된 요청
401 | UNAUTHORIZED | 인증 실패
404 | NOT_FOUND | 리소스를 찾을 수 없음
429 | RATE_LIMIT_EXCEEDED | 요청 한도 초과
500 | INTERNAL_ERROR | 서버 내부 오류


<hr>
<h2>🔒 보안 고려사항</h2>
<ol>
<li><strong>Rate Limiting</strong>: IP당 분당 100회 요청 제한</li>
<li><strong>API Key 관리</strong>: 클라이언트별 API Key 발급</li>
<li><strong>CORS 설정</strong>: 허용된 도메인에서만 접근 가능</li>
<li><strong>개인정보</strong>: 위치 정보는 요청시에만 사용, 저장하지 않음</li>
</ol>
<hr>
<h2>📱 클라이언트 구현 가이드</h2>
<h3>권장 라이브러리 스택</h3>
<ul>
<li><strong>HTTP 클라이언트</strong>: <code>axios</code></li>
<li><strong>상태 관리</strong>: <code>zustand</code></li>
<li><strong>서버 상태 관리</strong>: <code>@tanstack/react-query</code></li>
<li><strong>위치 정보</strong>: <code>navigator.geolocation</code> API</li>
</ul>
<h3>기본 API 클라이언트 설정 예시</h3>
<pre><code class="language-typescript">// src/lib/api-client.ts
import axios from 'axios'

export const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${process.env.NEXT_PUBLIC_API_KEY}`
  },
  timeout: 10000
})
</code></pre>
<p>이 API 명세서를 기반으로 프론트엔드와 백엔드 개발을 진행하시면 됩니다! 🚀</p></body></html># 오디(ODI) API 명세서 📋

오늘 어디 갈까를 도와주는 맞춤형 추천 서비스 API

## 📖 목차
- [[기본 정보](https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EA%B8%B0%EB%B3%B8-%EC%A0%95%EB%B3%B4)](#기본-정보)
- [[인증](https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%9D%B8%EC%A6%9D)](#인증)
- [[에러 처리](https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%97%90%EB%9F%AC-%EC%B2%98%EB%A6%AC)](#에러-처리)
- [[메인 페이지 API](https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EB%A9%94%EC%9D%B8-%ED%8E%98%EC%9D%B4%EC%A7%80-api)](#메인-페이지-api)
- [[유형 선택 페이지 API](https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%9C%A0%ED%98%95-%EC%84%A0%ED%83%9D-%ED%8E%98%EC%9D%B4%EC%A7%80-api)](#유형-선택-페이지-api)
- [[추천 서비스 API](https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%B6%94%EC%B2%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-api)](#추천-서비스-api)
- [[위치 & 날씨 API](https://claude.ai/chat/6f1e3787-2b34-44d4-b5ea-4c1334da30df#%EC%9C%84%EC%B9%98--%EB%82%A0%EC%94%A8-api)](#위치--날씨-api)

---

## 🌐 기본 정보

**Base URL**: `https://api.odi-app.com/v1`  
**Content-Type**: `application/json`  
**API Version**: `v1`

## 🔐 인증

현재는 API Key 방식으로 인증합니다.

```http
Authorization: Bearer YOUR_API_KEY
```

---

## ⚠️ 에러 처리

### 공통 에러 응답 형식

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지",
    "details": "상세 에러 정보 (선택적)"
  },
  "timestamp": "2025-01-08T12:00:00Z"
}
```

### 에러 코드표

| HTTP Status | Error Code | 설명 |
|------------|------------|------|
| 400 | `INVALID_REQUEST` | 잘못된 요청 |
| 401 | `UNAUTHORIZED` | 인증 실패 |
| 404 | `NOT_FOUND` | 리소스를 찾을 수 없음 |
| 429 | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 |

---

## 🏠 메인 페이지 API

### 1. 메인 홈 정보 조회

**메인 페이지**의 인사말과 현재 정보를 가져옵니다.

```http
GET /home/info
```

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `lat` | number | No | 위도 (기본값: 사용자 IP 기반) |
| `lng` | number | No | 경도 (기본값: 사용자 IP 기반) |

#### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "greeting": {
      "message": "좋은 아침이에요!",
      "emoji": "🔥",
      "timeOfDay": "morning"
    },
    "currentInfo": {
      "location": {
        "address": "서울시 강남구",
        "district": "강남구",
        "coordinates": {
          "lat": 37.5665,
          "lng": 126.9780
        }
      },
      "weather": {
        "condition": "맑음",
        "temperature": 18,
        "emoji": "☀️",
        "description": "야외 활동하기 좋은 날씨예요"
      },
      "time": {
        "current": "오전 9:30",
        "formatted": "09:30",
        "timezone": "Asia/Seoul"
      }
    }
  },
  "timestamp": "2025-01-08T09:30:00Z"
}
```

---

## 🎯 유형 선택 페이지 API

### 1. 유형 선택 페이지 정보 조회

**유형 선택 페이지**의 현재 상황 정보를 가져옵니다.

```http
GET /selection/info
```

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `lat` | number | No | 위도 |
| `lng` | number | No | 경도 |

#### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "currentSituation": {
      "location": {
        "address": "서울시 강남구",
        "emoji": "📍"
      },
      "weather": {
        "condition": "맑음",
        "temperature": 18,
        "emoji": "☀️"
      },
      "time": {
        "display": "오전 9:30",
        "emoji": "🕘"
      },
      "message": "현재 상황에 맞는 추천을 준비했어요!",
      "recommendation": {
        "bestType": "outdoor", // outdoor | indoor | both
        "reason": "날씨가 좋아 야외 활동을 추천해요"
      }
    }
  },
  "timestamp": "2025-01-08T09:30:00Z"
}
```

---

## 🍽️ 추천 서비스 API

### 1. 식당 추천 목록 조회

**식당 추천 페이지**의 맛집 리스트를 가져옵니다.

```http
GET /recommendations/restaurants
```

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `lat` | number | Yes | 위도 |
| `lng` | number | Yes | 경도 |
| `radius` | number | No | 반경(km, 기본값: 2) |
| `limit` | number | No | 결과 개수 (기본값: 10, 최대: 50) |
| `sort` | string | No | 정렬 기준 (`distance`, `rating`, `popularity`) |

#### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalCount": 25,
      "radius": "1km",
      "location": {
        "address": "서울시 강남구",
        "coordinates": { "lat": 37.5665, "lng": 126.9780 }
      },
      "weather": {
        "condition": "맑음",
        "temperature": 18,
        "recommendation": "야외 테라스가 있는 식당을 추천해요"
      }
    },
    "restaurants": [
      {
        "id": "rest_001",
        "name": "맛있는 곳수림",
        "category": {
          "main": "한식",
          "tags": ["가정식", "국물요리"]
        },
        "location": {
          "address": "서울시 강남구 대현로 123",
          "distance": 420,
          "distanceText": "420m",
          "coordinates": { "lat": 37.5670, "lng": 126.9785 }
        },
        "rating": {
          "average": 4.5,
          "reviewCount": 248,
          "displayText": "4.5점 (248명)"
        },
        "priceRange": {
          "min": 8000,
          "max": 12000,
          "displayText": "8,000원~12,000원"
        },
        "representative": {
          "review": "따뜻한 국물이 일품인 곳이에요",
          "reviewer": "김○○"
        },
        "business": {
          "phone": "02-1234-5678",
          "hours": {
            "today": "11:00-22:00",
            "isOpen": true,
            "opensIn": null,
            "closesIn": "12시간 30분 후"
          }
        },
        "features": ["주차가능", "단체석", "포장가능"],
        "images": [
          "https://cdn.odi-app.com/restaurants/rest_001/main.jpg"
        ]
      }
      // ... 더 많은 식당들
    ]
  },
  "timestamp": "2025-01-08T09:30:00Z"
}
```

### 2. 장소 추천 목록 조회

**장소 추천 페이지**의 장소 리스트를 가져옵니다.

```http
GET /recommendations/places
```

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `lat` | number | Yes | 위도 |
| `lng` | number | Yes | 경도 |
| `radius` | number | No | 반경(km, 기본값: 5) |
| `weather` | string | No | 날씨 조건 (`sunny`, `rainy`, `cloudy`) |
| `limit` | number | No | 결과 개수 (기본값: 10) |

#### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalCount": 15,
      "radius": "5km",
      "location": {
        "address": "서울시 강남구",
        "coordinates": { "lat": 37.5665, "lng": 126.9780 }
      },
      "weather": {
        "condition": "맑음",
        "temperature": 18,
        "recommendation": "야외 활동하기 딱 좋은 날이에요!",
        "emoji": "☀️"
      }
    },
    "places": [
      {
        "id": "place_001",
        "name": "한강공원 반포지구",
        "category": {
          "main": "공원",
          "type": "outdoor",
          "tags": ["자연", "산책", "레저"]
        },
        "location": {
          "address": "서울시 서초구 반포동",
          "distance": 2100,
          "distanceText": "2.1km",
          "coordinates": { "lat": 37.5087, "lng": 126.9962 }
        },
        "rating": {
          "average": 4.7,
          "reviewCount": 892,
          "displayText": "4.7점 (892명)"
        },
        "representative": {
          "review": "산책하기 딱 좋은 날씨에요",
          "reviewer": "이○○"
        },
        "weather": {
          "suitability": "excellent", // excellent | good | fair | poor
          "reason": "맑은 날씨라 야외 활동하기 완벽해요"
        },
        "features": ["산책로", "자전거 대여", "카페", "화장실", "주차장"],
        "bestTime": {
          "current": "good", // excellent | good | fair | poor
          "recommended": "16:00-19:00",
          "reason": "오후 시간대에 더욱 아름다워요"
        },
        "activities": ["산책", "자전거", "피크닉", "사진촬영"],
        "images": [
          "https://cdn.odi-app.com/places/place_001/main.jpg"
        ]
      }
      // ... 더 많은 장소들
    ]
  },
  "timestamp": "2025-01-08T09:30:00Z"
}
```

### 3. 식당 상세 정보 조회

특정 식당의 상세 정보를 가져옵니다.

```http
GET /restaurants/{restaurantId}
```

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `restaurantId` | string | Yes | 식당 ID |

#### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "restaurant": {
      "id": "rest_001",
      "name": "맛있는 곳수림",
      "description": "전통 한식을 현대적으로 해석한 맛집입니다. 신선한 재료와 정성스러운 조리로 깊은 맛을 자랑합니다.",
      "category": {
        "main": "한식",
        "tags": ["가정식", "국물요리", "단체회식"]
      },
      "location": {
        "address": "서울시 강남구 대현로 123",
        "detailAddress": "1층",
        "distance": 420,
        "distanceText": "420m",
        "coordinates": { "lat": 37.5670, "lng": 126.9785 }
      },
      "contact": {
        "phone": "02-1234-5678",
        "website": "https://restaurant.example.com",
        "sns": {
          "instagram": "@delicious_restaurant"
        }
      },
      "business": {
        "hours": {
          "monday": "11:00-22:00",
          "tuesday": "11:00-22:00",
          "wednesday": "11:00-22:00",
          "thursday": "11:00-22:00",
          "friday": "11:00-22:00",
          "saturday": "11:00-22:00",
          "sunday": "11:00-22:00",
          "holiday": "휴무"
        },
        "todayHours": "11:00-22:00",
        "isOpen": true,
        "opensIn": null,
        "closesIn": "12시간 30분 후"
      },
      "rating": {
        "average": 4.5,
        "reviewCount": 248,
        "distribution": {
          "5": 156,
          "4": 67,
          "3": 18,
          "2": 5,
          "1": 2
        }
      },
      "menu": [
        {
          "id": "menu_001",
          "name": "김치찌개",
          "price": 8000,
          "description": "푹 익은 김치로 끓인 얼큰한 찌개",
          "isSignature": false,
          "images": ["https://cdn.odi-app.com/menu/menu_001.jpg"]
        },
        {
          "id": "menu_002", 
          "name": "불고기정식",
          "price": 12000,
          "description": "부드러운 불고기와 다양한 반찬",
          "isSignature": true,
          "images": ["https://cdn.odi-app.com/menu/menu_002.jpg"]
        }
      ],
      "priceRange": {
        "min": 8000,
        "max": 15000,
        "displayText": "8,000원~15,000원",
        "averagePerPerson": 10000
      },
      "features": ["주차가능", "단체석", "포장가능", "배달가능"],
      "facilities": ["화장실", "와이파이", "유아의자"],
      "images": [
        {
          "url": "https://cdn.odi-app.com/restaurants/rest_001/main.jpg",
          "type": "exterior",
          "description": "외관"
        },
        {
          "url": "https://cdn.odi-app.com/restaurants/rest_001/interior.jpg", 
          "type": "interior",
          "description": "내부"
        }
      ],
      "reviews": {
        "recent": [
          {
            "id": "review_001",
            "rating": 5,
            "content": "따뜻한 국물이 일품인 곳이에요. 특히 김치찌개가 정말 맛있어요!",
            "reviewer": {
              "name": "김○○",
              "reviewCount": 127
            },
            "createdAt": "2025-01-07T18:30:00Z",
            "helpful": 15
          }
        ],
        "representative": "따뜻한 국물이 일품인 곳이에요"
      }
    }
  },
  "timestamp": "2025-01-08T09:30:00Z"
}
```

### 4. 장소 상세 정보 조회

특정 장소의 상세 정보를 가져옵니다.

```http
GET /places/{placeId}
```

#### Response 구조는 식당과 유사하되, 장소에 특화된 정보 포함

---

## 🌍 위치 & 날씨 API

### 1. 현재 위치의 날씨 정보 조회

```http
GET /weather/current
```

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `lat` | number | Yes | 위도 |
| `lng` | number | Yes | 경도 |

#### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "weather": {
      "current": {
        "condition": "맑음",
        "temperature": 18,
        "feelsLike": 20,
        "humidity": 45,
        "windSpeed": 2.5,
        "description": "야외 활동하기 좋은 날씨",
        "emoji": "☀️"
      },
      "forecast": {
        "today": {
          "high": 22,
          "low": 15,
          "condition": "맑음",
          "precipitation": 0
        },
        "hourly": [
          {
            "time": "10:00",
            "temperature": 19,
            "condition": "맑음",
            "precipitation": 0
          }
        ]
      },
      "recommendation": {
        "type": "outdoor", // outdoor | indoor | both
        "activities": ["산책", "자전거", "공원"],
        "message": "야외 활동하기 딱 좋은 날이에요!"
      }
    },
    "location": {
      "address": "서울시 강남구",
      "district": "강남구",
      "coordinates": { "lat": 37.5665, "lng": 126.9780 }
    }
  },
  "timestamp": "2025-01-08T09:30:00Z"
}
```

### 2. 주소를 위도/경도로 변환 (Geocoding)

```http
GET /location/geocode
```

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `address` | string | Yes | 주소 (예: "서울시 강남구") |

#### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "results": [
      {
        "address": "서울특별시 강남구",
        "formattedAddress": "서울시 강남구",
        "coordinates": {
          "lat": 37.5665,
          "lng": 126.9780
        },
        "components": {
          "city": "서울특별시",
          "district": "강남구",
          "country": "대한민국"
        }
      }
    ]
  },
  "timestamp": "2025-01-08T09:30:00Z"
}
```

---

## 🔄 추가 API

### 1. 새로운 추천 요청

사용자가 "다른 추천받기" 버튼을 눌렀을 때 사용합니다.

```http
POST /recommendations/refresh
```

#### Request Body
```json
{
  "type": "restaurant", // restaurant | place
  "location": {
    "lat": 37.5665,
    "lng": 126.9780
  },
  "preferences": {
    "excludeIds": ["rest_001", "rest_002"], // 이미 본 것들 제외
    "categories": ["한식", "중식"], // 선호 카테고리
    "priceRange": { "min": 5000, "max": 15000 }
  }
}
```

### 2. 사용자 피드백

좋아요/싫어요 등의 피드백을 수집합니다.

```http
POST /feedback
```

#### Request Body
```json
{
  "targetType": "restaurant", // restaurant | place
  "targetId": "rest_001",
  "action": "like", // like | dislike | visit
  "location": {
    "lat": 37.5665,
    "lng": 126.9780
  }
}
```

---

## 📊 응답 시간 목표

| API 엔드포인트 | 목표 응답시간 |
|---------------|-------------|
| `/home/info` | < 200ms |
| `/selection/info` | < 200ms |
| `/recommendations/*` | < 500ms |
| `/weather/current` | < 300ms |
| 상세 정보 API | < 400ms |

---

## 🔒 보안 고려사항

1. **Rate Limiting**: IP당 분당 100회 요청 제한
2. **API Key 관리**: 클라이언트별 API Key 발급
3. **CORS 설정**: 허용된 도메인에서만 접근 가능
4. **개인정보**: 위치 정보는 요청시에만 사용, 저장하지 않음

---

## 📱 클라이언트 구현 가이드

### 권장 라이브러리 스택
- **HTTP 클라이언트**: `axios`
- **상태 관리**: `zustand`
- **서버 상태 관리**: `@tanstack/react-query`
- **위치 정보**: `navigator.geolocation` API

### 기본 API 클라이언트 설정 예시
```typescript
// src/lib/api-client.ts
import axios from 'axios'

export const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${process.env.NEXT_PUBLIC_API_KEY}`
  },
  timeout: 10000
})
```

이 API 명세서를 기반으로 프론트엔드와 백엔드 개발을 진행하시면 됩니다! 🚀
