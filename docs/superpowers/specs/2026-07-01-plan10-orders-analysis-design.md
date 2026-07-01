# Plan 10 — 매출 분석 페이지 디자인 문서

> 브랜드별 매출 분석 페이지 `/brands/[brandId]/orders`. 상단 쇼핑몰 탭 + 기간 필터 + KPI 8 + 일별 표 + 상품순위 top10 + 방문자/유입경로(cafe24 only). cafe24 analytics API sync 신규 추가로 방문자수/구매전환률 제공.

## 1. 목표 & 범위

- **목표**: SaaS의 본격 매출 분석 페이지. 옛 order-manager 결산조회 UI 풍부함을 SaaS Next.js로 재구현. cafe24 analytics API 통합으로 방문자/전환률 제공.
- **범위 (In)**:
  - 신규 라우트 `/brands/[brandId]/orders` (기존 stub 교체)
  - 쇼핑몰 탭 (등록된 자격증명 + orders mall_type union 기반 동적)
  - 기간 필터 (당월 default, preset 5종)
  - KPI 8 (매출/건수/최종매출/환불/객단가/방문자/전환률/신규)
  - 일별 매출 표 + 상품순위 top10 + 유입경로 (cafe24)
  - cafe24Adapter.syncAnalytics 신규 (visitors 테이블 upsert)
  - visitors 테이블 신규 (migration 015)
  - pg_cron `enqueue_analytics` 매일 03시 KST
- **범위 (Out)**:
  - 스마트스토어 방문자수 (네이버 커머스 API에 없음)
  - 신규/재구매 상세 분석 화면 (옛 결산조회의 진행률 바 등)
  - 카테고리별 매출 (product_category_map 이관 필요, 별도 Plan)
  - 광고 통합 ROAS (Plan 12 후속)

## 2. 핵심 결정 (확정)

| 항목 | 값 |
|---|---|
| UI | 상단 쇼핑몰 탭 (전체 + 등록 mall_type별) |
| 콘텐츠 | KPI 8 + 일별 표 + 상품순위 top10 + 유입경로(cafe24 only) |
| 방문자 sync | `cafe24Adapter.syncAnalytics` 신규 (Plan 5 패턴) |
| 스마트스토어 방문자 | 미적용 (네이버 커머스 API에 방문통계 없음) |
| 기본 날짜 | 당월 (preset: 7일/30일/당월/전월/사용자) |
| Data fetch | Server Component + URL query params (탭/기간) |
| 상태 관리 | URL params (탭·기간이 URL로 저장 — 공유·새로고침 안전) |
| 탭 활성 표시 | shadcn tabs 또는 자체 button + query param 기반 |
| Visitors sync 실패 처리 | Plan 5 syncOrders 패턴 — retryable=true |
| 상품 top10 소스 | `order_items` GROUP BY product_name |

## 3. 아키텍처

### 3.1 데이터 흐름

```
[pg_cron 매일 03:00 KST]
  ↓ enqueue_analytics
  ↓ INSERT INTO sync_jobs (channel='cafe24', job_type='analytics')
  ↓
[sync-worker poll (5s)]
  ↓ pick_pending_job → cafe24Adapter.syncAnalytics(creds, ctx)
  ↓
cafe24 analytics API 호출:
  - GET /visitors/view (전체 방문자 + 일별) — ca-api.cafe24data.com
  - GET /visitpaths/domains (유입경로)
  ↓ visitors 테이블 upsert (brand_id, mall_type, date UNIQUE)
```

```
[사용자] /brands/[id]/orders?mall=자사몰&from=2026-07-01&to=2026-07-31
  ↓
Server Component (page.tsx):
  ↓ brand 조회 + 쇼핑몰 탭 데이터 (등록 mall list) + 8 병렬 쿼리
  ↓ Promise.all([kpis, daily, productRanking, visitors, trafficSources, ...])
  ↓
Client interactive components:
  - MallTabs (탭 클릭 → URL 갱신)
  - DateRangeFilter (preset/custom → URL 갱신)
  - KpiCards, DailyOrdersTable, ProductRankingTable, VisitorStatsCard, TrafficSourcesTable
```

### 3.2 컴포넌트 구조

```
app/(dashboard)/brands/[brandId]/orders/
└── page.tsx                            # ★ Server Component 신규 (기존 stub 교체)

components/orders/                       # ★ 신규 디렉토리
├── orders-page.tsx                     # main container (탭 + 필터 + 렌더)
├── mall-tabs.tsx                       # 쇼핑몰 탭 ('use client')
├── date-range-filter.tsx               # 기간 filter ('use client')
├── orders-kpi-cards.tsx                # 8 KPI 카드
├── daily-orders-table.tsx              # 일별 매출/건수 표
├── product-ranking-table.tsx           # 상품순위 top10
├── visitor-stats-card.tsx              # 방문자 KPI + 전환 (cafe24)
└── traffic-sources-table.tsx           # 유입경로 (cafe24)

lib/queries/orders.ts                    # ★ 신규 쿼리 헬퍼
```

### 3.3 라우팅 & 상태

