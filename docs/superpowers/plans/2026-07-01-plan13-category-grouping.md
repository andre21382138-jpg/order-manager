# Plan 13 — 상품구분(카테고리) 그룹핑 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 팔레오 자사몰(cafe24) 상품명 945개 → 사용자 정의 상품구분 277개로 GROUP BY하여 상품 분석과 광고 매칭을 카테고리 단위로 재설계한다.

**Architecture:** 브랜드별 카테고리 정의 테이블 + product_name → category 매핑 테이블을 신설하고, Excel(xlsx) 업로드로 매핑을 초기화한다. 상품 분석 페이지 상단은 카테고리별 집계 뷰, 하단 accordion은 매핑 관리(상품구분 dropdown + 원가 인라인 편집)를 제공한다. Plan 12의 campaign_product_mappings를 category_id 기반으로 재생성하여 광고 매칭도 카테고리 단위로 통일한다.

**Tech Stack:** Next.js 16 App Router (Vercel icn1), Supabase Postgres (RLS + RPC), `xlsx` npm 패키지, shadcn base-nova UI, Tailwind v4, SWR.

## Global Constraints

- Next.js 16 App Router — 새 API는 `route.ts`, page는 async Server Component. params는 `Promise<{ ... }>`.
- Supabase RLS: 신규 테이블 3종 모두 RLS 활성화 + `brands.owner_id = auth.uid()` 기반 owner 정책.
- Excel 재 import 정책: 전체 교체 (기존 categories/mappings CASCADE delete 후 재구축).
- 매핑 조회 키: `(brand_id, product_name)`. Excel의 쇼핑몰 컬럼은 무시.
- 미매핑 상품: RPC에서 `category_name = '미분류'`, `category_id = NULL`로 fallback.
- 광고비 중복 허용: 한 캠페인이 N개 카테고리에 매칭되면 각 카테고리에 광고비 중복 합산.
- 카테고리 뷰에서 원가/판매가 컬럼 제거. 원가비중 = `sum(cost*qty) / sum(amount) * 100`.
- 마이그레이션 실행은 사용자가 Supabase SQL Editor에서 수동 (파일 생성만 커밋).
- 파일명 kebab-case, 컴포넌트 PascalCase, DB 컬럼 snake_case.
- 각 태스크 완료 시 `npx tsc --noEmit` 통과 확인 후 커밋.
- 모든 커밋 메시지는 한글 요약 + 영문 태그 (`feat(products): ...`).

---

### Task 1: migration 027 — 카테고리/매핑 테이블 신설

**Files:**
- Create: `supabase/migrations/027_product_categories.sql`

**Interfaces:**
- Consumes: 기존 `brands(id, owner_id)` 테이블
- Produces:
  - `product_categories(id uuid PK, brand_id uuid, name text, created_at timestamptz)` UNIQUE `(brand_id, name)`
  - `product_category_mappings(id uuid PK, brand_id uuid, category_id uuid, product_no text NULL, product_name text, created_at timestamptz)` UNIQUE `(brand_id, product_name)`
  - RLS policies `pc_owner`, `pcm_owner` (owner_id = auth.uid())

- [ ] **Step 1: Migration SQL 작성**

Create `supabase/migrations/027_product_categories.sql`:

```sql
-- Plan 13: 상품구분(카테고리) + 매핑 테이블

CREATE TABLE product_categories (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id uuid NOT NULL REFERENCES brands(id) ON DELETE CASCADE,
  name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (brand_id, name)
);

CREATE INDEX idx_pc_brand ON product_categories(brand_id);

CREATE TABLE product_category_mappings (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id uuid NOT NULL REFERENCES brands(id) ON DELETE CASCADE,
  category_id uuid NOT NULL REFERENCES product_categories(id) ON DELETE CASCADE,
  product_no text NULL,
  product_name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (brand_id, product_name)
);

CREATE INDEX idx_pcm_brand_name ON product_category_mappings(brand_id, product_name);
CREATE INDEX idx_pcm_category ON product_category_mappings(category_id);

ALTER TABLE product_categories ENABLE ROW LEVEL SECURITY;
CREATE POLICY pc_owner ON product_categories
  FOR ALL
  USING (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = product_categories.brand_id AND brands.owner_id = auth.uid()
  ))
  WITH CHECK (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = product_categories.brand_id AND brands.owner_id = auth.uid()
  ));

ALTER TABLE product_category_mappings ENABLE ROW LEVEL SECURITY;
CREATE POLICY pcm_owner ON product_category_mappings
  FOR ALL
  USING (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = product_category_mappings.brand_id AND brands.owner_id = auth.uid()
  ))
  WITH CHECK (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = product_category_mappings.brand_id AND brands.owner_id = auth.uid()
  ));
```

- [ ] **Step 2: 로컬 파일 확인**

Run: `Get-Content supabase/migrations/027_product_categories.sql -TotalCount 5`
Expected: 첫 5줄 출력, SQL 문법 이상 없음.

- [ ] **Step 3: 커밋**

```bash
git add supabase/migrations/027_product_categories.sql
git commit -m "feat(db): migration 027 — product_categories + product_category_mappings 테이블 신설"
```

---

### Task 2: migration 028 — campaign_product_mappings 재설계

**Files:**
- Create: `supabase/migrations/028_recreate_campaign_product_mappings.sql`

**Interfaces:**
- Consumes: Plan 12의 기존 `campaign_product_mappings` (product_name 기반), Task 1의 `product_categories`
- Produces: 신규 `campaign_product_mappings(id uuid PK, brand_id uuid, ad_unit_id uuid, category_id uuid, created_at timestamptz)` UNIQUE `(brand_id, ad_unit_id, category_id)`, RLS `cpm_owner`

- [ ] **Step 1: Migration SQL 작성**

Create `supabase/migrations/028_recreate_campaign_product_mappings.sql`:

```sql
-- Plan 13: campaign_product_mappings 재설계 (product_name → category_id)
-- Plan 12에서 만든 테이블이 이미 있다면 DROP 후 재생성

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

ALTER TABLE campaign_product_mappings ENABLE ROW LEVEL SECURITY;
CREATE POLICY cpm_owner ON campaign_product_mappings
  FOR ALL
  USING (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = campaign_product_mappings.brand_id AND brands.owner_id = auth.uid()
  ))
  WITH CHECK (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = campaign_product_mappings.brand_id AND brands.owner_id = auth.uid()
  ));
```

- [ ] **Step 2: 커밋**

```bash
git add supabase/migrations/028_recreate_campaign_product_mappings.sql
git commit -m "feat(db): migration 028 — campaign_product_mappings 재설계 (category_id 기반)"
```

---

### Task 3: migration 029 — get_product_sales 카테고리 재작성

**Files:**
- Create: `supabase/migrations/029_products_rpc_v2.sql`

**Interfaces:**
- Consumes: `product_category_mappings`, `campaign_product_mappings` (Tasks 1, 2), 기존 `orders`, `order_items`, `catalog_products`, `ad_stats`, `brand_credentials`
- Produces: RPC `get_product_sales(p_brand_id uuid, p_mall text, p_from date, p_to date, p_prev_from date, p_prev_to date)` returning `(category_id uuid, category_name text, qty bigint, amount numeric, prev_amount numeric, cost_total numeric, ad_cost numeric, product_count integer)`.

- [ ] **Step 1: Migration SQL 작성**

Create `supabase/migrations/029_products_rpc_v2.sql`:

