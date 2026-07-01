# Plan 11 — 상품 분석 페이지 디자인 문서

> 브랜드별 상품 분석 페이지 `/brands/[brandId]/products`. 매출 페이지와 동일한 상단 쇼핑몰 탭 + 상품정보(상품명/판매가/원가 인라인 편집) + 판매정보(수량/매출/비중/전월 동기간 증감).

## 1. 목표 & 범위

- **목표**: 브랜드별 상품 분석. 각 쇼핑몰별로 상품 목록 + 판매 성과를 한 화면에서 비교.
- **범위 (In)**:
  - `/brands/[brandId]/products` 신규 라우트 (기존 stub 교체)
  - 상단 쇼핑몰 탭 (매출 페이지 동일 패턴)
  - 기간 필터 (매출 페이지와 동일)
  - 상품정보 섹션: 상품명 / 판매가 / 원가 (인라인 편집)
  - 판매정보 섹션: 상품명 / 판매수량 / 매출액 / 비중 / 전월 동기간 증감
  - `catalog_products.cost` 컬럼 신설
  - 원가 UPDATE API
  - 자사몰(cafe24) 상품은 `catalog_products` 기반, 스마트스토어는 `order_items` 파생
  - 판매 없는 상품도 모두 표시 (LEFT JOIN)
  - 기본 정렬: 매출액 DESC
- **범위 (Out)**:
  - 광고 컬럼 (Plan 12 통합 ROAS에서 추가)
  - 상품 상세 페이지 (`/products/[product_no]` 별도)
  - 카테고리별 분류 (product_category_map 이관 필요, 별도)
  - 원가 이력 관리 (변경 히스토리 저장)
  - 스마트스토어 syncProducts (Plan 13 이후)

## 2. 핵심 결정 (확정)

| 항목 | 값 |
|---|---|
| UI 구조 | 상단 쇼핑몰 탭 (전체 없음 — 각 몰별로 분리 조회) |
| 데이터 매칭 | `product_name` 기반 (`order_items.product_name` ↔ `catalog_products.product_name`) |
| 원가 저장 | `catalog_products.cost numeric NULL` |
| 원가 수정 | 상품정보 표에서 인라인 편집 (Plan 10 자격증명 별칭 편집 패턴) |
| 원가 수정 권한 | 자사몰(cafe24 catalog_products 존재) 상품만 |
| 스마트스토어 상품 목록 | `order_items` DISTINCT product_name 파생 (자체 sync 없음) |
| 광고 컬럼 | 제외 |
| default 날짜 | 당월 (매출 페이지와 동일 preset 5종) |
| default 탭 | 첫 등록된 mall (자사몰 or 브랜드스토어 등) |
| 판매 없는 상품 표시 | ✅ 모든 상품 표시 (0/-으로) |
| 기본 정렬 | 매출액 DESC |
| Data fetch | Server Component + URL query params (매출 페이지와 동일) |

## 3. 아키텍처

### 3.1 데이터 소스

**자사몰 탭 (cafe24):**
- 상품 목록: `catalog_products WHERE brand_id + product_name IS NOT NULL`
- 판매 데이터: `order_items JOIN orders WHERE mall_type='자사몰'` + product_name LEFT JOIN
- 원가: `catalog_products.cost` (편집 가능)

**스마트스토어 탭:**
- 상품 목록: `order_items DISTINCT product_name JOIN orders WHERE mall_type=?`
- 판매 데이터: 위와 동일 (같은 쿼리)
- 원가: N/A (표시하지 않음 또는 '—')

### 3.2 컴포넌트 구조

```
app/(dashboard)/brands/[brandId]/products/
├── page.tsx                        # ★ 본격 구현 (기존 stub 교체)
└── loading.tsx                     # ★ skeleton

components/products/                  # ★ 신규 디렉토리
├── products-page.tsx                # main container
├── mall-tabs.tsx                    # 쇼핑몰 탭 ('use client', 매출과 동일 패턴)
├── date-range-filter.tsx            # 재사용 or 신규
├── product-info-table.tsx           # 상품정보 (상품명/판매가/원가)
├── product-cost-editor.tsx          # 인라인 편집 ('use client')
└── product-sales-table.tsx          # 판매정보 (수량/매출/비중/증감)

lib/queries/products.ts               # ★ 신규
app/api/catalog-products/[id]/update-cost/route.ts  # ★ 신규 POST
```

### 3.3 RPC 함수 (Postgres 서버 aggregate)

