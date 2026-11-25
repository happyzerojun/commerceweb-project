<div align="center">
  <img width="160" height="160" alt="영무마켓" src="images/logo.png" />
  <h1>영무마켓 (commerceweb)</h1>
  <p><strong>쇼핑몰 기능에 협업 필터링 추천과 Redis 캐시를 붙인 풀스택 커머스 서비스입니다.</strong></p>
  <p>상품 조회, 주문, 리뷰, 매출 통계와 내가 매긴 평점을 바탕으로 한 상품 추천을 만들었어요.<br/>
  혼자 만든 개인 프로젝트예요.</p>
  <p><b>개발 기간</b> : 2026.01.05 ~ 2026.01.10 &nbsp;·&nbsp; <b>개발</b> : 나영준 (1인)</p>
</div>

## 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **Frontend** | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat&logo=vite&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router_7-CA4245?style=flat&logo=reactrouter&logoColor=white) ![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat&logo=axios&logoColor=white) |
| **Backend** | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.4-6DB33F?style=flat&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat&logo=spring&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15-4169E1?style=flat&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=flat&logo=redis&logoColor=white) |
| **Infrastructure** | ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white) |
| **Test** | ![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=flat&logo=junit5&logoColor=white) ![Spring Security Test](https://img.shields.io/badge/Spring_Security_Test-6DB33F?style=flat&logo=spring&logoColor=white) |

## 화면

> 화면 속 상품, 계정, 주문은 시연용 가짜 데이터예요. 서비스를 로컬 Docker로 띄우고 직접 찍었어요.

<table>
  <tr>
    <td align="center"><img src="images/screens/home.png" width="440" alt="홈"/><br/><sub>로그인 후 홈: 상품, 주문, 매출, 리뷰로 이동</sub></td>
    <td align="center"><img src="images/screens/sales.png" width="440" alt="매출 통계"/><br/><sub>판매자 계정의 매출 통계 대시보드</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/screens/products.png" width="300" alt="상품 목록"/><br/><sub>카테고리별 상품 목록과 수량 선택</sub></td>
    <td align="center"><img src="images/screens/orders.png" width="300" alt="내 주문"/><br/><sub>내 주문 관리: 누적 결제 금액, 리뷰 작성, 주문 취소</sub></td>
  </tr>
</table>

추천 API는 평점 데이터가 있는 계정으로 호출하면 이렇게 응답해요 (`GET /api/recommendations?topN=5`, 상품 이름만 줄여서 옮겼어요).

```
에티오피아 원두 200g       평점 4.0 (1명)
그릭요거트 6개입           평점 4.5 (2명)
27인치 QHD 모니터          평점 5.0 (2명)
보조배터리 20000mAh        평점 4.0 (1명)
러닝화 에어쿠션            평점 5.0 (1명)
```
## 주요 기능

### 1. 협업 필터링 추천

`GET /api/recommendations`는 내가 평가한 상품을 기준으로, 나와 비슷하게 평가한 사용자가 좋게 본 상품을 보여 줘요.

1. 내가 평점을 남긴 상품 목록을 가져와요
2. 같은 상품을 평가한 사용자를 찾고, 공통으로 평가한 상품 수로 유사도를 매겨요
3. 유사도 상위 5명이 평가한 상품 중 내가 아직 평가하지 않은 것만 모아 점수를 계산해요
4. 점수 순으로 정렬해 `limit`개를 돌려줘요
5. 평가 기록이 없거나 비슷한 사용자가 없으면 평점이 높은 인기 상품으로 대신해요

결과는 Redis 캐시(`recommendations`, 사용자 ID 키)에 담아요. 추천 서비스 단위 테스트와 통합 테스트가 따로 있어요.

### 2. 상품과 인기 순위

- 상품 목록과 상세를 조회해요. 상품은 카테고리, 평균 평점, 평점 수, 조회수를 가지고 있어요
- `GET /api/products/trending/popular`, `/trending/trending`으로 인기 상품과 요즘 뜨는 상품을 따로 보여 줘요

### 3. 주문과 리뷰

- 주문 생성, 내 주문 조회, 주문 취소 (`/api/orders`)
- 상품별 리뷰 조회, 전체 조회, 작성, 수정, 삭제 (`/api/reviews`). 토큰에서 꺼낸 이메일로 작성자를 정해요
- 평점 모달에서 점수를 남기면 추천 계산의 입력이 돼요

### 4. 매출 통계

`GET /api/sales/stats`가 주문 데이터를 집계한 통계를 돌려주고, 프론트의 매출 통계 페이지가 이를 보여 줘요.

### 5. 로그인

- 회원가입·로그인은 JWT(`JwtProvider`)로 처리하고, 사용자 역할(`UserRole`)이 있어요
- 세션 없이 `JwtAuthenticationFilter`가 요청마다 토큰을 확인해요

## 구조

```mermaid
flowchart LR
  B["브라우저"] --> N["frontend<br/>React + Nginx :80"]
  N -->|"/api"| A["backend<br/>Spring Boot :8080"]
  A --> P[("PostgreSQL 15")]
  A --> R[("Redis 7<br/>추천 캐시")]
```

| 경로 | 내용 |
|---|---|
| `backend/api-server` | Spring Boot 서버. controller, service, repository, entity, dto, security/jwt, config |
| `frontend` | React 앱. 홈, 상품, 주문, 리뷰 관리, 매출 통계, 로그인, 회원가입 페이지와 평점 모달. 추천 섹션 컴포넌트는 있지만 아직 화면에 연결하지 않았어요 |
| `docker-compose.yml` | PostgreSQL, Redis, backend, frontend |
| `docker-compose.monitoring.yml`, `monitoring/` | 모니터링 설정 |
| `scripts/deploy.sh` | 배포 스크립트 |

## API

| 영역 | 주소 |
|---|---|
| 인증 | `POST /api/auth/signup` · `POST /api/auth/login` |
| 상품 | `GET /api/products` · `/{id}` · `/trending/popular` · `/trending/trending` |
| 주문 | `POST /api/orders` · `GET /api/orders/my` · `DELETE /api/orders/{orderId}` |
| 리뷰 | `/api/reviews` 작성, 상품별 조회, 전체 조회, 수정, 삭제 |
| 추천 | `GET /api/recommendations` |
| 통계 | `GET /api/sales/stats` |

## 테스트

| 대상 | 내용 |
|---|---|
| `JwtProviderTest` | 토큰 발급과 검증 |
| `ProductServiceTest` | 상품 서비스 |
| `RecommendationServiceTest` | 추천 알고리즘 단위 테스트 |
| `RecommendationIntegrationTest` | 추천 통합 테스트 |

## 실행

```bash
# 루트에 .env를 만들고 DB 계정과 JWT 비밀값을 채워요 (저장소에는 두지 않아요)
docker compose up -d
```

- frontend `80`, backend `8080`, PostgreSQL `5433`, Redis `6379`

---

<div align="center">
  <sub>영무마켓 · 개인 프로젝트</sub>
</div>