```sql
-- Plan 13: get_product_sales 재작성 (category GROUP BY, 미분류 fallback, ad_cost per category)

DROP FUNCTION IF EXISTS get_product_sales(uuid, text, date, date, date, date);
CREATE FUNCTION get_product_sales(
  p_brand_id uuid,
  p_mall text,
  p_from date, p_to date,
  p_prev_from date, p_prev_to date
)
RETURNS TABLE (
  category_id uuid,
  category_name text,
  qty bigint,
  amount numeric,
  prev_amount numeric,
  cost_total numeric,
  ad_cost numeric,
  product_count integer
) LANGUAGE sql STABLE SECURITY INVOKER AS $$
  WITH is_cafe24_mall AS (
    SELECT EXISTS (
      SELECT 1 FROM brand_credentials bc
      WHERE bc.brand_id = p_brand_id
        AND bc.channel = 'cafe24'
        AND bc.channel_account = p_mall
    ) AS ok
  ),
  current_items AS (
    SELECT oi.product_name, oi.qty, oi.amount
    FROM order_items oi
    JOIN orders o ON o.id = oi.order_id
    WHERE o.brand_id = p_brand_id
      AND o.mall_type = p_mall
      AND o.date >= p_from AND o.date <= p_to
      AND o.is_cancelled = false
  ),
  prev_items AS (
    SELECT oi.product_name, oi.amount
    FROM order_items oi
    JOIN orders o ON o.id = oi.order_id
    WHERE o.brand_id = p_brand_id
      AND o.mall_type = p_mall
      AND o.date >= p_prev_from AND o.date <= p_prev_to
      AND o.is_cancelled = false
  ),
  mapping AS (
    SELECT m.product_name, m.category_id, pc.name AS category_name
    FROM product_category_mappings m
    JOIN product_categories pc ON pc.id = m.category_id
    WHERE m.brand_id = p_brand_id
  ),
  cost_by_name AS (
    SELECT cp.product_name, cp.cost
    FROM catalog_products cp, is_cafe24_mall
    WHERE cp.brand_id = p_brand_id
      AND is_cafe24_mall.ok
      AND cp.cost IS NOT NULL
  ),
  current_grouped AS (
    SELECT
      m.category_id,
      COALESCE(m.category_name, '미분류') AS category_name,
      SUM(ci.qty)::bigint AS qty,
      SUM(ci.amount) AS amount,
      COALESCE(SUM(cn.cost * ci.qty), 0) AS cost_total,
      COUNT(DISTINCT ci.product_name)::integer AS product_count
    FROM current_items ci
    LEFT JOIN mapping m ON m.product_name = ci.product_name
    LEFT JOIN cost_by_name cn ON cn.product_name = ci.product_name
    GROUP BY m.category_id, COALESCE(m.category_name, '미분류')
  ),
  prev_grouped AS (
    SELECT
      m.category_id,
      COALESCE(m.category_name, '미분류') AS category_name,
      SUM(pi.amount) AS prev_amount
    FROM prev_items pi
    LEFT JOIN mapping m ON m.product_name = pi.product_name
    GROUP BY m.category_id, COALESCE(m.category_name, '미분류')
  ),
  ad_by_category AS (
    SELECT
      cpm.category_id,
      SUM(ast.cost) AS ad_cost
    FROM campaign_product_mappings cpm
    JOIN ad_stats ast ON ast.ad_unit_id = cpm.ad_unit_id
    WHERE cpm.brand_id = p_brand_id
      AND ast.brand_id = p_brand_id
      AND ast.date >= p_from AND ast.date <= p_to
    GROUP BY cpm.category_id
  )
  SELECT
    cg.category_id,
    cg.category_name,
    cg.qty,
    cg.amount,
    COALESCE(pg.prev_amount, 0) AS prev_amount,
    cg.cost_total,
    COALESCE(ac.ad_cost, 0) AS ad_cost,
    cg.product_count
  FROM current_grouped cg
  LEFT JOIN prev_grouped pg
    ON pg.category_id IS NOT DISTINCT FROM cg.category_id
    AND pg.category_name = cg.category_name
  LEFT JOIN ad_by_category ac ON ac.category_id = cg.category_id
  ORDER BY cg.amount DESC;
$$;
```

Note: `IS NOT DISTINCT FROM` handles NULL category_id (미분류) join correctly. `get_product_info` from 023/024 is unchanged and continues to serve the mapping manager cost editor.

- [ ] **Step 2: 커밋**

```bash
git add supabase/migrations/029_products_rpc_v2.sql
git commit -m "feat(db): migration 029 — get_product_sales 카테고리 그룹 재작성 (ad_cost, cost_total, 미분류 fallback)"
```

---

### Task 4: xlsx 의존성 + Excel import API

**Files:**
- Modify: `package.json` (add `xlsx`)
- Create: `app/api/brands/[brandId]/category-mappings/import/route.ts`

**Interfaces:**
- Consumes: Tables from Task 1 (`product_categories`, `product_category_mappings`), `brands`
- Produces: `POST /api/brands/[brandId]/category-mappings/import` accepting `multipart/form-data` with field `file`, returning JSON:

```ts
type ImportResponse = {
  ok: true
  categoriesCount: number
  mappingsCount: number
  conflicts: Array<{
    productName: string
    chosenCategory: string
    otherCategories: string[]
  }>
  elapsedMs: number
} | { error: string }
```

- [ ] **Step 1: xlsx 설치**

Run:
```powershell
npm install xlsx
```
Expected: `package.json`에 `"xlsx": "^0.18.5"` (or 최신), `package-lock.json` 갱신.

- [ ] **Step 2: API 라우트 파일 작성**

Create `app/api/brands/[brandId]/category-mappings/import/route.ts`:

```ts
import { NextResponse } from 'next/server'
import * as XLSX from 'xlsx'
import { createServerClient } from '@/lib/supabase/server'
import { createAdminClient } from '@/lib/supabase/admin'

type ExcelRow = {
  상품구분?: string
  상품코드?: string | number
  상품명?: string
}

export async function POST(
  request: Request,
  ctx: { params: Promise<{ brandId: string }> }
) {
  const started = Date.now()
  const { brandId } = await ctx.params
  const supabase = await createServerClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'unauthorized' }, { status: 401 })

  const { data: brand } = await supabase
    .from('brands')
    .select('id, owner_id')
    .eq('id', brandId)
    .single()
  if (!brand || brand.owner_id !== user.id) {
    return NextResponse.json({ error: '브랜드를 찾을 수 없습니다' }, { status: 404 })
  }

  const form = await request.formData().catch(() => null)
  const file = form?.get('file')
  if (!(file instanceof File)) {
    return NextResponse.json({ error: '파일이 없습니다' }, { status: 400 })
  }

  const buf = Buffer.from(await file.arrayBuffer())
  const wb = XLSX.read(buf, { type: 'buffer' })
  const sheetName = wb.SheetNames[0]
  if (!sheetName) return NextResponse.json({ error: '시트가 없습니다' }, { status: 400 })
  const rowsRaw = XLSX.utils.sheet_to_json<ExcelRow>(wb.Sheets[sheetName], { defval: '' })

  if (rowsRaw.length === 0) {
    return NextResponse.json({ error: '빈 시트' }, { status: 400 })
  }
  const first = rowsRaw[0]
  if (!('상품구분' in first) || !('상품명' in first)) {
    return NextResponse.json(
      { error: '필수 컬럼(상품구분, 상품명) 누락' },
      { status: 400 }
    )
  }

  // Excel row → (product_name → { category, product_no })
  // last-write-wins + 충돌 감지
  const nameToCategories = new Map<string, string[]>()
  const finalMap = new Map<string, { category: string; productNo: string | null }>()
  const categorySet = new Set<string>()

  for (const r of rowsRaw) {
    const category = String(r.상품구분 ?? '').trim()
    const name = String(r.상품명 ?? '').trim()
    const productNo = r.상품코드 != null && r.상품코드 !== ''
      ? String(r.상품코드).trim()
      : null
    if (!category || !name) continue
    categorySet.add(category)
    const arr = nameToCategories.get(name) ?? []
    if (!arr.includes(category)) arr.push(category)
    nameToCategories.set(name, arr)
    finalMap.set(name, { category, productNo }) // last-write-wins
  }

  const conflicts = Array.from(nameToCategories.entries())
    .filter(([, cats]) => cats.length > 1)
    .map(([productName, cats]) => {
      const chosen = finalMap.get(productName)!.category
      return {
        productName,
        chosenCategory: chosen,
        otherCategories: cats.filter((c) => c !== chosen),
      }
    })

  const admin = createAdminClient()

  // 전체 교체: 기존 categories 삭제 → CASCADE로 mappings + campaign_product_mappings 정리
  const { error: delErr } = await admin
    .from('product_categories')
    .delete()
    .eq('brand_id', brandId)
  if (delErr) {
    return NextResponse.json(
      { error: `기존 카테고리 삭제 실패: ${delErr.message}` },
      { status: 500 }
    )
  }

  // categories insert
  const categoryRows = Array.from(categorySet).map((name) => ({
    brand_id: brandId,
    name,
  }))
  const { data: insertedCats, error: catErr } = await admin
    .from('product_categories')
    .insert(categoryRows)
    .select('id, name')
  if (catErr || !insertedCats) {
    return NextResponse.json(
      { error: `카테고리 저장 실패: ${catErr?.message}` },
      { status: 500 }
    )
  }
  const catIdByName = new Map(insertedCats.map((c) => [c.name, c.id]))

  // mappings insert
  const mappingRows = Array.from(finalMap.entries()).map(([productName, v]) => ({
    brand_id: brandId,
    category_id: catIdByName.get(v.category)!,
    product_no: v.productNo,
    product_name: productName,
  }))
  const CHUNK = 1000
  let inserted = 0
  for (let i = 0; i < mappingRows.length; i += CHUNK) {
    const batch = mappingRows.slice(i, i + CHUNK)
    const { error: mapErr } = await admin
      .from('product_category_mappings')
      .insert(batch)
    if (mapErr) {
      return NextResponse.json(
        { error: `매핑 저장 실패 (batch ${i}): ${mapErr.message}` },
        { status: 500 }
      )
    }
    inserted += batch.length
  }

  return NextResponse.json({
    ok: true,
    categoriesCount: categoryRows.length,
    mappingsCount: inserted,
    conflicts,
    elapsedMs: Date.now() - started,
  })
}
```

- [ ] **Step 3: 타입 체크**

Run: `npx tsc --noEmit`
Expected: 에러 없음 (0 output).

- [ ] **Step 4: 커밋**

```bash
git add package.json package-lock.json app/api/brands/[brandId]/category-mappings/import/route.ts
git commit -m "feat(products): Excel import API + xlsx 의존성 (Plan 13 카테고리 매핑)"
```

---

### Task 5: 매핑 조회/편집 API

**Files:**
- Create: `app/api/brands/[brandId]/category-mappings/route.ts` (GET list)
- Create: `app/api/brands/[brandId]/category-mappings/[mappingId]/route.ts` (PATCH)

**Interfaces:**
- Consumes: Tables from Task 1
- Produces:
  - `GET /api/brands/[brandId]/category-mappings` returns `{ mappings: Array<{ id, productName, categoryId, categoryName, productNo }>, categories: Array<{ id, name }> }`
  - `PATCH /api/brands/[brandId]/category-mappings/[mappingId]` body `{ category_id: string | null }` (null → 미분류로 만들려면 매핑 삭제)

- [ ] **Step 1: GET list route**

Create `app/api/brands/[brandId]/category-mappings/route.ts`:

```ts
import { NextResponse } from 'next/server'
import { createServerClient } from '@/lib/supabase/server'

export async function GET(
  _request: Request,
  ctx: { params: Promise<{ brandId: string }> }
) {
  const { brandId } = await ctx.params
  const supabase = await createServerClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'unauthorized' }, { status: 401 })

  const { data: mappings, error: mErr } = await supabase
    .from('product_category_mappings')
    .select('id, product_name, product_no, category_id, product_categories(name)')
    .eq('brand_id', brandId)
    .order('product_name')
  if (mErr) {
    return NextResponse.json({ error: mErr.message }, { status: 500 })
  }

  const { data: categories, error: cErr } = await supabase
    .from('product_categories')
    .select('id, name')
    .eq('brand_id', brandId)
    .order('name')
  if (cErr) {
    return NextResponse.json({ error: cErr.message }, { status: 500 })
  }

  const shaped = (mappings ?? []).map((m) => {
    const cat = m.product_categories as unknown as { name: string } | null
    return {
      id: m.id,
      productName: m.product_name,
      productNo: m.product_no,
      categoryId: m.category_id,
      categoryName: cat?.name ?? '',
    }
  })
  return NextResponse.json({ mappings: shaped, categories: categories ?? [] })
}
```

- [ ] **Step 2: PATCH single mapping**

Create `app/api/brands/[brandId]/category-mappings/[mappingId]/route.ts`:

```ts
import { NextResponse } from 'next/server'
import { createServerClient } from '@/lib/supabase/server'
import { createAdminClient } from '@/lib/supabase/admin'

export async function PATCH(
  request: Request,
  ctx: { params: Promise<{ brandId: string; mappingId: string }> }
) {
  const { brandId, mappingId } = await ctx.params
  const supabase = await createServerClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'unauthorized' }, { status: 401 })

  const body = (await request.json().catch(() => null)) as { category_id?: string | null } | null
  if (!body || (body.category_id !== null && typeof body.category_id !== 'string')) {
    return NextResponse.json({ error: '잘못된 요청' }, { status: 400 })
  }

  const { data: existing } = await supabase
    .from('product_category_mappings')
    .select('id, brand_id')
    .eq('id', mappingId)
    .single()
  if (!existing || existing.brand_id !== brandId) {
    return NextResponse.json({ error: '매핑을 찾을 수 없습니다' }, { status: 404 })
  }

  const admin = createAdminClient()

  if (body.category_id === null) {
    const { error } = await admin
      .from('product_category_mappings')
      .delete()
      .eq('id', mappingId)
    if (error) return NextResponse.json({ error: error.message }, { status: 500 })
    return NextResponse.json({ ok: true, deleted: true })
  }

  const { data: cat } = await supabase
    .from('product_categories')
    .select('id, brand_id')
    .eq('id', body.category_id)
    .single()
  if (!cat || cat.brand_id !== brandId) {
    return NextResponse.json({ error: '카테고리를 찾을 수 없습니다' }, { status: 404 })
  }

  const { error } = await admin
    .from('product_category_mappings')
    .update({ category_id: body.category_id })
    .eq('id', mappingId)
  if (error) return NextResponse.json({ error: error.message }, { status: 500 })
  return NextResponse.json({ ok: true })
}
```

- [ ] **Step 3: 타입 체크**

Run: `npx tsc --noEmit`
Expected: 에러 없음.

- [ ] **Step 4: 커밋**

```bash
git add app/api/brands/[brandId]/category-mappings/route.ts app/api/brands/[brandId]/category-mappings/[mappingId]/route.ts
git commit -m "feat(products): 매핑 조회 GET + 인라인 편집 PATCH API"
```

---

### Task 6: lib/queries/products.ts 재작성 (카테고리 기반)

**Files:**
- Modify: `lib/queries/products.ts` (전체 재작성)

