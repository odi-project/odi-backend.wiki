쿠버네티스를 처음 다루다 보면 Service 타입 LoadBalancer를 만들면 외부 접속이 되고, <br>
또 VPC 안에는 NAT Gateway도 추가로 필요하다고 해서 헷갈릴 때가 많습니다. <br><br>

이번 글에서는 NAT Gateway와 LoadBalancer가 각각 어떤 역할을 하는지, <br>
그리고 왜 둘 다 필요한지 정리해 보겠습니다. <br>

### LoadBalancer: 외부에서 들어오는 문
쿠버네티스에서 type: LoadBalancer로 서비스를 만들면, <br>
클라우드 벤더(NCP, AWS, GCP 등)가 자동으로 Public Load Balancer를 생성합니다. <br>

- 방향: 외부 → 내부 (Inbound)
- 용도: 브라우저, 앱 사용자가 클러스터 서비스에 접근할 때 사용
- 특징:
    - 클라우드에서 공인 IP / DNS 제공 (...kr.lb.naverncp.com)
    - 사용자가 도메인(CNAME)으로 연결 가능
    - 여러 파드로 트래픽 분산 (로드밸런싱)

👉 쉽게 말하면 외부 사용자가 서비스에 들어오는 입구입니다. <br>

### NAT Gateway: 내부에서 나가는 문
반대로, 클러스터 내부(Node, Pod)는 보안상 Private Subnet에 위치하는 경우가 많습니다. <br>
이 경우 직접 인터넷으로 나갈 수 없는데, 바로 이때 필요한 게 NAT Gateway입니다. <br>

- 방향: 내부 → 외부 (Outbound)
- 용도:
    - Docker Hub에서 이미지 pull
    - 외부 API 호출 (결제, 날씨, 지도 등)
    - apt/yum/npm/pip 같은 패키지 다운로드
- 특징:
    - 내부 IP를 NAT Gateway의 공인 IP로 변환
    - 외부에서는 접근 불가 (단방향 통신)

👉 즉, 내부 파드/노드가 외부 인터넷으로 나가는 출구 역할을 합니다. <br>

### 비교
구분 | LoadBalancer | NAT Gateway
-- | -- | --
방향 | 외부 → 클러스터 (Inbound) | 클러스터 → 외부 (Outbound)
주 사용처 | 사용자 요청, 서비스 공개 | 외부 API 호출, 이미지/패키지 다운로드
보안 | 외부 접근 가능 (방화벽 필요) | 외부에서 직접 접근 불가
IP | LB DNS / 공인 IP | NAT 공인 IP

### Kubernetes(NKS) 구조 예시
```
[User] ──> [Public LB] ──> [🔥Service: LoadBalancer] ──> [Pods]

[Pods/Nodes] ──> [🔥NAT Gateway] ──> [Internet Gateway] ──> [외부 API, Registry]
```

### 마무리
정리하자면, <br>
LoadBalancer = 외부에서 들어오는 문 <br>
NAT Gateway = 내부에서 나가는 문 <br><br>

쿠버네티스를 클라우드에서 운영한다면 이 두 가지를 반드시 이해하고 있어야, <br>
왜 특정 트래픽이 막히는지 빠르게 파악할 수 있습니다.

