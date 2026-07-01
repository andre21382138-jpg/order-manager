# Plan 11 — 상품 분석 페이지 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `/brands/[brandId]/products` — 브랜드별 상품 분석. 쇼핑몰 탭 + 상품정보(상품명/판매가/원가 인라인 편집) + 판매정보(수량/매출/비중/전월 동기간 증감).

**Architecture:** Next.js 16 App Router Server Component. URL query params(`?mall=자사몰&from=...&to=...`)로 상태 관리. Postgres RPC로 서버 aggregate (Plan 10 패턴). 원가 인라인 편집은 client component + POST API. 매출 페이지 UI 패턴 그대로 복사.

**Tech Stack:** Next.js 16.2.9, React 19, TypeScript strict, Tailwind v4, shadcn base-nova, Supabase JS 2.x, PostgREST RPC.

**Spec:** `docs/superpowers/specs/2026-07-01-plan11-products-analysis-design.md`

**참조 코드**:
- `C:\Users\Jangkwon\Desktop\order-manager-saas\components\orders\mall-tabs.tsx` (매출 MallTabs — URL 라우팅만 변경 후 복사)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\components\orders\date-range-filter.tsx` (매출 date filter — URL 라우팅 변경 후 복사)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\components\credential-row.tsx` (인라인 편집 패턴 — Enter 저장 + fetch)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\lib\queries\orders.ts` (RPC 쿼리 패턴)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\app\api\credentials\[credentialId]\rename\route.ts` (POST API 패턴)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\app\(dashboard)\brands\[brandId]\orders\page.tsx` (기존 매출 페이지 구조)

## Global Constraints

- **레포**: `C:\Users\Jangkwon\Desktop\order-manager-saas`
- **Next.js**: 16.2.9 (Server Component + Async cookies), TypeScript strict
- **Vercel 리전**: `icn1` (서울) 이미 설정됨 (`vercel.json`)
- **shadcn base-nova + Tailwind v4**
- **인덱스 재사용**: Plan 10 019 인덱스 (`brand_id, mall_type, date`) + `order_items(order_id)`
- **원가 인라인 편집 권한**: 자사몰(catalog_products 존재) 상품만
- **product_name 매칭** (order_items ↔ catalog_products)
- **원가 수정 API**: `POST /api/catalog-products/[id]/update-cost` — RLS로 브랜드 소유자만
- **default 기간**: 당월 (월초=오늘이면 30일 fallback — Plan 10 defaultRange 패턴 재사용)
- **preset 5종**: 7일 / 30일 / 당월 / 전월 / 사용자
- **default mall**: 첫 등록된 mall (자사몰 우선 → orders에서 DISTINCT mall_type 첫 번째)
- **판매 없는 상품 표시**: LEFT JOIN, 0/-/'—'
- **기본 정렬**: 매출액 DESC
- **Button asChild 미지원** (base-ui): `<Link>` + `buttonVariants()` cn 패턴
- **자동 테스트 무** — `npm run build` + 사용자 수동 검증
- **최근 hotfix 재발 방지**:
  - React `cache()` 불필요 (RPC라 이미 서버 aggregate)
  - client component에서 export되는 함수(예: defaultRange)를 Server Component에서 import 금지 → 각 컴포넌트에 인라인 helper 또는 lib/queries에 이관
  - migration 실행 시 `DROP FUNCTION` 먼저 (return type 변경 케이스)

## File Structure (Plan 11 완료 시점)

```
order-manager-saas/
├── supabase/migrations/
│   ├── 022_catalog_products_cost.sql          # ★ Task 1
│   └── 023_products_analysis_rpcs.sql         # ★ Task 2
├── lib/queries/products.ts                     # ★ Task 3
├── app/api/catalog-products/[id]/update-cost/route.ts   # ★ Task 4
├── app/(dashboard)/brands/[brandId]/products/
│   ├── page.tsx                               # ★ Task 9 (기존 stub 교체)
│   └── loading.tsx                            # ★ Task 9
└── components/products/                        # ★ 신규 디렉토리
    ├── products-page.tsx                      # Task 9
    ├── mall-tabs.tsx                          # Task 5
    ├── date-range-filter.tsx                  # Task 5
    ├── product-info-table.tsx                 # Task 7
    ├── product-cost-editor.tsx                # Task 6
    └── product-sales-table.tsx                # Task 8