**Interfaces:**
- Consumes: Task 3의 RPC `get_product_sales` 새 시그니처, 기존 `get_product_mall_list`, `get_product_info`
- Produces:
  - `type DateRange = { from: string; to: string }`
  - `type CategorySalesRow = { categoryId: string | null, categoryName: string, qty: number, amount: number, prevAmount: number, costTotal: number, adCost: number, productCount: number, share: number, changePercent: number | null, costRate: number | null, adRate: number | null }`
  - `type ProductInfoRow = { catalogProductId: string | null, productName: string, price: number | null, cost: number | null }` (기존 유지)
  - Exported: `getMallList`, `getProductInfo`, `getCategorySales(supabase, brandId, mall, range): Promise<CategorySalesRow[]>`

- [ ] **Step 1: 파일 전체 재작성**

Overwrite `lib/queries/products.ts`:

```ts
import type { SupabaseClient } from '@supabase/supabase-js'

export type DateRange = { from: string; to: string }

export type ProductInfoRow = {
  catalogProductId: string | null
  productName: string
  price: number | null
  cost: number | null
}

export type CategorySalesRow = {
  categoryId: string | null
  categoryName: string
  qty: number
  amount: number
  prevAmount: number
  costTotal: number
  adCost: number
  productCount: number
  share: number
  changePercent: number | null
  costRate: number | null
  adRate: number | null
}

function toNum(v: number | string | null | undefined): number {
  if (typeof v === 'number') return v
  if (typeof v === 'string') return Number(v) || 0
  return 0
}

function prevPeriodRange(range: DateRange): DateRange {
  const shift = (d: string): string => {
    const dt = new Date(`${d}T00:00:00Z`)
    dt.setUTCMonth(dt.getUTCMonth() - 1)
    return dt.toISOString().slice(0, 10)
  }
  return { from: shift(range.from), to: shift(range.to) }
}

export async function getMallList(
  supabase: SupabaseClient,
  brandId: string
): Promise<string[]> {
  const { data, error } = await supabase.rpc('get_product_mall_list', {
    p_brand_id: brandId,
  })
  if (error) throw new Error(`mall list 조회 실패: ${error.message}`)
  return (data ?? []).map((r: { mall_type: string }) => r.mall_type)
}

export async function getProductInfo(
  supabase: SupabaseClient,
  brandId: string,
  mall: string
): Promise<ProductInfoRow[]> {
  const { data, error } = await supabase.rpc('get_product_info', {
    p_brand_id: brandId,
    p_mall: mall,
  })
  if (error) throw new Error(`상품정보 조회 실패: ${error.message}`)
  return (data ?? []).map(
    (r: {
      catalog_product_id: string | null
      product_name: string
      price: number | string | null
      cost: number | string | null
    }) => ({
      catalogProductId: r.catalog_product_id,
      productName: r.product_name,
      price: r.price === null ? null : toNum(r.price),
      cost: r.cost === null ? null : toNum(r.cost),
    })
  )
}

export async function getCategorySales(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange
): Promise<CategorySalesRow[]> {
  const prev = prevPeriodRange(range)
  const { data, error } = await supabase.rpc('get_product_sales', {
    p_brand_id: brandId,
    p_mall: mall,
    p_from: range.from,
    p_to: range.to,
    p_prev_from: prev.from,
    p_prev_to: prev.to,
  })
  if (error) throw new Error(`카테고리 판매 조회 실패: ${error.message}`)

  const raw = (data ?? []).map(
    (r: {
      category_id: string | null
      category_name: string
      qty: number | string
      amount: number | string
      prev_amount: number | string
      cost_total: number | string | null
      ad_cost: number | string | null
      product_count: number | string
    }) => ({
      categoryId: r.category_id,
      categoryName: r.category_name,
      qty: Number(r.qty ?? 0),
      amount: toNum(r.amount),
      prevAmount: toNum(r.prev_amount),
      costTotal: toNum(r.cost_total),
      adCost: toNum(r.ad_cost),
      productCount: Number(r.product_count ?? 0),
    })
  )

  const totalAmount = raw.reduce((s: number, r: { amount: number }) => s + r.amount, 0)
  return raw.map((r: {
    categoryId: string | null
    categoryName: string
    qty: number
    amount: number
    prevAmount: number
    costTotal: number
    adCost: number
    productCount: number
  }) => ({
    ...r,
    share: totalAmount > 0 ? (r.amount / totalAmount) * 100 : 0,
    changePercent:
      r.prevAmount > 0 ? ((r.amount - r.prevAmount) / r.prevAmount) * 100 : null,
    costRate: r.amount > 0 && r.costTotal > 0 ? (r.costTotal / r.amount) * 100 : null,
    adRate: r.amount > 0 && r.adCost > 0 ? (r.adCost / r.amount) * 100 : null,
  }))
}
```

- [ ] **Step 2: 타입 체크**

Run: `npx tsc --noEmit`
Expected: `products-page.tsx`, `products-unified-table.tsx`, `ad-stats/product-mapping-modal.tsx` 에서 몇 개 에러 예상 (다음 태스크에서 수정). 지금은 stop이 아닌 확인용.

Note: Task 7~10에서 소비자를 수정할 때까지 임시로 타입 에러 발생하는 게 정상. 이 단계에선 `products.ts` 자체만 에러 없어야 함.

- [ ] **Step 3: 커밋**

```bash
git add lib/queries/products.ts
git commit -m "refactor(queries): products.ts 카테고리 기반 재작성 (CategorySalesRow, getCategorySales)"
```

---

### Task 7: ProductsUnifiedTable 재작성 (카테고리 뷰)

**Files:**
- Modify: `components/products/products-unified-table.tsx` (전체 재작성)

**Interfaces:**
- Consumes: `CategorySalesRow` from Task 6
- Produces: `<ProductsUnifiedTable data={CategorySalesRow[]}>` renders columns `# / 상품구분 / 판매수량 / 매출액 / 원가비중 / 광고비 / 광고비중 / 상품 수`. `categoryId === null` (미분류) 행은 카테고리명 옆에 ⚠️ 배지.

- [ ] **Step 1: 파일 전체 재작성**

Overwrite `components/products/products-unified-table.tsx`:

```tsx
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { CategorySalesRow } from '@/lib/queries/products'

function fmtWon(n: number): string {
  return `₩${Math.round(n).toLocaleString('ko-KR')}`
}
function fmtCount(n: number): string {
  return n.toLocaleString('ko-KR')
}
function fmtPct(n: number | null): string {
  if (n === null) return '-'
  return `${n.toFixed(1)}%`
}

type Props = {
  data: CategorySalesRow[]
}

export function ProductsUnifiedTable({ data }: Props) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">📊 상품구분 분석</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="whitespace-nowrap py-2 pr-4">#</th>
                <th className="whitespace-nowrap py-2 pr-4">상품구분</th>
                <th className="whitespace-nowrap py-2 pr-4 text-right">판매수량</th>
                <th className="whitespace-nowrap py-2 pr-4 text-right">매출액</th>
                <th className="whitespace-nowrap py-2 pr-4 text-right">원가비중</th>
                <th className="whitespace-nowrap py-2 pr-4 text-right">광고비</th>
                <th className="whitespace-nowrap py-2 pr-4 text-right">광고비중</th>
                <th className="whitespace-nowrap py-2 pr-4 text-right">상품 수</th>
              </tr>
            </thead>
            <tbody>
              {data.length === 0 && (
                <tr>
                  <td colSpan={8} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {data.map((r, i) => (
                <tr key={`${r.categoryId ?? 'unmapped'}-${r.categoryName}`} className="border-b">
                  <td className="whitespace-nowrap py-2 pr-4 font-medium">{i + 1}</td>
                  <td className="whitespace-nowrap py-2 pr-4">
                    {r.categoryName}
                    {r.categoryId === null && (
                      <span className="ml-1 rounded bg-amber-100 px-1.5 py-0.5 text-xs text-amber-800">
                        ⚠️ 미분류
                      </span>
                    )}
                  </td>
                  <td className="whitespace-nowrap py-2 pr-4 text-right">{fmtCount(r.qty)}개</td>
                  <td className="whitespace-nowrap py-2 pr-4 text-right">{fmtWon(r.amount)}</td>
                  <td className="whitespace-nowrap py-2 pr-4 text-right">{fmtPct(r.costRate)}</td>
                  <td className="whitespace-nowrap py-2 pr-4 text-right">{fmtWon(r.adCost)}</td>
                  <td className="whitespace-nowrap py-2 pr-4 text-right">{fmtPct(r.adRate)}</td>
                  <td className="whitespace-nowrap py-2 pr-4 text-right">{fmtCount(r.productCount)}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </CardContent>
    </Card>
  )
}
```

