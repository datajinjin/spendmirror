# SpendMirror 💳

> **소비 행동 분석 SaaS** — Vue 3 + Express.js + Prisma + PostgreSQL

---

## 기술 스택

```
Frontend   Vue 3 + Composition API + Pinia + Vue Router
           TailwindCSS + ECharts + Axios

Backend    Node.js + Express.js + TypeScript
           Prisma ORM + Zod (유효성 검사)
           jsonwebtoken + bcryptjs + multer

Database   PostgreSQL 15 + Redis 7
Infra      Docker Compose
```

---

## 프로젝트 구조

```
spendmirror/
├── docker-compose.yml
├── backend/                       # Express.js API 서버
│   ├── prisma/
│   │   └── schema.prisma          ← DB 스키마 (Prisma)
│   ├── src/
│   │   ├── index.ts               ← 서버 진입점
│   │   ├── app.ts                 ← Express 앱 설정
│   │   ├── config/env.ts          ← 환경변수 (Zod 검증)
│   │   ├── db/prisma.ts           ← Prisma 클라이언트 싱글톤
│   │   ├── api/
│   │   │   ├── middlewares/
│   │   │   │   ├── auth.ts        ← JWT Bearer 가드
│   │   │   │   └── errorHandler.ts← 전역 에러 핸들러
│   │   │   └── routes/
│   │   │       ├── auth.routes.ts
│   │   │       ├── upload.routes.ts  (multer + SSE)
│   │   │       ├── transaction.routes.ts
│   │   │       ├── dashboard.routes.ts
│   │   │       ├── insights.routes.ts
│   │   │       └── budget.routes.ts
│   │   ├── services/
│   │   │   ├── authService.ts     ← 회원가입·로그인·토큰 로테이션
│   │   │   ├── uploadService.ts   ← CSV 파싱·정제·카테고리 분류
│   │   │   └── analysisService.ts ← 구독탐지·충동분석·대시보드·인사이트
│   │   └── utils/
│   │       ├── jwt.ts             ← access/refresh token
│   │       └── password.ts        ← bcrypt
│   └── tests/
│       ├── unit/analysis.test.ts
│       └── integration/auth.test.ts
│
└── frontend/                      # Vue 3 SPA
    └── src/
        ├── services/api.ts        ← Axios + 자동 refresh
        ├── stores/                ← Pinia (auth, dashboard, transactions)
        ├── router/index.ts        ← Vue Router + auth guard
        ├── pages/                 ← Login/Register/Dashboard/Upload/Transactions/Insights/Settings
        └── components/            ← KpiCard, Charts, TransactionTable, InsightCard
```

---

## 실행 방법

### Docker로 전체 실행 (추천)

```bash
git clone <repo>
cd spendmirror

# 환경변수 설정
cp backend/.env.example backend/.env

# 전체 스택 실행
docker compose up -d

# DB 마이그레이션
docker compose exec backend npx prisma migrate dev --name init
```

| 서비스     | URL                       |
|-----------|---------------------------|
| Frontend  | http://localhost:5173     |
| API 서버  | http://localhost:4000     |
| Health    | http://localhost:4000/health |
| PostgreSQL| localhost:5432            |

---

### 로컬 개발 (Docker 없이)

```bash
# 1. PostgreSQL 실행 (Docker)
docker run -d --name pg \
  -e POSTGRES_USER=spendmirror \
  -e POSTGRES_PASSWORD=spendmirror1234 \
  -e POSTGRES_DB=spendmirror \
  -p 5432:5432 postgres:15-alpine

# 2. Backend 실행
cd backend
cp .env.example .env        # DATABASE_URL 등 확인
npm install
npx prisma migrate dev --name init
npm run dev                  # http://localhost:4000

# 3. Frontend 실행 (새 터미널)
cd frontend
npm install
npm run dev                  # http://localhost:5173
```

---

### 테스트

```bash
cd backend
npm test              # 전체
npm run test:unit     # 단위 테스트만
npm run test:integration  # API 통합 테스트
```

---

## API 엔드포인트

```
POST /api/auth/register          회원가입
POST /api/auth/login             로그인
POST /api/auth/refresh           토큰 갱신
POST /api/auth/logout            로그아웃
GET  /api/auth/me                내 정보

POST /api/uploads                CSV 업로드
GET  /api/uploads                업로드 이력
GET  /api/uploads/:id/progress   SSE 진행률

GET  /api/transactions           거래 목록
PATCH /api/transactions/:id/emotion  감정 태그

GET  /api/dashboard              대시보드 집계
GET  /api/insights               인사이트 목록
PATCH /api/insights/:id/read     읽음 처리

PUT  /api/budgets                예산 설정
GET  /api/budgets                예산 목록

DELETE /api/users/me             계정 삭제
```

---

## 충동소비 점수 알고리즘

```
+30  야간 결제 (22시 ~ 05시)
+25  고빈도 소액결제 (당일 동일 카테고리 3회+, 1만원 이하)
+20  감정태그 = 충동구매·스트레스·심심함
+15  월 예산 80% 초과 후 결제
+10  카테고리 월 평균 2배 초과
최대 100점 (30점 이상 = 충동소비 마킹)
```

## 반복결제 탐지

```
동일 상점 + 동일 금액 → 25~35일 간격 3회 이상 = 월정액(30일)
                       →  6~ 8일 간격 3회 이상 = 주정액(7일)
```

---

## 시연 시나리오

1. 회원가입 → 로그인
2. `backend/tests/fixtures/sample.csv` 업로드
3. SSE로 분석 진행률 실시간 확인
4. 대시보드에서 월별 지출·충동소비 점수 확인
5. 거래 내역에서 감정 태그 입력
6. 인사이트 페이지에서 절약 제안 확인