```

---

### Task 1: migration 022 — `catalog_products.cost` 컬럼

**Files:**
- Create: `supabase/migrations/022_catalog_products_cost.sql`

**Interfaces:**
- Produces: `catalog_products.cost numeric NULL` 저장 (편집 가능)

- [ ] **Step 1: 신규 migration 작성**

`supabase/migrations/022_catalog_products_cost.sql`:

```sql
-- Plan 11: catalog_products에 사용자 정의 원가 저장 (cafe24 API 미제공 시 직접 입력)
ALTER TABLE catalog_products ADD COLUMN IF NOT EXISTS cost numeric NULL;
```

- [ ] **Step 2: 커밋 + push (SQL 실행은 Task 10 배포 시)**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
git add supabase/migrations/022_catalog_products_cost.sql
git commit -m "feat(migrations): 022 — catalog_products.cost 컬럼 (Plan 11 원가 인라인 편집)"
git push
```

---

### Task 2: migration 023 — RPC 함수 3개

**Files:**
- Create: `supabase/migrations/023_products_analysis_rpcs.sql`

**Interfaces:**
- Produces:
  - `get_product_mall_list(p_brand_id uuid) → TABLE(mall_type text)`
  - `get_product_info(p_brand_id uuid, p_mall text) → TABLE(catalog_product_id uuid, product_name text, price numeric, cost numeric)`
  - `get_product_sales(p_brand_id uuid, p_mall text, p_from date, p_to date, p_prev_from date, p_prev_to date) → TABLE(product_name text, current_qty bigint, current_amount numeric, prev_amount numeric)`

- [ ] **Step 1: 신규 migration 작성**

`supabase/migrations/023_products_analysis_rpcs.sql`:

```sql
-- Plan 11: 상품 분석 RPC 3종

-- 1. 상품 mall list (orders.mall_type DISTINCT)
DROP FUNCTION IF EXISTS get_product_mall_list(uuid);
CREATE FUNCTION get_product_mall_list(p_brand_id uuid)
RETURNS TABLE (mall_type text) LANGUAGE sql STABLE SECURITY INVOKER AS $$
  SELECT DISTINCT mall_type
  FROM orders
  WHERE brand_id = p_brand_id AND mall_type IS NOT NULL
  ORDER BY mall_type;
$$;

-- 2. 상품정보 (자사몰이면 catalog_products + order_items 파생 UNION, 스마트스토어는 order_items DISTINCT)
DROP FUNCTION IF EXISTS get_product_info(uuid, text);
CREATE FUNCTION get_product_info(p_brand_id uuid, p_mall text)
RETURNS TABLE (
  catalog_product_id uuid,
  product_name text,
  price numeric,
  cost numeric
) LANGUAGE sql STABLE SECURITY INVOKER AS $$
  WITH cafe24_products AS (
    -- 자사몰 탭에만 catalog_products 표시. 스마트스토어면 빈 집합
    SELECT cp.id, cp.product_name, cp.price, cp.cost
    FROM catalog_products cp
    WHERE cp.brand_id = p_brand_id
      AND p_mall = '자사몰'
  ),
  order_derived AS (
    -- order_items에서 파생된 상품명 (catalog_products에 없는 것도 포함)
    SELECT DISTINCT oi.product_name
    FROM order_items oi
    JOIN orders o ON o.id = oi.order_id
    WHERE o.brand_id = p_brand_id
      AND o.mall_type = p_mall
      AND oi.product_name IS NOT NULL
      AND oi.product_name != ''
  )
  SELECT
    cp.id AS catalog_product_id,
    cp.product_name,
    cp.price,
    cp.cost
  FROM cafe24_products cp
  UNION ALL
  SELECT
    NULL::uuid AS catalog_product_id,
    od.product_name,
    NULL::numeric AS price,
    NULL::numeric AS cost
  FROM order_derived od
  WHERE NOT EXISTS (SELECT 1 FROM cafe24_products cp2 WHERE cp2.product_name = od.product_name)
  ORDER BY product_name;
$$;

-- 3. 판매 데이터 (현재 기간 + 전월 동기간) — 판매 없는 상품도 포함
DROP FUNCTION IF EXISTS get_product_sales(uuid, text, date, date, date, date);
CREATE FUNCTION get_product_sales(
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
    -- 자사몰: catalog_products + order_items UNION. 스마트스토어: order_items만
    SELECT cp.product_name
    FROM catalog_products cp
    WHERE cp.brand_id = p_brand_id AND p_mall = '자사몰'
    UNION
    SELECT DISTINCT oi.product_name
    FROM order_items oi
    JOIN orders o ON o.id = oi.order_id
    WHERE o.brand_id = p_brand_id
      AND o.mall_type = p_mall
      AND oi.product_name IS NOT NULL
      AND oi.product_name != ''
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
  SELECT
    pu.product_name,
    COALESCE(cs.qty, 0) AS current_qty,
    COALESCE(cs.amount, 0) AS current_amount,
    COALESCE(ps.amount, 0) AS prev_amount
  FROM product_universe pu
  LEFT JOIN current_sales cs ON cs.product_name = pu.product_name
  LEFT JOIN prev_sales ps ON ps.product_name = pu.product_name
  ORDER BY COALESCE(cs.amount, 0) DESC;
$$;
```