- [ ] **Step 2: 타입 체크**

Run: `npx tsc --noEmit`
Expected: `products-page.tsx` 관련 에러 남아있음 (다음 태스크에서 수정), 이 파일 자체 에러 없음.

- [ ] **Step 3: 커밋**

```bash
git add components/products/products-unified-table.tsx
git commit -m "refactor(products): 통합 테이블 카테고리 뷰 재작성 (원가/판매가 제거, 상품 수 추가, 미분류 배지)"
```

---

### Task 8: MappingManager accordion + 원가 인라인 편집

**Files:**
- Create: `components/products/mapping-manager.tsx`

**Interfaces:**
- Consumes: GET `/api/brands/[brandId]/category-mappings`, PATCH `/api/brands/[brandId]/category-mappings/[mappingId]`, `ProductCostEditor` (기존)
- Produces: `<MappingManager brandId={string} mall={string} />` React 컴포넌트. Client Component. `[Excel Import]` 버튼(다음 Task에서 만드는 `MappingImportModal` open), 매핑 테이블 (상품명 / 상품구분 dropdown / 원가), 미분류 필터.

- [ ] **Step 1: 컴포넌트 파일 작성**

Create `components/products/mapping-manager.tsx`:

```tsx
'use client'
import { useMemo, useState } from 'react'
import useSWR from 'swr'
import { useRouter } from 'next/navigation'
import { createBrowserClient } from '@/lib/supabase/client'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { ProductCostEditor } from './product-cost-editor'
import { MappingImportModal } from './mapping-import-modal'
import { getProductInfo, type ProductInfoRow } from '@/lib/queries/products'

type MappingItem = {
  id: string
  productName: string
  productNo: string | null
  categoryId: string
  categoryName: string
}

type Category = { id: string; name: string }

type MappingsResponse = {
  mappings: MappingItem[]
  categories: Category[]
}

async function fetchMappings(brandId: string): Promise<MappingsResponse> {
  const r = await fetch(`/api/brands/${brandId}/category-mappings`)
  if (!r.ok) throw new Error('매핑 조회 실패')
  return r.json()
}

export function MappingManager({
  brandId,
  mall,
}: {
  brandId: string
  mall: string
}) {
  const router = useRouter()
  const [open, setOpen] = useState(false)
  const [importOpen, setImportOpen] = useState(false)
  const [query, setQuery] = useState('')
  const [unmappedOnly, setUnmappedOnly] = useState(false)

  const supabase = createBrowserClient()

  const mappings = useSWR(['mappings', brandId], () => fetchMappings(brandId))
  const infos = useSWR(open ? ['info', brandId, mall] : null, () =>
    getProductInfo(supabase, brandId, mall)
  )

  const costByName = useMemo(() => {
    const m = new Map<string, ProductInfoRow>()
    for (const i of infos.data ?? []) m.set(i.productName, i)
    return m
  }, [infos.data])

  const mappingByName = useMemo(() => {
    const m = new Map<string, MappingItem>()
    for (const mp of mappings.data?.mappings ?? []) m.set(mp.productName, mp)
    return m
  }, [mappings.data])

  const allNames = useMemo(() => {
    const s = new Set<string>()
    for (const i of infos.data ?? []) s.add(i.productName)
    for (const mp of mappings.data?.mappings ?? []) s.add(mp.productName)
    return Array.from(s).sort()
  }, [infos.data, mappings.data])

  const rows = useMemo(() => {
    return allNames
      .map((name) => {
        const mp = mappingByName.get(name)
        const info = costByName.get(name)
        return {
          productName: name,
          mappingId: mp?.id ?? null,
          categoryId: mp?.categoryId ?? null,
          categoryName: mp?.categoryName ?? '',
          catalogProductId: info?.catalogProductId ?? null,
          cost: info?.cost ?? null,
        }
      })
      .filter((r) => {
        if (unmappedOnly && r.categoryId !== null) return false
        if (query.trim() !== '' && !r.productName.toLowerCase().includes(query.trim().toLowerCase())) {
          return false
        }
        return true
      })
  }, [allNames, mappingByName, costByName, unmappedOnly, query])

  const totalMappings = mappings.data?.mappings.length ?? 0
  const unmappedCount = allNames.filter((n) => !mappingByName.has(n)).length

  async function updateCategory(mappingId: string | null, productName: string, newCategoryId: string | null) {
    // 신규 매핑이면 삭제 API 대신 무시 (미분류는 매핑 row 자체가 없으므로 아무 것도 안 함)
    if (!mappingId) {
      if (newCategoryId === null) return
      // 카테고리를 새로 할당하려면 별도 신규 매핑 필요 — 현재 스코프 밖. 안내
      alert('신규 매핑 추가는 Excel import에서 처리해 주세요')
      return
    }
    const res = await fetch(`/api/brands/${brandId}/category-mappings/${mappingId}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ category_id: newCategoryId }),
    })
    if (!res.ok) {
      const j = await res.json().catch(() => ({}))
      alert(j.error ?? '저장 실패')
      return
    }
    await mappings.mutate()
    router.refresh()
  }

  return (
    <Card>
      <CardHeader
        className="cursor-pointer select-none"
        onClick={() => setOpen((v) => !v)}
      >
        <CardTitle className="text-base">
          📌 매핑 관리 · 총 {totalMappings}건 · 미분류 {unmappedCount}건 {open ? '▼' : '▶'}
        </CardTitle>
      </CardHeader>
      {open && (
        <CardContent className="space-y-3">
          <div className="flex flex-wrap items-center gap-2">
            <Button size="sm" onClick={() => setImportOpen(true)}>Excel Import</Button>
            <input
              type="search"
              placeholder="상품명 검색"
              className="rounded-md border border-input bg-background px-3 py-1 text-sm"
              value={query}
              onChange={(e) => setQuery(e.target.value)}
            />
            <label className="flex items-center gap-1 text-sm">
              <input
                type="checkbox"
                checked={unmappedOnly}
                onChange={(e) => setUnmappedOnly(e.target.checked)}
              />
              미분류만
            </label>
            <span className="text-xs text-muted-foreground">
              총 {rows.length}건 표시
            </span>
          </div>
          <div className="max-h-[60vh] overflow-y-auto">
            <table className="w-full text-sm">
              <thead className="sticky top-0 bg-background">
                <tr className="border-b text-left text-muted-foreground">
                  <th className="py-2 pr-4">상품명</th>
                  <th className="py-2 pr-4">상품구분</th>
                  <th className="py-2 pr-4 text-right">원가</th>
                </tr>
              </thead>
              <tbody>
                {rows.map((r) => (
                  <tr key={r.productName} className="border-b">
                    <td className="py-2 pr-4">{r.productName}</td>
                    <td className="py-2 pr-4">
                      <select
                        className="rounded-md border border-input bg-background px-2 py-1 text-sm"
                        value={r.categoryId ?? ''}
                        onChange={(e) =>
                          updateCategory(r.mappingId, r.productName, e.target.value || null)
                        }
                        disabled={!r.mappingId && r.categoryId === null}
                      >
                        <option value="">(미분류)</option>
                        {(mappings.data?.categories ?? []).map((c) => (
                          <option key={c.id} value={c.id}>{c.name}</option>
                        ))}
                      </select>
                    </td>
                    <td className="py-2 pr-4 text-right">
                      {r.catalogProductId ? (
                        <ProductCostEditor productId={r.catalogProductId} initialCost={r.cost} />
                      ) : (
                        <span className="text-muted-foreground">-</span>
                      )}
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </CardContent>
      )}
      {importOpen && (
        <MappingImportModal
          brandId={brandId}
          onClose={() => {
            setImportOpen(false)
            mappings.mutate()
            router.refresh()
          }}
        />
      )}
    </Card>
  )
}
```

- [ ] **Step 2: 타입 체크**

Run: `npx tsc --noEmit`
Expected: `MappingImportModal` 미존재 에러만 (다음 Task에서 만듦). 이 파일 자체 로직 에러 없음.

- [ ] **Step 3: 커밋**

```bash
git add components/products/mapping-manager.tsx
git commit -m "feat(products): MappingManager accordion (상품구분 dropdown + 원가 인라인 편집)"
```

---

### Task 9: MappingImportModal (Excel 업로드)

**Files:**
- Create: `components/products/mapping-import-modal.tsx`

**Interfaces:**
- Consumes: POST `/api/brands/[brandId]/category-mappings/import` from Task 4
- Produces: `<MappingImportModal brandId onClose>` Dialog. 파일 선택 → 업로드 → 결과 표시(categoriesCount, mappingsCount, conflicts)

- [ ] **Step 1: 컴포넌트 파일 작성**

Create `components/products/mapping-import-modal.tsx`:

```tsx
'use client'
import { useState } from 'react'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'

type ImportResult = {
  ok: true
  categoriesCount: number
  mappingsCount: number
  conflicts: Array<{ productName: string; chosenCategory: string; otherCategories: string[] }>
  elapsedMs: number
}

export function MappingImportModal({
  brandId,
  onClose,
}: {
  brandId: string
  onClose: () => void
}) {
  const [file, setFile] = useState<File | null>(null)
  const [uploading, setUploading] = useState(false)
  const [result, setResult] = useState<ImportResult | null>(null)
  const [error, setError] = useState<string | null>(null)

  async function upload() {
    if (!file) return
    setUploading(true)
    setError(null)
    setResult(null)
    try {
      const form = new FormData()
      form.append('file', file)
      const res = await fetch(`/api/brands/${brandId}/category-mappings/import`, {
        method: 'POST',
        body: form,
      })
      const j = await res.json()
      if (!res.ok || !j.ok) {
        setError(j.error ?? '업로드 실패')
      } else {
        setResult(j)
      }
    } finally {
      setUploading(false)
    }
  }

  return (
    <Dialog open onOpenChange={(o) => { if (!o) onClose() }}>
      <DialogContent className="!max-w-[min(95vw,640px)] w-full">
        <DialogHeader>
          <DialogTitle>Excel Import — 상품구분 매핑</DialogTitle>
        </DialogHeader>

        <div className="space-y-3">
          <div className="rounded-md border border-amber-200 bg-amber-50 p-3 text-xs text-amber-800">
            ⚠️ 업로드하면 이 브랜드의 기존 카테고리와 매핑이 <b>전체 삭제 후 재구축</b>됩니다.
            연결된 광고 매칭(campaign_product_mappings)도 삭제됩니다.
          </div>

          <div className="text-sm">
            필수 컬럼: <code>상품구분</code>, <code>상품명</code>. 선택 컬럼: <code>상품코드</code>.
          </div>

          <input
            type="file"
            accept=".xlsx,.xls"
            onChange={(e) => setFile(e.target.files?.[0] ?? null)}
            className="block w-full text-sm"
          />

          {error && (
            <div className="rounded-md border border-red-200 bg-red-50 p-2 text-sm text-red-800">
              {error}
            </div>
          )}

          {result && (
            <div className="space-y-2 rounded-md border p-3 text-sm">
              <div>✅ 완료 ({result.elapsedMs}ms)</div>
              <div>· 카테고리: {result.categoriesCount}개</div>
              <div>· 매핑: {result.mappingsCount}건</div>
              {result.conflicts.length > 0 && (
                <details className="mt-2">
                  <summary className="cursor-pointer text-amber-700">
                    ⚠️ 충돌 {result.conflicts.length}건 (last-write-wins 적용)
                  </summary>
                  <ul className="mt-1 max-h-48 space-y-1 overflow-y-auto text-xs text-muted-foreground">
                    {result.conflicts.slice(0, 100).map((c) => (
                      <li key={c.productName}>
                        「{c.productName}」 → <b>{c.chosenCategory}</b> (다른 후보: {c.otherCategories.join(', ')})
                      </li>
                    ))}
                    {result.conflicts.length > 100 && (
                      <li>… 외 {result.conflicts.length - 100}건</li>
                    )}
                  </ul>
                </details>
              )}
            </div>
          )}

          <div className="flex justify-end gap-2">
            <Button variant="outline" onClick={onClose} disabled={uploading}>
              닫기
            </Button>
            <Button onClick={upload} disabled={!file || uploading}>
              {uploading ? '업로드 중...' : '업로드'}
            </Button>
          </div>
        </div>
      </DialogContent>
    </Dialog>
  )
}
```

- [ ] **Step 2: 타입 체크**

Run: `npx tsc --noEmit`
Expected: `products-page.tsx` 에서 여전히 오래된 시그니처 에러 남아있음 (Task 12에서 수정). 이 파일 자체 에러 없음.

- [ ] **Step 3: 커밋**

```bash
git add components/products/mapping-import-modal.tsx
git commit -m "feat(products): Excel 업로드 모달 (충돌 리스트 표시)"
```

---

### Task 10: ProductMappingModal 재작성 (카테고리 리스트)

**Files:**
- Modify: `components/ad-stats/product-mapping-modal.tsx` (전체 재작성)

**Interfaces:**
- Consumes: GET `/api/brands/[brandId]/category-mappings` (categories 리스트), POST `/api/campaigns/[unitId]/mappings` (Task 11에서 재작성)
- Produces: `<ProductMappingModal brandId unit={id,name} onClose>` — 카테고리 다중 선택 → `POST { category_ids: string[] }`

- [ ] **Step 1: 파일 전체 재작성**

Overwrite `components/ad-stats/product-mapping-modal.tsx`:

```tsx
'use client'
import { useEffect, useMemo, useState } from 'react'
import useSWR from 'swr'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'
import { createBrowserClient } from '@/lib/supabase/client'

type Category = { id: string; name: string }

async function fetchCategories(brandId: string): Promise<Category[]> {
  const r = await fetch(`/api/brands/${brandId}/category-mappings`)
  if (!r.ok) return []
  const j = await r.json()
  return j.categories ?? []
}

async function fetchExisting(unitId: string): Promise<string[]> {
  const supabase = createBrowserClient()
  const { data, error } = await supabase
    .from('campaign_product_mappings')
    .select('category_id')
    .eq('ad_unit_id', unitId)
  if (error) return []
  return (data ?? []).map((r: { category_id: string }) => r.category_id)
}

function extractWords(name: string): string[] {
  return name
    .split(/[\s_\-\/\(\)\[\]\{\}\.,+&#@!?:;]+/)
    .map((w) => w.trim())
    .filter((w) => w.length >= 2)
}

function matchesAnyWord(categoryName: string, words: string[]): boolean {
  if (words.length === 0) return true
  const lower = categoryName.toLowerCase()
  return words.some((w) => lower.includes(w.toLowerCase()))
}

type Props = {
  brandId: string
  unit: { id: string; name: string }
  onClose: () => void
}

export function ProductMappingModal({ brandId, unit, onClose }: Props) {
  const [selected, setSelected] = useState<Set<string>>(new Set())
  const [query, setQuery] = useState('')
  const [autoFilter, setAutoFilter] = useState(true)
  const [saving, setSaving] = useState(false)

  const words = useMemo(() => extractWords(unit.name), [unit.name])

  const cats = useSWR(['ad-mapping-cats', brandId], () => fetchCategories(brandId))
  const existing = useSWR(['ad-mapping-existing', unit.id], () => fetchExisting(unit.id))

  useEffect(() => {
    if (existing.data) setSelected(new Set(existing.data))
  }, [existing.data])

  const filtered = useMemo(() => {
    const list = cats.data ?? []
    const q = query.trim().toLowerCase()
    return list.filter((c) => {
      if (q !== '' && !c.name.toLowerCase().includes(q)) return false
      if (autoFilter && !matchesAnyWord(c.name, words)) return false
      return true
    })
  }, [cats.data, query, autoFilter, words])

  function toggle(id: string) {
    setSelected((s) => {
      const n = new Set(s)
      if (n.has(id)) n.delete(id)
      else n.add(id)
      return n
    })
  }

  async function save() {
    setSaving(true)
    try {
      const res = await fetch(`/api/campaigns/${unit.id}/mappings`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ category_ids: Array.from(selected) }),
      })
      if (!res.ok) {
        const j = await res.json().catch(() => ({}))
        alert(j.error ?? '저장 실패')
        return
      }
      await existing.mutate()
      onClose()
    } finally {
      setSaving(false)
    }
  }

  return (
    <Dialog open onOpenChange={(o) => { if (!o) onClose() }}>
      <DialogContent className="!max-w-[min(95vw,640px)] w-full">
        <DialogHeader>
          <DialogTitle>{unit.name} — 카테고리 매칭</DialogTitle>
        </DialogHeader>

        <div className="space-y-3">
          <div className="flex flex-wrap items-center gap-2">
            <input
              type="search"
              placeholder="카테고리 검색"
              className="rounded-md border border-input bg-background px-3 py-1 text-sm"
              value={query}
              onChange={(e) => setQuery(e.target.value)}
            />
            <label className="flex items-center gap-1 text-sm">
              <input
                type="checkbox"
                checked={autoFilter}
                onChange={(e) => setAutoFilter(e.target.checked)}
              />
              캠페인명 단어 자동 필터
            </label>
          </div>
          {autoFilter && words.length > 0 && (
            <div className="text-xs text-muted-foreground">
              필터 단어: {words.join(', ')}
            </div>
          )}

          <div className="max-h-[50vh] overflow-y-auto rounded-md border">
            {cats.isLoading && (
              <div className="p-4 text-center text-sm text-muted-foreground">로딩 중...</div>
            )}
            {!cats.isLoading && filtered.length === 0 && (
              <div className="p-4 text-center text-sm text-muted-foreground">
                조건에 맞는 카테고리가 없습니다
              </div>
            )}
            {!cats.isLoading && filtered.length > 0 && (
              <ul className="divide-y">
                {filtered.map((c) => (
                  <li key={c.id} className="flex items-center gap-2 p-2 text-sm">
                    <input
                      type="checkbox"
                      checked={selected.has(c.id)}
                      onChange={() => toggle(c.id)}
                      id={`cat-${c.id}`}
                    />
                    <label htmlFor={`cat-${c.id}`} className="flex-1 cursor-pointer">
                      {c.name}
                    </label>
                  </li>
                ))}
              </ul>
            )}
          </div>

          <div className="flex items-center justify-between gap-2">
            <div className="text-sm text-muted-foreground">
              선택 {selected.size}개
            </div>
            <div className="flex gap-2">
              <Button variant="outline" onClick={onClose} disabled={saving}>
                취소
              </Button>
              <Button onClick={save} disabled={saving}>
                {saving ? '저장 중...' : '매칭'}
              </Button>
            </div>
          </div>
        </div>
      </DialogContent>
    </Dialog>
  )
}
```

- [ ] **Step 2: 타입 체크**

Run: `npx tsc --noEmit`
Expected: `products-page.tsx` 관련 에러 잔존, 이 파일 자체 에러 없음.

- [ ] **Step 3: 커밋**

```bash
git add components/ad-stats/product-mapping-modal.tsx
git commit -m "refactor(광고): 상품 매칭 모달을 카테고리 리스트로 재작성"
```

---

### Task 11: campaigns/[unitId]/mappings API 재작성

**Files:**
- Modify: `app/api/campaigns/[unitId]/mappings/route.ts` (전체 재작성)

**Interfaces:**
- Consumes: 재설계된 `campaign_product_mappings` (Task 2)
- Produces: `POST /api/campaigns/[unitId]/mappings` body `{ category_ids: string[] }` → 기존 매핑 delete + insert 재구축

- [ ] **Step 1: API 라우트 재작성**

Overwrite `app/api/campaigns/[unitId]/mappings/route.ts`:

```ts
import { NextResponse } from 'next/server'
import { createServerClient } from '@/lib/supabase/server'
import { createAdminClient } from '@/lib/supabase/admin'

export async function POST(
  request: Request,
  ctx: { params: Promise<{ unitId: string }> }
) {
  const { unitId } = await ctx.params
  const supabase = await createServerClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'unauthorized' }, { status: 401 })

  const body = (await request.json().catch(() => null)) as { category_ids?: string[] } | null
  if (!body || !Array.isArray(body.category_ids)) {
    return NextResponse.json({ error: '요청 형식 오류' }, { status: 400 })
  }
  const categoryIds = body.category_ids
    .filter((s) => typeof s === 'string')
    .map((s) => s.trim())
    .filter((s) => s.length > 0)

  const { data: unit, error: unitErr } = await supabase
    .from('ad_units')
    .select('id, brand_id')
    .eq('id', unitId)
    .single()
  if (unitErr || !unit) {
    return NextResponse.json({ error: '광고 단위를 찾을 수 없습니다' }, { status: 404 })
  }

  // 모든 category_id가 해당 브랜드 소유인지 검증
  if (categoryIds.length > 0) {
    const { data: cats, error: catErr } = await supabase
      .from('product_categories')
      .select('id')
      .in('id', categoryIds)
      .eq('brand_id', unit.brand_id)
    if (catErr) {
      return NextResponse.json({ error: catErr.message }, { status: 500 })
    }
    if ((cats?.length ?? 0) !== categoryIds.length) {
      return NextResponse.json({ error: '유효하지 않은 카테고리가 포함됨' }, { status: 400 })
    }
  }

  const admin = createAdminClient()
  const { error: delErr } = await admin
    .from('campaign_product_mappings')
    .delete()
    .eq('ad_unit_id', unitId)
  if (delErr) {
    return NextResponse.json({ error: `기존 매핑 삭제 실패: ${delErr.message}` }, { status: 500 })
  }

  if (categoryIds.length === 0) {
    return NextResponse.json({ ok: true, count: 0 })
  }

  const rows = categoryIds.map((cid) => ({
    brand_id: unit.brand_id,
    ad_unit_id: unitId,
    category_id: cid,
  }))
  const { error: insErr } = await admin
    .from('campaign_product_mappings')
    .insert(rows)
  if (insErr) {
    return NextResponse.json({ error: `매핑 저장 실패: ${insErr.message}` }, { status: 500 })
  }
  return NextResponse.json({ ok: true, count: rows.length })
}
```

- [ ] **Step 2: 타입 체크**

Run: `npx tsc --noEmit`
Expected: `products-page.tsx` 잔존 에러만.

- [ ] **Step 3: 커밋**

```bash
git add app/api/campaigns/[unitId]/mappings/route.ts
git commit -m "refactor(광고): 캠페인 매칭 API를 category_ids 기반으로 재작성"
```

---

### Task 12: products-page.tsx + Server Component 통합

**Files:**
- Modify: `components/products/products-page.tsx` (전체 재작성)
- Modify: `app/(dashboard)/brands/[brandId]/products/page.tsx` (Server Component)

**Interfaces:**
- Consumes: `getMallList`, `getCategorySales` from Task 6, `MappingManager` from Task 8, `ProductsUnifiedTable` from Task 7
- Produces: Server Component fetches malls + category sales → passes to `ProductsPage` → renders `[MallTabs] [DateRangeFilter] [ProductsUnifiedTable] [MappingManager]`

- [ ] **Step 1: Server Component 재작성**

Overwrite `app/(dashboard)/brands/[brandId]/products/page.tsx`:

```tsx
import { notFound } from 'next/navigation'
import { createServerClient } from '@/lib/supabase/server'
import { ProductsPage } from '@/components/products/products-page'
import {
  getMallList,
  getCategorySales,
  type DateRange,
} from '@/lib/queries/products'