**`get_product_mall_list(p_brand_id uuid)` → text[]**
- orders.mall_type + catalog_products.brand_id 합쳐서 DISTINCT mall_type
- 자사몰이 catalog_products에만 있고 orders 없는 경우도 포함

**`get_product_sales(p_brand_id uuid, p_mall text, p_from date, p_to date, p_prev_from date, p_prev_to date)` → TABLE**
- Current 기간 + 이전 기간 동시 조회
- product_name, current_qty, current_amount, prev_amount
- 판매 없는 상품도 포함 (LEFT JOIN with catalog_products)
- 매출액 DESC 정렬

**`get_product_info(p_brand_id uuid, p_mall text)` → TABLE**
- 자사몰: catalog_products의 모든 상품 + order_items 상품명 UNION (unique)
- 스마트스토어: order_items DISTINCT product_name
- 컬럼: catalog_product_id (NULL 가능), product_name, price, cost

## 4. UI 세부 스펙

### 4.1 상품정보 섹션 컬럼

| 컬럼 | 데이터 | 편집 |
|---|---|---|
| 상품명 | product_name | 읽기 전용 |
| 판매가 | catalog_products.price (자사몰) or NULL | 읽기 전용 |
| 원가 | catalog_products.cost or NULL | ✏️ 인라인 편집 (자사몰만) |

- 스마트스토어 탭: 판매가/원가 컬럼 표시 X 또는 '—'

### 4.2 판매정보 섹션 컬럼

| 컬럼 | 계산 |
|---|---|
| 상품명 | product_name |
| 판매수량 | SUM(order_items.qty) WHERE date IN range AND mall_type = ? |
| 매출액 | SUM(order_items.amount) 조건 동일 |
| 비중 | 상품 매출 / 전체 매출 × 100 |
| 전월 동기간 증감 | (현 매출 - 전 매출) / 전 매출 × 100 (전=0이면 '신규') |

- 판매 없어도 모든 상품 행 표시 (`판매수량=0`, `매출액=0`, `비중=0%`, `증감='—'`)
- 기본 정렬: 매출액 DESC

### 4.3 인라인 원가 편집

- 원가 셀 클릭 → input 활성화 (숫자만, 원 단위)
- Enter 또는 blur → API 호출: `POST /api/catalog-products/[id]/update-cost` body `{cost: number}`
- 성공 시 `router.refresh()` — 서버 데이터 재조회
- 실패 시 error 표시

### 4.4 페이지 흐름

```
[사용자] /brands/[id]/products
  ↓
Server Component (page.tsx):
  ↓ brand + 쇼핑몰 list + 상품정보 + 판매정보 (RPC 병렬)
  ↓ default: mall = 첫 번째 mall, from = 월초, to = 어제
  ↓ prev_from/prev_to = 이전 달 동기간 자동 계산
  ↓
<ProductsPage>:
  <MallTabs> + <DateRangeFilter>
  <ProductInfoTable>  (인라인 편집)
  <ProductSalesTable> (매출순)
```

## 5. 데이터 흐름 상세

### 5.1 default 기간 계산

- `from = 월초` (KST)
- `to = 어제` (KST)
- 오늘 = 1일이면 → 전월 전체
- 전월 동기간:
  - `prev_from = from - 1개월`
  - `prev_to = to - 1개월`

### 5.2 RPC 예시 (get_product_sales)