- [ ] **Step 2: 커밋 + push**

```powershell
git add supabase/migrations/023_products_analysis_rpcs.sql
git commit -m "feat(migrations): 023 — 상품 분석 RPC 3개 (get_product_mall_list/info/sales)"
git push
```

---

### Task 3: `lib/queries/products.ts` 쿼리 헬퍼

**Files:**
- Create: `lib/queries/products.ts`

**Interfaces:**
- Consumes: SupabaseClient
- Produces:
  - `DateRange = { from: string; to: string }`
  - `ProductInfoRow`, `ProductSalesRow` types
  - `getMallList(supabase, brandId): Promise<string[]>`
  - `getProductInfo(supabase, brandId, mall): Promise<ProductInfoRow[]>`
  - `getProductSales(supabase, brandId, mall, range): Promise<ProductSalesRow[]>` (전월 동기간 자동 계산)

- [ ] **Step 1: 신규 파일 작성**

`lib/queries/products.ts`:

```typescript
import type { SupabaseClient } from '@supabase/supabase-js'

export type DateRange = { from: string; to: string }

export type ProductInfoRow = {
  catalogProductId: string | null
  productName: string
  price: number | null
  cost: number | null
}

export type ProductSalesRow = {
  productName: string
  qty: number
  amount: number
  prevAmount: number
  share: number
  changePercent: number | null
}

function toNum(v: number | string | null | undefined): number {
  if (typeof v === 'number') return v
  if (typeof v === 'string') return Number(v) || 0
  return 0
}

function prevPeriodRange(range: DateRange): DateRange {
  // 이전 달 동기간: from/to 각각 1개월 전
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

export async function getProductSales(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange
): Promise<ProductSalesRow[]> {
  const prev = prevPeriodRange(range)
  const { data, error } = await supabase.rpc('get_product_sales', {
    p_brand_id: brandId,
    p_mall: mall,
    p_from: range.from,
    p_to: range.to,
    p_prev_from: prev.from,
    p_prev_to: prev.to,
  })
  if (error) throw new Error(`판매 데이터 조회 실패: ${error.message}`)
  const rows = (data ?? []).map(
    (r: {
      product_name: string
      current_qty: number | string
      current_amount: number | string
      prev_amount: number | string
    }) => ({
      productName: r.product_name,
      qty: Number(r.current_qty ?? 0),
      amount: toNum(r.current_amount),
      prevAmount: toNum(r.prev_amount),
    })
  )
  const totalAmount = rows.reduce((s: number, r: { amount: number }) => s + r.amount, 0)
  return rows.map((r: { productName: string; qty: number; amount: number; prevAmount: number }) => ({
    ...r,
    share: totalAmount > 0 ? (r.amount / totalAmount) * 100 : 0,
    changePercent:
      r.prevAmount > 0 ? ((r.amount - r.prevAmount) / r.prevAmount) * 100 : null,
  }))
}
```

- [ ] **Step 2: 빌드 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add lib/queries/products.ts
git commit -m "feat(products): lib/queries/products.ts (RPC 3개 wrapper + prev period 계산)"
git push
```

---

### Task 4: API route — 원가 UPDATE

**Files:**
- Create: `app/api/catalog-products/[id]/update-cost/route.ts`

**Interfaces:**
- Consumes: `createServerClient` (Supabase RLS), `createAdminClient`
- Produces: `POST /api/catalog-products/[id]/update-cost` — body `{ cost: number | null }`, RLS로 브랜드 소유자만

- [ ] **Step 1: 신규 파일 작성**

`app/api/catalog-products/[id]/update-cost/route.ts`:

```typescript
import { NextResponse } from 'next/server'
import { createServerClient } from '@/lib/supabase/server'
import { createAdminClient } from '@/lib/supabase/admin'