- URL: `/brands/[brandId]/orders?mall={mall_type|all}&from=YYYY-MM-DD&to=YYYY-MM-DD`
- default: mall=all, from=월초, to=어제
- 탭 클릭/기간 변경 시 URL query 갱신 (`router.push`)
- Server Component가 searchParams 받아 쿼리 실행

## 4. KPI 정의 (8개)

| # | 이름 | 계산 |
|---|---|---|
| 1 | **총 주문금액** | orders.total_amount SUM WHERE is_cancelled=false AND date IN range AND (mall_type=? OR mall='all') |
| 2 | **주문 건수** | orders COUNT (조건 동일) |
| 3 | **최종 매출** | (총 주문금액) - (환불 금액) |
| 4 | **환불 금액** | orders.total_amount SUM WHERE is_cancelled=true (조건 동일) |
| 5 | **객단가** | 총 주문금액 / 주문 건수 (0 division → '—') |
| 6 | **방문자수** (cafe24만) | visitors.unique_visits SUM WHERE mall_type=? AND date IN range |
| 7 | **구매 전환률** (cafe24만) | (주문 건수 / 방문자수) × 100 (방문자=0 → '—') |
| 8 | **신규 주문 비율** (자사몰만) | (is_new=true 건수 / 전체 건수) × 100 |

## 5. 데이터 소스

### 5.1 orders + order_items (기존)
- KPI 5개 (1~5)
- 일별 매출 (GROUP BY date)
- 상품 top10 (order_items GROUP BY product_name — qty SUM + amount SUM)

### 5.2 visitors (신규 테이블)
- KPI 2개 (6~7) — cafe24만
- 유입경로 (metadata JSON에서 추출)

### 5.3 visitors 테이블 스키마

```sql
CREATE TABLE visitors (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id uuid NOT NULL REFERENCES brands(id) ON DELETE CASCADE,
  channel_account text NOT NULL,          -- cafe24 mall_id (예: 'paleo')
  mall_type text NOT NULL,                -- 사용자 별칭 (예: '팔레오 자사몰')
  date date NOT NULL,
  total_visits int NOT NULL DEFAULT 0,    -- 전체 방문자
  unique_visits int NOT NULL DEFAULT 0,   -- 순 방문자
  metadata jsonb DEFAULT '{}'::jsonb,     -- inflows(유입경로), 기타
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE(brand_id, mall_type, date)
);

-- RLS
ALTER TABLE visitors ENABLE ROW LEVEL SECURITY;
CREATE POLICY visitors_owner ON visitors
  FOR ALL
  USING (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = visitors.brand_id AND brands.owner_id = auth.uid()
  ));
```

## 6. cafe24Adapter.syncAnalytics 실 구현

**입력:**
- `creds: { mallId, accessToken }`
- `ctx: { brandId, channelAccount, dateRangeStart?, dateRangeEnd? }`

**흐름:**
1. default 범위: `startDate = 어제 - 30일`, `endDate = 어제` (KST)
2. GET `https://ca-api.cafe24data.com/visitors/view?mall_id={mallId}&shop_no=1&start_date=&end_date=&date_type=date`
   - 응답: 일별 방문자수 list
3. GET `https://ca-api.cafe24data.com/visitpaths/domains?mall_id={mallId}&shop_no=1&start_date=&end_date=`
   - 응답: 유입경로 domain별
4. visitors 테이블 upsert:
   - 일별 각 date에 대해 { brand_id, channel_account=mallId, mall_type=ctx.channelAccount, date, total_visits, unique_visits, metadata: { inflows } }
   - onConflict: 'brand_id,mall_type,date'
5. 반환: `{ ok:true, rowsUpserted, meta:{days, inflow_count} }`

**에러:**
- 401 access_token 만료 → retryable=true (Plan 5 refresh 자동 처리)
- 4xx/5xx → retryable=true
- 필수 인자 누락 → retryable=false

## 7. pg_cron enqueue_analytics

```sql
-- migration 016 (015는 visitors 테이블 신설이라 별도)
SELECT cron.schedule(
  'enqueue_analytics',
  '0 18 * * *',  -- UTC 18 = KST 03:00
  $$
  INSERT INTO sync_jobs (brand_id, credential_id, channel, job_type, scheduled_at)
  SELECT bc.brand_id, bc.id, bc.channel, 'analytics', now()
  FROM brand_credentials bc
  WHERE bc.channel = 'cafe24' AND bc.status = 'active'
  $$
);
```

- Plan 4 JOB_TYPE_TO_METHOD에 `analytics: 'syncAnalytics'` 추가

## 8. UI 컴포넌트 세부 스펙

### 8.1 orders-page.tsx (main container)

```typescript
'use client'
// Props: brand, malls, kpis, daily, productRanking, visitors, trafficSources, mall, from, to
// 렌더: <MallTabs> + <DateRangeFilter> + <KpiCards> + <DailyOrdersTable> + <ProductRankingTable>
//       + (mall === 자사몰 계열이면) <VisitorStatsCard> + <TrafficSourcesTable>
```

