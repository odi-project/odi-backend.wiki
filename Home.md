## 정보를 추천하다, 오디(오늘어디)
<img style="" width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/9518b6d8-79ab-44fd-a6f0-040965af64f0" />


`오디(오늘어디)`는 위치와 날씨 정보를 기반으로 사용자가 당일 가볼만한 식당, 장소를 추천받을 수 있는 위치 기반 장소 추천 서비스입니다. <br/>
'오늘 뭐하지?'라는 고민을 줄여주는 서비스로, 사용자에게 가장 알맞은 식당, 장소를 실시간으로 추천합니다. 


### 무엇을?
현재 위치와 날씨 정보를 바탕으로 <br>
오늘 가볼 만한 맛집, 카페, 산책길, 실내 공간 등을 추천합니다. <br><br>

날씨 상태에 따라 감성 캐릭터가 함께 제안합니다. <br><br>

사용자는 제안된 장소를 클릭해 상세 정보를 확인할 수 있습니다.


### 어떻게?
위치 정보는 브라우저 권한을 통해 자동 수집됩니다. <br>

공공데이터 기상청 API와 연동하여 현재 날씨 상태를 실시간 파악합니다. <br>

조건에 따라 미리 학습된 장소 DB에서 알맞은 장소를 매칭하여 추천합니다. <br>

추천 결과는 캐릭터 감정과 함께 직관적으로 시각화됩니다. <br>

### 사용자가 오디를 써야 하는 이유:
📍 실시간 맞춤 추천 – 날씨와 현재 위치를 고려해 당일에 가장 적합한 장소 제공<br>
🌦️ 감정형 캐릭터 – 날씨에 따라 달라지는 오디 캐릭터로 정보 전달을 직관적으로<br>
🧭 빠른 결정 도움 – 오늘 어디 갈지 고민할 시간 없이 추천받고 바로 결정!<br>

### 기술 스택:
|카테고리|기술|
|-|-|
|Frontend|TypeScript, Next.js, Zustand, TanStack Query|
|Backend (API Server)|Java, Spring Boot, WebClient|
|Backend (AI Server)|Python, FastAPI, CLOVA Studio|
|Deployment|Naver Cloud Platform (NCloud Kubernetes Service)|


<img width="700" alt="image" src="https://github.com/user-attachments/assets/6095e9b8-adee-4a91-922e-62aa33349bf1" />

<img width="700" alt="image" src="https://github.com/user-attachments/assets/4c1bded4-9076-4d5c-aa5d-c3e8b6ccc2ca" />

### 인프라 구조
[🔗 자세히 보기](https://github.com/odi-project/odi-backend/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%A1%B0)

---
### 주요 기능 소개
#### 1. 메인 페이지 (`CLOVA AI 사용`)
> 🤖 AI 인삿말과 🌤 실시간 날씨, 📍 맞춤 장소 추천을 한눈에 확인하는 시작 화면

<img width="350"  src="https://github.com/user-attachments/assets/0e2dfc91-8b42-4212-9d5d-eaff8c44ef4a" />

#### 2. 서비스 가이드 페이지
> 📖 오디와 함께하는 위치 추천 서비스 사용법을 간단하고 친절하게 안내

<img width="350"  src="https://github.com/user-attachments/assets/dccce6b9-f19a-4729-9b51-11cc5b5419c6" />

#### 3. 유형 선택 페이지
> 🍽 식당 또는 🏞 장소 중 오늘의 추천 유형을 선택하는 맞춤 탐색 시작점

<img width="350"  src="https://github.com/user-attachments/assets/c747db42-192a-49ed-9cbd-72628e5aefba" />

#### 4. 장소 추천 상세 페이지 (`CLOVA AI 사용`)
> 🏖 날씨·위치 기반의 오늘 가기 좋은 장소를 디테일하게 소개

<img width="350"  src="https://github.com/user-attachments/assets/ec6937d1-b29c-4519-b528-fea6b988a90e" />

#### 5. 식당 추천 상세 페이지 (`CLOVA AI 사용`)
> 🍜 오늘 날씨와 위치에 꼭 맞는 식당 정보를 상세하게 제공

<img width="350"  src="https://github.com/user-attachments/assets/e7027775-a40c-4809-a8ea-dbd76be2e5ce" />