export async function POST(
  request: Request,
  ctx: { params: Promise<{ id: string }> }
) {
  const { id } = await ctx.params
  const supabase = await createServerClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return NextResponse.json({ error: 'unauthorized' }, { status: 401 })

  const body = (await request.json().catch(() => null)) as { cost?: number | null } | null
  if (!body || (body.cost !== null && (typeof body.cost !== 'number' || isNaN(body.cost)))) {
    return NextResponse.json({ error: '유효하지 않은 원가' }, { status: 400 })
  }
  const newCost = body.cost === null ? null : Math.max(0, body.cost)

  // RLS: catalog_products는 brand_id로 owner 검증. 본인 상품만 조회됨.
  const { data: cp } = await supabase
    .from('catalog_products')
    .select('id, brand_id')
    .eq('id', id)
    .single()
  if (!cp) return NextResponse.json({ error: '상품을 찾을 수 없습니다' }, { status: 404 })

  const admin = createAdminClient()
  const { error } = await admin
    .from('catalog_products')
    .update({ cost: newCost, updated_at: new Date().toISOString() })
    .eq('id', id)
  if (error) {
    return NextResponse.json({ error: `원가 저장 실패: ${error.message}` }, { status: 400 })
  }
  return NextResponse.json({ ok: true, cost: newCost })
}
```

- [ ] **Step 2: 빌드**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add app/api/catalog-products
git commit -m "feat(api): POST /api/catalog-products/[id]/update-cost (원가 저장)"
git push
```

---

### Task 5: `mall-tabs.tsx` + `date-range-filter.tsx` 신규 (products 라우팅)

**Files:**
- Create: `components/products/mall-tabs.tsx`
- Create: `components/products/date-range-filter.tsx`

**Interfaces:**
- Consumes: `DateRange` from `@/lib/queries/products`
- Produces: 
  - `<MallTabs brandId, malls, activeMall, range />` — `/brands/{id}/products?mall=...`로 URL 갱신
  - `<DateRangeFilter brandId, mall, value />` — 같은 URL로 갱신

- [ ] **Step 1: `mall-tabs.tsx` 작성**

`components/products/mall-tabs.tsx`:

```typescript
'use client'
import Link from 'next/link'
import type { Route } from 'next'
import { cn } from '@/lib/utils'
import type { DateRange } from '@/lib/queries/products'

type Props = {
  brandId: string
  malls: string[]
  activeMall: string
  range: DateRange
}

function buildHref(brandId: string, mall: string, range: DateRange): string {
  const q = new URLSearchParams({ mall, from: range.from, to: range.to })
  return `/brands/${brandId}/products?${q.toString()}`
}

export function MallTabs({ brandId, malls, activeMall, range }: Props) {
  return (
    <div className="flex flex-wrap gap-2 border-b pb-2">
      {malls.map((m) => {
        const active = m === activeMall
        return (
          <Link
            key={m}
            href={buildHref(brandId, m, range) as Route}
            className={cn(
              'rounded-md border px-3 py-1 text-sm transition-colors',
              active
                ? 'border-foreground bg-foreground text-background font-medium'
                : 'border-input bg-background text-muted-foreground hover:bg-muted'
            )}
          >
            {m}
          </Link>
        )
      })}
    </div>
  )
}
```

> 매출 페이지 mall-tabs와 다른 점: '전체' 없음 (스펙 §2 default mall = 첫 번째 mall).

- [ ] **Step 2: `date-range-filter.tsx` 작성**

`components/products/date-range-filter.tsx`:

```typescript
'use client'
import { useRouter } from 'next/navigation'
import { Button } from '@/components/ui/button'
import type { DateRange } from '@/lib/queries/products'

const PRESETS = ['7일', '30일', '당월', '전월'] as const
type Preset = (typeof PRESETS)[number]

function kstNow(): Date {
  return new Date(Date.now() + 9 * 60 * 60 * 1000)
}
function ymd(d: Date): string {
  return d.toISOString().slice(0, 10)
}

function presetRange(p: Preset): DateRange {
  const now = kstNow()
  const yesterday = new Date(now.getTime() - 86400000)
  if (p === '7일')
    return { from: ymd(new Date(yesterday.getTime() - 6 * 86400000)), to: ymd(yesterday) }
  if (p === '30일')
    return { from: ymd(new Date(yesterday.getTime() - 29 * 86400000)), to: ymd(yesterday) }
  if (p === '당월') {
    const firstOfMonth = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1))
    if (firstOfMonth.getTime() >= yesterday.getTime()) {
      // 월초=오늘 케이스 30일 fallback
      return { from: ymd(new Date(yesterday.getTime() - 29 * 86400000)), to: ymd(yesterday) }
    }
    return { from: ymd(firstOfMonth), to: ymd(yesterday) }
  }
  const firstOfThis = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1))
  const lastOfPrev = new Date(firstOfThis.getTime() - 86400000)
  const firstOfPrev = new Date(Date.UTC(lastOfPrev.getUTCFullYear(), lastOfPrev.getUTCMonth(), 1))
  return { from: ymd(firstOfPrev), to: ymd(lastOfPrev) }
}

type Props = {
  brandId: string
  mall: string
  value: DateRange
}

export function DateRangeFilter({ brandId, mall, value }: Props) {
  const router = useRouter()
  function updateRange(r: DateRange) {
    const q = new URLSearchParams({ mall, from: r.from, to: r.to })
    router.push(`/brands/${brandId}/products?${q.toString()}`)
  }
  return (
    <div className="flex flex-wrap items-center gap-2">
      {(['7일', '30일', '당월', '전월'] as Preset[]).map((p) => (
        <Button key={p} variant="outline" size="sm" onClick={() => updateRange(presetRange(p))}>
          {p}
        </Button>
      ))}
      <input
        type="date"
        className="rounded-md border border-input bg-background px-3 py-1 text-sm"
        value={value.from}
        onChange={(e) => updateRange({ ...value, from: e.target.value })}
      />
      <span className="text-sm text-muted-foreground">~</span>
      <input
        type="date"
        className="rounded-md border border-input bg-background px-3 py-1 text-sm"
        value={value.to}
        onChange={(e) => updateRange({ ...value, to: e.target.value })}
      />
    </div>
  )
}
```

