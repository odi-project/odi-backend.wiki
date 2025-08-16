쿠버네티스를 처음 공부하면, Service: LoadBalancer만으로도 외부 접속이 되는데 <br>
왜 Ingress라는 걸 또 쓰는지 헷갈릴 때가 많습니다. <br><br>

이번 글에서는 Ingress와 LoadBalancer의 차이를 정리하고, <br> 
왜 Ingress를 쓰는 게 좋은 상황이 많은지 살펴보겠습니다. <br>

### LoadBalancer: 서비스 하나당 LB 하나
쿠버네티스에서 type: LoadBalancer를 지정하면 <br>
클라우드 벤더(NCP, AWS, GCP 등)가 자동으로 Public Load Balancer를 생성합니다. <br>

- 특징
    - 서비스 하나 = LB 하나
    - 클라우드에서 외부 DNS/IP 제공 (...kr.lb.naverncp.com)
    - TCP/UDP 단위 트래픽 전달 (L4)


👉 단순히 “이 서비스 외부에서 열어줘!” 할 때 가장 빠른 방법입니다. <br>
하지만 서비스가 여러 개면 LB도 계속 늘어나 비용이 올라갑니다.<br>

### Ingress: 하나의 LB로 여러 서비스 라우팅
Ingress는 HTTP/HTTPS 트래픽 전용 라우터입니다. <br>
Ingress Controller(Nginx, Traefik, Kong 등)를 배포해 두고, <br>
Ingress 리소스에 규칙을 정의하면 하나의 LB로 여러 서비스를 나눌 수 있습니다. <br>

- 특징
    - L7 레벨 (URL/Host 기반 라우팅 가능)
    - 하나의 LB로 여러 서비스 분기
    - 도메인/경로 기반 라우팅 지원
    - TLS(HTTPS) 인증서 통합 관리 용이

👉 즉, Ingress는 단순한 LB보다 훨씬 애플리케이션 친화적인 라우팅을 제공합니다. <br>

### 비교
구분 | LoadBalancer Service | Ingress
-- | -- | --
레벨 | L4 (TCP/UDP) | L7 (HTTP/HTTPS)
구조 | 서비스마다 LB 필요 | LB 1개 + Ingress Controller
도메인/경로 분기 | 불가 | 가능
TLS 관리 | LB에서 일부 가능 | Ingress Controller에서 통합 관리
비용 | 서비스 개수만큼 증가 | LB 1개로 통합 가능

### 예시: 도메인/경로 분기
```
[User]
   ↓
[Public LB]
   ↓
[Ingress Controller]
   ├── www.example.com        → frontend-service
   ├── api.example.com        → backend-service
   └── www.example.com/blog   → blog-service
```

- LoadBalancer만 사용했다면 → LB가 3개 필요
- Ingress 사용 → LB는 1개, Ingress 규칙만 추가

### 마무리
- LoadBalancer = 외부 트래픽을 클러스터로 연결해주는 물리적 문
- Ingress = 그 문 안에서 “어디로 가야 하는지” 안내하는 안내 데스크

서비스가 하나라면 LoadBalancer만으로 충분하지만, <br>
서비스가 여러 개라면 Ingress를 사용하는 것이 비용과 운영 측면에서 훨씬 효율적입니다. <br>