```sql
CREATE OR REPLACE FUNCTION get_product_sales(
  p_brand_id uuid,
  p_mall text,
  p_from date,
  p_to date,
  p_prev_from date,
  p_prev_to date
)
RETURNS TABLE (
  product_name text,
  current_qty bigint,
  current_amount numeric,
  prev_amount numeric
) LANGUAGE sql STABLE SECURITY INVOKER AS $$
  WITH product_universe AS (
    -- 자사몰: catalog_products UNION order_items
    SELECT product_name FROM catalog_products
      WHERE brand_id = p_brand_id
      AND p_mall = '자사몰' OR p_mall LIKE '%자사몰%'
    UNION
    SELECT DISTINCT oi.product_name
      FROM order_items oi
      JOIN orders o ON o.id = oi.order_id
      WHERE o.brand_id = p_brand_id AND o.mall_type = p_mall
  ),
  current_sales AS (
    SELECT oi.product_name,
           SUM(oi.qty)::bigint AS qty,
           SUM(oi.amount) AS amount
    FROM order_items oi
    JOIN orders o ON o.id = oi.order_id
    WHERE o.brand_id = p_brand_id
      AND o.mall_type = p_mall
      AND o.date >= p_from AND o.date <= p_to
      AND o.is_cancelled = false
    GROUP BY oi.product_name
  ),
  prev_sales AS (
    SELECT oi.product_name,
           SUM(oi.amount) AS amount
    FROM order_items oi
    JOIN orders o ON o.id = oi.order_id
    WHERE o.brand_id = p_brand_id
      AND o.mall_type = p_mall
      AND o.date >= p_prev_from AND o.date <= p_prev_to
      AND o.is_cancelled = false
    GROUP BY oi.product_name
  )
  SELECT pu.product_name,
         COALESCE(cs.qty, 0),
         COALESCE(cs.amount, 0),
         COALESCE(ps.amount, 0)
  FROM product_universe pu
  LEFT JOIN current_sales cs ON cs.product_name = pu.product_name
  LEFT JOIN prev_sales ps ON ps.product_name = pu.product_name
  ORDER BY COALESCE(cs.amount, 0) DESC;
$$;
```

## 6. 파일 변경 요약

```
order-manager-saas/
├── supabase/migrations/
│   ├── 022_catalog_products_cost.sql        # ★ 신규
│   └── 023_products_analysis_rpcs.sql       # ★ 신규
├── app/api/catalog-products/[id]/update-cost/route.ts   # ★ 신규
├── app/(dashboard)/brands/[brandId]/products/
│   ├── page.tsx                             # ★ 본격 구현 (기존 stub 교체)
│   └── loading.tsx                          # ★ 신규
├── components/products/                     # ★ 신규 디렉토리
│   ├── products-page.tsx
│   ├── mall-tabs.tsx
│   ├── date-range-filter.tsx
│   ├── product-info-table.tsx
│   ├── product-cost-editor.tsx
│   └── product-sales-table.tsx
└── lib/queries/products.ts                  # ★ 신규
```

## 7. 검증 시나리오

1. **팔레오 브랜드 products 페이지 진입**: 쇼핑몰 탭 (자사몰/브랜드스토어/도깨비나라) + 기간 default 당월 + 첫 탭 자동 선택
2. **자사몰 탭**: catalog_products의 모든 상품 + order_items 파생 상품 UNION → 매출순
3. **브랜드스토어 탭**: order_items DISTINCT product_name → 매출순
4. **원가 편집**: 자사몰 탭에서 원가 셀 클릭 → input → 값 입력 → Enter → 저장 후 새로고침 반영
5. **스마트스토어 탭 원가**: '—' 표시 (편집 X)
6. **기간 preset 변경**: 당월 → 전월 → 판매 데이터 갱신, 전월 동기간은 -2개월 자동 계산
7. **판매 없는 상품**: 판매수량=0, 매출액=0, 비중=0%, 증감='—' 표시

## 8. 위험 + 완화

| 위험 | 완화 |
|---|---|
| product_name 매칭이 오타로 실패 | 위험 감수 (사용자 요청). 판매 데이터에는 있지만 catalog_products에 없으면 order_items UNION으로 자동 포함 |
| catalog_products에 없는 상품에 원가 편집 필요 | 인라인 편집은 catalog_products 있을 때만. 스마트스토어는 편집 X |
| 원가 UPDATE의 RLS | brand_credentials 삭제 API 패턴 참고 — SECURITY INVOKER + brand 소유자 검증 |
| RPC 성능 (order_items 대량) | Plan 10 인덱스 재사용 + product_name 인덱스 추가 필요 시 |
| 상품 목록에 자사몰 아닌 mall의 잔여 데이터 | mall_type 필터 정확히 적용 |
| Plan 10 매출 페이지와 UI 중복 | MallTabs/DateRangeFilter 재사용 or 복사. 지금은 복사 (컨텍스트 독립) |
| product_name이 매우 긴 경우 | 표에 max-w + truncate |
| 원가 편집 시 동시성 | 마지막 저장이 이김. 이력 관리 없음 (범위 외) |

## 9. Plan 11 이후

- Plan 12: 광고비 vs 매출 통합 ROAS (orders + ad_stats + product 분리)
- 카테고리별 매출 (product_category_map)
- 상품 상세 페이지 (`/products/[product_no]` — 이력, 이미지, 판매 추이)
- 원가 변경 이력 저장 (product_cost_history 테이블)
- 스마트스토어 syncProducts (별도 Plan)
