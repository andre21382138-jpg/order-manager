# Plan 13 — 상품구분(카테고리) 그룹핑 디자인

**작성일**: 2026-07-01
**범위**: `c:\Users\Jangkwon\Desktop\order-manager-saas` (Next.js 16 App Router, Supabase Postgres)

---

## 배경

팔레오 자사몰(cafe24) 기준 실제 상품명은 **945개**이지만 사용자 관점 분석 단위는 **277개 상품구분(카테고리)** 이다. 예:

- `팔레오 고칼슘 산양유 프로틴 208g X 2통`, `~4통`, `~선물세트` → 상품구분 `산양유_고칼슘`
- `닥터스노트 관절연골 MSM 엠에스엠 2000 1박스` 외 옵션별 상품들 → 상품구분 `MSM`

Plan 11(상품 분석) / Plan 12(캠페인-상품 매칭)는 `product_name` 단위로 집계하기 때문에 사용자가 원하는 **"실질적으로 같은 상품끼리 묶어서 보는 뷰"** 를 제공하지 못한다. 이 스펙은 상품구분(category)을 정식 도메인 개념으로 도입해 상품 분석 페이지와 광고 매칭을 카테고리 단위로 재설계한다.

## 입력 데이터

사용자 제공 엑셀: `C:\Users\Jangkwon\Desktop\팔레오 자사몰 상품구분.xlsx`
- **Sheet1**, 3102 row
- 컬럼: `상품구분 | 상품코드 | 상품명 | 상품옵션 | 구성 | 쇼핑몰`
- 쇼핑몰 3종: `팔레오 카페24`, `팔레오 카페24_공구`, `팔레오 카페24_공구(메이커스)`

## 확인된 데이터 이슈

| 이슈 | 개수 | 처리 방침 |
|---|---|---|
| 상품명 → 여러 상품구분 | 29건 | UNIQUE 제약으로 last-write-wins upsert. Import 응답에 충돌 리스트 반환 → 편집 UI로 수정 |
| 상품코드 → 여러 상품구분 | 33건 | 상품코드는 참조용, 조회 키가 아니므로 무시 |
| 상품명 → 여러 상품코드 | 25건 | product_no는 참조용, 무시 |
| order_items에 product_no/option 없음 | — | 조회 키는 product_name |

## 결정 사항 (사용자 확정)

1. **매핑 조회 키**: `(brand_id, product_name)`. Excel의 쇼핑몰 컬럼은 무시(자사몰은 카페24 하나).
2. **Excel 재 import 정책**: 전체 교체. 브랜드의 기존 카테고리/매핑 모두 삭제 후 재구축.
3. **미매핑 상품**: 상품 분석 뷰에서 `미분류` 카테고리로 묶음. 경고 배지 표시.
4. **Plan 12 재설계**: `campaign_product_mappings`를 category 기반으로 재생성. 기존 실 사용 데이터는 아직 없음(스키마 폐기 가능).
5. **매핑 편집 UI**: 상품 분석 페이지 하단 accordion 서브섹션.
6. **카테고리별 광고비**: 해당 카테고리에 매칭된 모든 캠페인의 `ad_stats.cost` 합. 한 캠페인이 N개 카테고리에 매칭되면 cost는 각 카테고리에 중복 합산 (사용자 수용).
7. **원가 표시**: 카테고리 뷰에서는 원가/판매가 컬럼 제거. 원가비중만 `sum(cost*qty) / sum(amount)` 로 계산.

## 데이터 모델

### 신규 테이블

```sql
-- 브랜드별 카테고리 정의
CREATE TABLE product_categories (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id uuid NOT NULL REFERENCES brands(id) ON DELETE CASCADE,
  name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (brand_id, name)
);

CREATE INDEX idx_pc_brand ON product_categories(brand_id);

-- 상품명 → 카테고리 매핑
CREATE TABLE product_category_mappings (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id uuid NOT NULL REFERENCES brands(id) ON DELETE CASCADE,
  category_id uuid NOT NULL REFERENCES product_categories(id) ON DELETE CASCADE,
  product_no text NULL,             -- Excel 상품코드 참조 (조회에 사용 안 함)
  product_name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (brand_id, product_name)   -- 조회 유일성 보장. Excel 재 import 시 upsert dedupe
);

CREATE INDEX idx_pcm_brand_name ON product_category_mappings(brand_id, product_name);
CREATE INDEX idx_pcm_category ON product_category_mappings(category_id);
```

### 재설계: campaign_product_mappings (Plan 12 폐기 후 재생성)

```sql
DROP TABLE IF EXISTS campaign_product_mappings;

CREATE TABLE campaign_product_mappings (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id uuid NOT NULL REFERENCES brands(id) ON DELETE CASCADE,
  ad_unit_id uuid NOT NULL REFERENCES ad_units(id) ON DELETE CASCADE,
  category_id uuid NOT NULL REFERENCES product_categories(id) ON DELETE CASCADE,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (brand_id, ad_unit_id, category_id)
);

CREATE INDEX idx_cpm_ad_unit ON campaign_product_mappings(ad_unit_id);
CREATE INDEX idx_cpm_category ON campaign_product_mappings(category_id);
```