- [ ] **Step 3: 빌드**

```powershell
npm run build
```

- [ ] **Step 4: 커밋 + push**

```powershell
git add components/products
git commit -m "feat(products): MallTabs + DateRangeFilter (URL query 기반, /products 라우팅)"
git push
```

---

### Task 6: `product-cost-editor.tsx` — 인라인 편집

**Files:**
- Create: `components/products/product-cost-editor.tsx`

**Interfaces:**
- Consumes: `next/navigation` router.refresh
- Produces: `<ProductCostEditor productId, initialCost />` — 클릭 시 input 활성화, Enter 저장, POST API 호출

- [ ] **Step 1: 신규 파일 작성**

`components/products/product-cost-editor.tsx`:

```typescript
'use client'
import { useState, useTransition } from 'react'
import { useRouter } from 'next/navigation'

type Props = {
  productId: string
  initialCost: number | null
}

function fmtWon(n: number | null): string {
  if (n === null) return '-'
  return `₩${Math.round(n).toLocaleString('ko-KR')}`
}

export function ProductCostEditor({ productId, initialCost }: Props) {
  const router = useRouter()
  const [editing, setEditing] = useState(false)
  const [value, setValue] = useState(initialCost === null ? '' : String(Math.round(initialCost)))
  const [error, setError] = useState<string | null>(null)
  const [isPending, startTransition] = useTransition()

  async function save() {
    setError(null)
    const trimmed = value.trim()
    let cost: number | null = null
    if (trimmed !== '') {
      const num = Number(trimmed.replace(/,/g, ''))
      if (Number.isNaN(num) || num < 0) {
        setError('숫자 입력')
        return
      }
      cost = num
    }
    const res = await fetch(`/api/catalog-products/${productId}/update-cost`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ cost }),
    })
    if (!res.ok) {
      const j = await res.json().catch(() => ({ error: '실패' }))
      setError(j.error ?? '저장 실패')
      return
    }
    setEditing(false)
    startTransition(() => router.refresh())
  }

  if (editing) {
    return (
      <div className="flex items-center gap-1">
        <input
          autoFocus
          value={value}
          onChange={(e) => setValue(e.target.value)}
          onKeyDown={(e) => {
            if (e.key === 'Enter') save()
            if (e.key === 'Escape') {
              setValue(initialCost === null ? '' : String(Math.round(initialCost)))
              setError(null)
              setEditing(false)
            }
          }}
          onBlur={save}
          disabled={isPending}
          className="w-24 rounded-md border border-input bg-background px-2 py-0.5 text-right text-sm"
          placeholder="원가"
        />
        {error && <span className="text-xs text-red-600">{error}</span>}
      </div>
    )
  }

  return (
    <button
      type="button"
      onClick={() => setEditing(true)}
      className="rounded px-2 py-0.5 text-right text-sm hover:bg-muted"
    >
      {fmtWon(initialCost)}
    </button>
  )
}
```

- [ ] **Step 2: 빌드**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/products/product-cost-editor.tsx
git commit -m "feat(products): ProductCostEditor (인라인 편집 client, Enter 저장 + router.refresh)"
git push
```

---

### Task 7: `product-info-table.tsx` — 상품정보 표

**Files:**
- Create: `components/products/product-info-table.tsx`

**Interfaces:**
- Consumes: `ProductInfoRow[]` (Task 3), `ProductCostEditor` (Task 6)
- Produces: `<ProductInfoTable data, isSelfMall />` — isSelfMall=true(자사몰)이면 판매가/원가 표시 + 원가 인라인 편집. 다른 mall이면 상품명만.

- [ ] **Step 1: 신규 파일 작성**

`components/products/product-info-table.tsx`:

```typescript
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { ProductCostEditor } from './product-cost-editor'
import type { ProductInfoRow } from '@/lib/queries/products'