function kstNow(): Date {
  return new Date(Date.now() + 9 * 60 * 60 * 1000)
}
function ymd(d: Date): string {
  return d.toISOString().slice(0, 10)
}
function defaultRange(): DateRange {
  const now = kstNow()
  const yesterday = new Date(now.getTime() - 86400000)
  const firstOfMonth = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1))
  if (firstOfMonth.getTime() >= yesterday.getTime()) {
    return {
      from: ymd(new Date(yesterday.getTime() - 29 * 86400000)),
      to: ymd(yesterday),
    }
  }
  return { from: ymd(firstOfMonth), to: ymd(yesterday) }
}

export default async function BrandProductsPage({
  params,
  searchParams,
}: {
  params: Promise<{ brandId: string }>
  searchParams: Promise<{ mall?: string; from?: string; to?: string }>
}) {
  const { brandId } = await params
  const sp = await searchParams
  const supabase = await createServerClient()

  const { data: brand } = await supabase
    .from('brands')
    .select('id, name')
    .eq('id', brandId)
    .single()
  if (!brand) notFound()

  const dr = defaultRange()
  const range: DateRange = {
    from: sp.from ?? dr.from,
    to: sp.to ?? dr.to,
  }
  const malls = await getMallList(supabase, brandId)
  const mall =
    sp.mall && malls.includes(sp.mall) ? sp.mall : (malls[0] ?? '자사몰')

  const sales =
    malls.length === 0 ? [] : await getCategorySales(supabase, brandId, mall, range)

  return (
    <ProductsPage
      brand={brand}
      malls={malls}
      mall={mall}
      range={range}
      sales={sales}
    />
  )
}
```

- [ ] **Step 2: ProductsPage 컴포넌트 재작성**

Overwrite `components/products/products-page.tsx`:

```tsx
import { MallTabs } from './mall-tabs'
import { DateRangeFilter } from './date-range-filter'
import { ProductsUnifiedTable } from './products-unified-table'
import { MappingManager } from './mapping-manager'
import type { DateRange, CategorySalesRow } from '@/lib/queries/products'