### RLS 정책 (3개 테이블 공통 패턴)

```sql
ALTER TABLE product_categories ENABLE ROW LEVEL SECURITY;
CREATE POLICY pc_owner ON product_categories
  FOR ALL
  USING (EXISTS (SELECT 1 FROM brands WHERE brands.id = product_categories.brand_id AND brands.owner_id = auth.uid()))
  WITH CHECK (EXISTS (SELECT 1 FROM brands WHERE brands.id = product_categories.brand_id AND brands.owner_id = auth.uid()));
-- product_category_mappings, campaign_product_mappings 도 동일 패턴 (owner_id = auth.uid())
```

## Excel Import 흐름

**엔드포인트**: `POST /api/brands/[brandId]/category-mappings/import`
- Content-Type: `multipart/form-data` (필드명 `file`)
- 처리:
  1. 인증 확인 + brand 소유권 검증
  2. `xlsx` 패키지로 첫 시트 파싱
  3. 헤더 검증 (`상품구분`, `상품코드`, `상품명` 컬럼 존재)
  4. Admin 클라이언트로 트랜잭션:
     - `DELETE FROM product_categories WHERE brand_id = ?` (CASCADE로 매핑도 삭제)
     - distinct 상품구분 → `product_categories` INSERT, id 반환
     - 각 row의 (product_no, product_name, category_id) → `product_category_mappings` INSERT
     - UNIQUE 충돌은 `ON CONFLICT (brand_id, product_name) DO UPDATE`로 last-write-wins
  5. 응답: `{ categoriesCount, mappingsCount, conflicts: [{ productName, chosenCategory, otherCategories: [] }], elapsedMs }`

**충돌 감지**: 파싱 단계에서 in-memory로 `Map<product_name, categories[]>` 만들고 length > 1인 경우 conflicts 배열에 기록.

## RPC 재작성 (migration 029)

### get_product_info — 유지, 매핑 관리 UI 전용

기존 023/024 정의 유지. 반환: `catalog_product_id, product_name, price, cost`. 매핑 관리 accordion 안 인라인 원가 편집기가 이 결과에 category 매핑을 클라이언트에서 join해서 표시한다.

### get_product_sales — 카테고리 기반으로 변경

```sql
DROP FUNCTION IF EXISTS get_product_sales(uuid, text, date, date, date, date);
CREATE FUNCTION get_product_sales(
  p_brand_id uuid,
  p_mall text,
  p_from date, p_to date,
  p_prev_from date, p_prev_to date
) RETURNS TABLE (
  category_id uuid,       -- '미분류'는 NULL
  category_name text,     -- '미분류' 리터럴
  qty bigint,
  amount numeric,
  prev_amount numeric,
  cost_total numeric,     -- catalog_products.cost * qty 합 (카페24만)
  ad_cost numeric,
  product_count integer   -- 이 카테고리에 속한 실제 상품명 수
) LANGUAGE sql STABLE ...
```

로직:
- `order_items` LEFT JOIN `product_category_mappings` ON product_name → category
- 매핑 없으면 category_name = '미분류' (NULL id)
- GROUP BY category
- ad_cost: `ad_stats` JOIN `campaign_product_mappings` ON ad_unit_id + category_id → SUM(cost)

## UI 변경

### /brands/[id]/products

**상단 통합 테이블** (기존 `ProductsUnifiedTable` 재작성):
| # | 상품구분 | 판매수량 | 매출액 | 원가비중 | 광고비 | 광고비중 | 상품 수 |
|---|---|---|---|---|---|---|---|
| 1 | 산양유_고칼슘 | 250개 | ₩12,500,000 | 42.1% | ₩350,000 | 2.8% | 8 |
| … | … | … | … | … | … | … | … |
| 마지막 | 미분류 ⚠️ | 45개 | ₩890,000 | — | — | — | 12 |

- 원가 / 판매가 컬럼 제거 (카테고리 뷰에서는 무의미)
- 매출 높은 순 기본, 카테고리명 클릭 시 소속 상품명 리스트 (drawer or accordion) — 향후

**하단 매핑 관리 (신규 컴포넌트 `MappingManager`)**:
- accordion 형태, 기본 접힘
- 헤더: `📌 매핑 관리 · 총 945건 · 미분류 12건`
- 열면:
  - `[Excel Import]` 버튼 → `MappingImportModal` 오픈
  - 검색창 + `[미분류만]` 필터 토글
  - 매핑 테이블: `상품명 | 상품구분 dropdown | 원가 인라인 편집`
    - dropdown 값 변경 시 PATCH API 호출, 성공 시 즉시 반영
    - `(미분류)` 옵션 포함
    - 원가 인라인 편집: catalog_products.cost 대상. Plan 11의 `ProductCostEditor` 컴포넌트 재사용 또는 유사 로직 재구현
    - catalog_products 미존재 상품(비카페24 sync)은 원가 편집 비활성화 표시