### 8.2 mall-tabs.tsx

- Props: `malls: string[]`, `activeMall: string`, `brandId: string`, `range: DateRange`
- 각 mall 클릭 시 URL query `?mall=...&from=...&to=...` push
- 활성 탭 표시 (bg-foreground text-background)

### 8.3 date-range-filter.tsx

- Plan 8 date-range-filter.tsx 재사용 가능 (preset 5종 + custom date input)
- 다만 default가 '당월'로 다름

### 8.4 orders-kpi-cards.tsx

- 8 KPI 카드 (mall이 cafe24 계열이면 방문자/전환 표시, 자사몰이면 신규비율 표시)
- 4×2 grid (모바일 2×4)

### 8.5 daily-orders-table.tsx

- 일별 매출/건수/객단가 표 (범위 내 모든 날짜)

### 8.6 product-ranking-table.tsx

- 상품 top10 — order_items GROUP BY product_name
- 컬럼: 상품명 / 판매 수량 / 매출액 / 매출 비중

### 8.7 visitor-stats-card.tsx (cafe24 only)

- 방문자 KPI 카드 + 구매전환률 차트 (일별 mini AreaChart, 옵션)
- 상단 요약: 방문자 SUM / 순방문자 SUM / 구매전환률

### 8.8 traffic-sources-table.tsx (cafe24 only)

- 유입경로 도메인별 방문 수 표 (top 10)

## 9. 파일 변경 요약

```
order-manager-saas/
├── supabase/migrations/
│   ├── 015_visitors_table.sql                       # ★ 신규
│   └── 016_enqueue_analytics_cron.sql               # ★ 신규
├── lib/adapters/cafe24.ts                            # ★ syncAnalytics 시그니처(throw) 추가
├── lib/queries/orders.ts                             # ★ 신규
├── server/sync-worker/lib/adapters.js                # ★ syncAnalytics 실 구현 + JOB_TYPE 추가
├── app/(dashboard)/brands/[brandId]/orders/page.tsx  # ★ 본격 구현 (기존 stub 교체)
└── components/orders/                                # ★ 신규 디렉토리 (컴포넌트 8개)
```

## 10. 검증 시나리오

1. **팔레오 브랜드 orders 페이지 진입**: `?mall=all` (default) → 쇼핑몰 탭 4개 (전체 + 팔레오 자사몰 + 브랜드스토어 + 도깨비나라) + KPI 8 (all이라 방문자/전환 제외)
2. **자사몰 탭 클릭**: URL `?mall=팔레오 자사몰` + KPI 8 전체 표시 + 방문자/전환 카드 + 유입경로 표
3. **브랜드스토어 탭 클릭**: KPI 5 (방문자/전환/신규 제외) + 일별 + 상품 top10
4. **기간 preset 변경**: 당월 → 전월 클릭 → URL 갱신 → 자동 refetch
5. **자격증명 없는 브랜드 (아프리모)**: 쇼핑몰 탭 없음 + "쇼핑몰이 등록되지 않았습니다" 안내
6. **cafe24 analytics 수동 sync 검증**: SQL manual enqueue → visitors 행 추가 → 페이지에 방문자수 표시
7. **모바일 (dev tools)**: KPI 4×2 → 2×4, 탭 가로 스크롤

## 11. 위험 + 완화

| 위험 | 완화 |
|---|---|
| cafe24 analytics API가 인증 만료 (Plan 5 refresh와 별개) | 같은 자격증명이라 refresh 자동. 401 시 retryable=true |
| visitors 테이블 데이터가 없는 초기 상태 | KPI 6/7이 0/'—'로 표시. 안내 카드 추가 |
| PostgREST 1000행 limit | Plan 9 fix 패턴으로 orders 조회 시 페이지네이션 loop |
| Server Component + query params 매번 fetch (SWR 없음) | URL query 변경 시 Next.js router.push → server refetch. 정상 동작. 캐시 원한다면 후속 SWR 마이그레이션 |
| 자사몰 아닌 mall_type이 cafe24 계열인지 판단 (탭 조건 분기) | visitors 테이블에 mall_type 매칭 행이 있으면 cafe24, 없으면 스마트스토어 |
| 상품 top10 GROUP BY product_name — 같은 상품명 다른 mall 합산 | 의도한 동작. 상품별 mall 분리는 후속 |
| 스마트스토어 방문자 미적용 → 페이지 UI 조건 분기 | mall=자사몰(cafe24)일 때만 방문자 카드/유입 표시. 다른 mall은 자연스럽게 hide |
| Plan 4 syncAnalytics 잡이 orders/products와 같이 몰릴 수 있음 | pg_cron 03시 KST — orders/products는 08시 KST. 시간 분리 |

## 12. Plan 10 이후

- Plan 11: 상품 분석 페이지 (`/products` — catalog_products + order_items 상품별 매출/재고/이미지)
- Plan 12: 광고비 vs 매출 통합 ROAS (orders + ad_stats join)
- 카테고리별 매출 (product_category_map 이관)
- Google Ads / Meta 어댑터