type Props = {
  brand: { id: string; name: string }
  malls: string[]
  mall: string
  range: DateRange
  sales: CategorySalesRow[]
}

export function ProductsPage({ brand, malls, mall, range, sales }: Props) {
  return (
    <div className="space-y-6">
      <div className="flex flex-wrap items-end justify-between gap-3">
        <h1 className="text-2xl font-bold">{brand.name} — 상품 분석</h1>
        <DateRangeFilter brandId={brand.id} mall={mall} value={range} />
      </div>

      {malls.length === 0 ? (
        <div className="rounded-md border p-4 text-sm text-muted-foreground">
          아직 쇼핑몰 판매 데이터가 없습니다. 매체 연결에서 카페24 또는 스마트스토어를 등록 후 sync 완료 후 표시됩니다.
        </div>
      ) : (
        <>
          <MallTabs brandId={brand.id} malls={malls} activeMall={mall} range={range} />
          <ProductsUnifiedTable data={sales} />
          <MappingManager brandId={brand.id} mall={mall} />
        </>
      )}
    </div>
  )
}
```

- [ ] **Step 3: 타입 체크**

Run: `npx tsc --noEmit`
Expected: 에러 0. 모든 소비자가 새 시그니처와 호환되어야 함.

- [ ] **Step 4: 커밋**

```bash
git add components/products/products-page.tsx app/(dashboard)/brands/[brandId]/products/page.tsx
git commit -m "refactor(products): 페이지 통합 (category sales + MappingManager)"
```

---

### Task 13: 사용자 검증 및 배포

**Files:** (변경 없음, 검증만)

**Interfaces:**
- 사용자가 실제 Supabase 마이그레이션 실행, 사이트 접속, 매핑 import 및 광고 매칭 시연

- [ ] **Step 1: push 및 배포 확인**

```bash
git push origin main
```
Expected: Vercel 자동 배포 트리거. 배포 완료 대기 (2~3분).

- [ ] **Step 2: 사용자에게 마이그레이션 실행 안내**

사용자에게 아래 순서로 Supabase SQL Editor에서 실행 요청:

```
1. supabase/migrations/027_product_categories.sql
2. supabase/migrations/028_recreate_campaign_product_mappings.sql
3. supabase/migrations/029_products_rpc_v2.sql
```

각 파일 내용을 SQL Editor에 붙여넣고 `Run` 클릭. 오류 시 담당에게 보고.

- [ ] **Step 3: 사용자에게 검증 단계 안내**

1. `/brands/[팔레오 브랜드 id]/products` 접속
2. 하단 `📌 매핑 관리` 헤더 클릭 → 확장
3. `[Excel Import]` → `C:\Users\Jangkwon\Desktop\팔레오 자사몰 상품구분.xlsx` 선택 → 업로드
4. 결과 확인: `카테고리: 약 277개`, `매핑: 약 945건`, `충돌: 약 29건`
5. 페이지 새로고침 후 상단 통합 테이블이 카테고리별 매출로 표시되는지 확인
6. `/brands/[팔레오]/ad-stats` 접속 → 임의 캠페인 `[상품매칭]` 클릭
7. 카테고리 리스트에서 관련 카테고리 다중 체크 → `[매칭]` 저장
8. 상품 페이지로 돌아와 해당 카테고리의 `광고비`, `광고비중` 컬럼 값 확인

- [ ] **Step 4: 이슈 발견 시 hotfix 커밋**

각 이슈별로 별도 커밋. 예: `fix(products): 미분류 category_id NULL join 에러 수정`.

---

## 실행 순서 요약

```
Task 1 → migration 027 파일 (테이블)
Task 2 → migration 028 파일 (campaign 재설계)
Task 3 → migration 029 파일 (RPC)
Task 4 → xlsx + import API
Task 5 → mapping GET/PATCH API
Task 6 → lib/queries/products.ts 재작성
Task 7 → ProductsUnifiedTable 재작성
Task 8 → MappingManager
Task 9 → MappingImportModal
Task 10 → ProductMappingModal 재작성
Task 11 → campaigns/[unitId]/mappings API 재작성
Task 12 → products-page 통합 (여기서 최종 타입 체크 통과)
Task 13 → push + 사용자 검증
```

각 Task는 자체 커밋으로 종료. Task 6~11은 소비자(page.tsx)를 마지막에 수정하므로 중간 태스크에서 `tsc` 에러가 잔존해도 정상 (Task 12에서 모두 해소).