### /brands/[id]/ad-stats — 캠페인 매칭 모달 재작성

`ProductMappingModal` → 상품 리스트 대신 **카테고리 리스트** 노출:
- 쇼핑몰 선택 UI 제거 (mall_type 무시하므로)
- 캠페인명에서 단어 추출 → 카테고리명 자동 필터 (기존 로직 재사용, 대상만 category name)
- 다중 체크 → `[매칭]` 클릭 → `POST /api/campaigns/[unitId]/mappings` (body: `{ category_ids: string[] }`)

### API 재작성

- `POST /api/campaigns/[unitId]/mappings` — body를 `{ category_ids: string[] }`로 변경. 기존 매핑 delete 후 insert.
- `PATCH /api/brands/[brandId]/category-mappings/[mappingId]` — 단일 매핑의 category_id 변경 (인라인 편집용).

## Migration 순서

```
027_product_categories.sql              — 신규 테이블 2개 + RLS
028_recreate_campaign_product_mappings.sql — 기존 DROP + 재생성 + RLS
029_products_rpc_v2.sql                 — get_product_sales 재작성
```

Plan 12의 025, 026도 Supabase에 이미 적용된 경우를 대비해 028은 `DROP TABLE IF EXISTS`로 안전하게.

## 코드 변경 대상

**신규 파일**
- `supabase/migrations/027_product_categories.sql`
- `supabase/migrations/028_recreate_campaign_product_mappings.sql`
- `supabase/migrations/029_products_rpc_v2.sql`
- `app/api/brands/[brandId]/category-mappings/import/route.ts`
- `app/api/brands/[brandId]/category-mappings/route.ts` (GET list)
- `app/api/brands/[brandId]/category-mappings/[mappingId]/route.ts` (PATCH single)
- `components/products/mapping-manager.tsx`
- `components/products/mapping-import-modal.tsx`

**수정 파일**
- `lib/queries/products.ts` (ProductSalesRow → CategorySalesRow, getProductSales → getCategorySales, getMappingListWithCost 추가)
- `components/products/products-page.tsx` (mergeRows 삭제, category rows 직접 렌더)
- `components/products/products-unified-table.tsx` (컬럼 재정의: 상품구분 / 판매수량 / 매출액 / 원가비중 / 광고비 / 광고비중 / 상품 수)
- `components/products/product-cost-editor.tsx` (매핑 관리 테이블에서 재사용, 필요 시 소폭 수정)
- `components/ad-stats/product-mapping-modal.tsx` (카테고리 리스트로 재작성)
- `app/api/campaigns/[unitId]/mappings/route.ts` (product_names → category_ids)
- `package.json` — `xlsx` 추가

## 의존성 추가

`xlsx` (SheetJS Community Edition, MIT 라이센스). Node 서버 API 라우트에서 Excel 파싱용.

## YAGNI 제외

- LLM 기반 자동 카테고리 감지
- 카테고리 계층 (부모/자식)
- 매핑 변경 히스토리 / 롤백
- 여러 브랜드 간 카테고리 템플릿 공유
- mall_type 별 category 분리 (지금은 mall_type 무시)
- Excel 재 import 시 diff 미리보기

## Rollout / 검증

1. Supabase SQL Editor에서 027 → 028 → 029 순서 실행
2. `xlsx` npm 설치, 배포
3. `/brands/[팔레오]/products` 접속
4. `매핑 관리` 열고 `[Excel Import]` → 파일 업로드
5. 응답 확인: categoriesCount ~277, mappingsCount ~945, conflicts ~29건
6. 상단 표에서 상품구분별 매출 확인
7. `/brands/[팔레오]/ad-stats` → 캠페인 `[상품매칭]` → 카테고리 선택 → 저장
8. 상품 페이지에서 해당 카테고리 광고비 확인

## 위험 요소

- **트랜잭션**: Excel import는 CASCADE 삭제 → 대량 insert. 실패 시 부분 상태 방지 위해 admin 클라이언트에서 순차 진행 (Supabase가 다중 문 트랜잭션을 직접 지원 안 하므로) — 실패 시 categories만 지워지고 mappings 재구축 실패 케이스 발생 가능. Migration 029의 get_product_sales가 미분류로 fallback되므로 페이지가 깨지진 않음. Import 재시도 UX 안내.
- **성능**: 카테고리 GROUP BY는 order_items가 클수록 부담. 인덱스 `idx_pcm_brand_name` 로 join 최적화. 필요 시 재료 다각화.
- **충돌 해석**: 29건 last-write-wins가 실전에 맞을지는 사용자가 UI에서 수정하며 확인.
