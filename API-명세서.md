<html><head></head><body><p>물론입니다! 아래는 위 API 명세서를 마크다운 형식으로 정리한 내용입니다:</p>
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
<p>필요하시면 이 내용을 <code inline="">.md</code> 파일로도 제공해드릴 수 있어요.</p></body></html>