function fmtWon(n: number | null): string {
  if (n === null) return '-'
  return `₩${Math.round(n).toLocaleString('ko-KR')}`
}

type Props = {
  data: ProductInfoRow[]
  isSelfMall: boolean
}

export function ProductInfoTable({ data, isSelfMall }: Props) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">📦 상품정보</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">상품명</th>
                {isSelfMall && <th className="py-2 pr-4 text-right">판매가</th>}
                {isSelfMall && <th className="py-2 pr-4 text-right">원가</th>}
              </tr>
            </thead>
            <tbody>
              {data.length === 0 && (
                <tr>
                  <td colSpan={isSelfMall ? 3 : 1} className="py-4 text-center text-muted-foreground">
                    상품 없음
                  </td>
                </tr>
              )}
              {data.map((r, i) => (
                <tr key={`${r.productName}-${i}`} className="border-b">
                  <td className="py-2 pr-4">{r.productName}</td>
                  {isSelfMall && (
                    <td className="py-2 pr-4 text-right">{fmtWon(r.price)}</td>
                  )}
                  {isSelfMall && (
                    <td className="py-2 pr-4 text-right">
                      {r.catalogProductId ? (
                        <ProductCostEditor productId={r.catalogProductId} initialCost={r.cost} />
                      ) : (
                        <span className="text-muted-foreground">—</span>
                      )}
                    </td>
                  )}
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

- [ ] **Step 2: 빌드**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/products/product-info-table.tsx
git commit -m "feat(products): ProductInfoTable (자사몰만 판매가/원가 + 인라인 편집)"
git push
```

---

### Task 8: `product-sales-table.tsx` — 판매정보 표

**Files:**
- Create: `components/products/product-sales-table.tsx`

**Interfaces:**
- Consumes: `ProductSalesRow[]` (Task 3)
- Produces: `<ProductSalesTable data />` — 상품명/수량/매출액/비중/증감 5열. 매출순 정렬 이미 완료된 상태로 받음.

- [ ] **Step 1: 신규 파일 작성**

`components/products/product-sales-table.tsx`:

```typescript
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { ProductSalesRow } from '@/lib/queries/products'

function fmtWon(n: number): string {
  return `₩${Math.round(n).toLocaleString('ko-KR')}`
}

function fmtChange(n: number | null): { text: string; color: string } {
  if (n === null) return { text: '신규', color: 'text-cyan-600' }
  const sign = n >= 0 ? '+' : ''
  const color = n > 0 ? 'text-emerald-600' : n < 0 ? 'text-rose-600' : 'text-muted-foreground'
  return { text: `${sign}${n.toFixed(1)}%`, color }
}

type Props = {
  data: ProductSalesRow[]
}

export function ProductSalesTable({ data }: Props) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">📊 판매정보 (매출순)</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">#</th>
                <th className="py-2 pr-4">상품명</th>
                <th className="py-2 pr-4 text-right">판매수량</th>
                <th className="py-2 pr-4 text-right">매출액</th>
                <th className="py-2 pr-4 text-right">비중</th>
                <th className="py-2 pr-4 text-right">전월 동기간</th>
              </tr>
            </thead>
            <tbody>
              {data.length === 0 && (
                <tr>
                  <td colSpan={6} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {data.map((r, i) => {
                const change = fmtChange(r.changePercent)
                return (
                  <tr key={`${r.productName}-${i}`} className="border-b">
                    <td className="py-2 pr-4 font-medium">{i + 1}</td>
                    <td className="py-2 pr-4">{r.productName}</td>
                    <td className="py-2 pr-4 text-right">
                      {r.qty.toLocaleString('ko-KR')}개
                    </td>
                    <td className="py-2 pr-4 text-right">{fmtWon(r.amount)}</td>
                    <td className="py-2 pr-4 text-right">{r.share.toFixed(1)}%</td>
                    <td className={`py-2 pr-4 text-right ${change.color}`}>{change.text}</td>
                  </tr>
                )
              })}
            </tbody>
          </table>
        </div>
      </CardContent>
    </Card>
  )
}
```

- [ ] **Step 2: 빌드**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/products/product-sales-table.tsx
git commit -m "feat(products): ProductSalesTable (매출순 + 전월 동기간 증감 색상)"
git push
```

---

### Task 9: `products-page.tsx` + `page.tsx` 본격 구현 + `loading.tsx`

**Files:**
- Create: `components/products/products-page.tsx`
- Modify: `app/(dashboard)/brands/[brandId]/products/page.tsx` (기존 stub 완전 교체)
- Create: `app/(dashboard)/brands/[brandId]/products/loading.tsx`

**Interfaces:**
- Consumes: 모든 이전 Task 결과 + `createServerClient`
- Produces: 본격 상품 분석 페이지

- [ ] **Step 1: `products-page.tsx` (Server-renderable 컨테이너)**

`components/products/products-page.tsx`:

```typescript
import { MallTabs } from './mall-tabs'
import { DateRangeFilter } from './date-range-filter'
import { ProductInfoTable } from './product-info-table'
import { ProductSalesTable } from './product-sales-table'
import type {
  DateRange,
  ProductInfoRow,
  ProductSalesRow,
} from '@/lib/queries/products'

type Props = {
  brand: { id: string; name: string }
  malls: string[]
  mall: string
  range: DateRange
  info: ProductInfoRow[]
  sales: ProductSalesRow[]
}

export function ProductsPage({ brand, malls, mall, range, info, sales }: Props) {
  // isSelfMall: 자사몰 탭이면 판매가/원가 표시. 판단 기준: mall 이름에 '자사몰' 포함
  // (사용자 채널 별칭이라 정확히 '자사몰'이 아닐 수 있음. mall_type이 자사몰이면 catalog_products에 데이터 존재)
  const isSelfMall = mall === '자사몰' || info.some((r) => r.catalogProductId !== null)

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
          <ProductInfoTable data={info} isSelfMall={isSelfMall} />
          <ProductSalesTable data={sales} />
        </>
      )}
    </div>
  )
}
```

- [ ] **Step 2: `page.tsx` 완전 교체 (기존 stub → 본격)**

`app/(dashboard)/brands/[brandId]/products/page.tsx`:

```typescript
import { notFound } from 'next/navigation'
import { createServerClient } from '@/lib/supabase/server'
import { ProductsPage } from '@/components/products/products-page'
import {
  getMallList,
  getProductInfo,
  getProductSales,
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

  const [info, sales] =
    malls.length === 0
      ? [[], []]
      : await Promise.all([
          getProductInfo(supabase, brandId, mall),
          getProductSales(supabase, brandId, mall, range),
        ])

  return (
    <ProductsPage
      brand={brand}
      malls={malls}
      mall={mall}
      range={range}
      info={info}
      sales={sales}
    />
  )
}
```

- [ ] **Step 3: `loading.tsx` 신규**

`app/(dashboard)/brands/[brandId]/products/loading.tsx`:

```typescript
import { Card, CardContent, CardHeader } from '@/components/ui/card'

function Skeleton({ className = 'h-4 w-24' }: { className?: string }) {
  return <div className={`animate-pulse rounded-md bg-muted ${className}`} />
}

export default function ProductsLoading() {
  return (
    <div className="space-y-6">
      <div className="flex flex-wrap items-end justify-between gap-3">
        <Skeleton className="h-8 w-64" />
        <div className="flex gap-2">
          {[0, 1, 2, 3].map((i) => (
            <Skeleton key={i} className="h-8 w-14" />
          ))}
        </div>
      </div>
      <div className="flex gap-2 border-b pb-2">
        {[0, 1, 2].map((i) => (
          <Skeleton key={i} className="h-7 w-20" />
        ))}
      </div>
      <Card>
        <CardHeader>
          <Skeleton className="h-4 w-24" />
        </CardHeader>
        <CardContent className="space-y-2">
          {[0, 1, 2, 3, 4].map((i) => (
            <Skeleton key={i} className="h-4 w-full" />
          ))}
        </CardContent>
      </Card>
      <Card>
        <CardHeader>
          <Skeleton className="h-4 w-32" />
        </CardHeader>
        <CardContent className="space-y-2">
          {[0, 1, 2, 3, 4].map((i) => (
            <Skeleton key={i} className="h-4 w-full" />
          ))}
        </CardContent>
      </Card>
    </div>
  )
}
```

- [ ] **Step 4: 빌드**

```powershell
npm run build
```

- [ ] **Step 5: 커밋 + push**

```powershell
git add components/products/products-page.tsx 'app/(dashboard)/brands/[brandId]/products/page.tsx' 'app/(dashboard)/brands/[brandId]/products/loading.tsx'
git commit -m "feat(products): 상품 분석 페이지 본격 구현 (Server Component + loading skeleton)"
git push
```

---

### Task 10: 사용자 검증

**Files:** 외부 작업

**Interfaces:**
- Produces: spec §7 검증 7 시나리오 통과

- [ ] **Step 1: Supabase SQL Editor에서 migration 022, 023 실행**

`022_catalog_products_cost.sql`:
```sql
ALTER TABLE catalog_products ADD COLUMN IF NOT EXISTS cost numeric NULL;
```

`023_products_analysis_rpcs.sql` 전체 (Task 2 내용) 실행.

기대: "Success" — RPC 3개 등록. 확인:
```sql
SELECT proname FROM pg_proc WHERE proname LIKE 'get_product%' ORDER BY proname;
```
결과: `get_product_info`, `get_product_mall_list`, `get_product_sales`

- [ ] **Step 2: Vercel deploy Ready 확인**

`https://order-manager-saas-bay.vercel.app` — Vercel 대시보드에서 최신 commit이 Ready.

- [ ] **Step 3: 팔레오 브랜드 → 사이드바 "상품" 클릭**

`/brands/fd66b113-548b-44b0-8510-b7f49e302145/products`:
- 쇼핑몰 탭 (자사몰/브랜드스토어/도깨비나라 or 팔레오 자사몰 등 등록된 mall)
- default mall = 첫 번째, 기간 = 당월 (or 30일 fallback)
- 📦 상품정보 표 + 📊 판매정보 표

- [ ] **Step 4: 자사몰 탭 (판매가/원가 컬럼 표시)**

- catalog_products의 모든 상품 + order_items 파생 상품
- 원가 셀 클릭 → input → 100000 입력 → Enter → 저장 후 새로고침 반영
- 원가 저장 확인 SQL:
  ```sql
  SELECT product_no, product_name, price, cost FROM catalog_products
  WHERE brand_id='fd66b113-548b-44b0-8510-b7f49e302145' AND cost IS NOT NULL
  ORDER BY updated_at DESC LIMIT 3;
  ```

- [ ] **Step 5: 브랜드스토어 탭 (판매가/원가 컬럼 X)**

- 상품정보는 상품명만
- 판매정보는 정상 표시 (수량/매출/비중/증감)

- [ ] **Step 6: 판매정보 매출순 정렬 + 증감 색상**

- 매출 큰 순으로 정렬
- 전월 동기간 대비 증가면 초록(+X%), 감소면 빨강(-X%), 신규면 파랑(신규)

- [ ] **Step 7: 판매 없는 상품**

- catalog_products에 있지만 기간 내 판매 없는 상품이 판매수량=0, 매출액=0, 비중=0%, 증감=신규(또는 —)로 표시

- [ ] **Step 8: 기간 preset 변경 (당월 → 전월)**

- URL 갱신 + 데이터 재조회
- 전월 동기간 계산이 -2개월로 자동 이동

이 task는 외부 작업이라 커밋 없음.

---

## Plan 11 완료 기준

- [ ] migration 022 catalog_products.cost + 023 RPC 3개
- [ ] lib/queries/products.ts
- [ ] API POST /update-cost
- [ ] components/products/ (6 파일)
- [ ] page.tsx 본격 구현 + loading.tsx
- [ ] 사용자 검증 7 시나리오 통과

## Plan 11 이후

- Plan 12: 광고비 vs 매출 통합 ROAS (orders + ad_stats join by product)
- 카테고리별 매출 (product_category_map 이관)
- 상품 상세 페이지 (`/products/[product_no]`)
- 원가 이력 저장

---

## 위험 + 완화

| 위험 | 완화 |
|---|---|
| product_name 오타 매칭 실패 | 위험 감수. order_items UNION으로 자동 포함 |
| catalog_products에 없는 상품 원가 편집 요구 | isSelfMall + catalogProductId 검사 후 편집 UI 숨김 (스마트스토어는 '—') |
| 원가 UPDATE RLS | RLS로 브랜드 소유자만 수정 (catalog_products RLS + POST route 소유자 검증) |
| RPC 성능 (order_items 수만 건) | 인덱스(brand_id, mall_type, date) + order_items(order_id) 재사용. RPC 자체가 Postgres 서버 aggregate라 빠름 |
| 전월 동기간 계산 (월 경계) | `Date.setUTCMonth(-1)`로 처리. 3월 31일 → 2월 28일 자동 조정 (Postgres) |
| isSelfMall 판정 실패 | `mall === '자사몰'` OR catalog_products 존재 여부로 판정 |
| product_name UNIQUE 아님 (동일 이름 다른 상품) | 위험 감수. UI 상 상품명 GROUP BY로 통합됨 (사용자 인지 필요) |
| Vercel serverless cold start | Plan 10 icn1 리전 + loading.tsx 재사용 |
| catalog_products 원가 UPDATE 후 UI 반영 지연 | router.refresh()로 즉시 서버 refetch |
| default mall이 자사몰 아닐 때 상품정보 표 다르게 | isSelfMall 자동 판정으로 컬럼 조건 |
| Plan 10과 UI 중복 (mall-tabs, date-range-filter) | products/ 디렉토리에 각각 신규 (products URL 갱신 로직 다름). DRY 위반이지만 컨텍스트 독립 우선 |
| migration 023 RPC 존재 시 재정의 | DROP FUNCTION IF EXISTS 먼저 (Plan 10 021 패턴) |
