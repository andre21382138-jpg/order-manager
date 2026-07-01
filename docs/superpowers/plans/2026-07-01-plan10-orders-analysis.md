# Plan 10 — 매출 분석 페이지 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 브랜드 매출 분석 페이지 `/brands/[brandId]/orders` — 쇼핑몰 탭 + 기간 필터 + 8 KPI + 일별 표 + 상품순위 top10 + 방문자/유입경로 (cafe24). cafe24 analytics API sync 신규 추가.

**Architecture:** Next.js 16 App Router Server Component (searchParams → 병렬 데이터 fetch). URL query params(`?mall=...&from=...&to=...`)로 탭·기간 상태 관리. cafe24Adapter에 syncAnalytics 메서드 추가 + visitors 테이블 신설 + pg_cron 매일 03시 KST enqueue.

**Tech Stack:** Next.js 16.2.9, React 19, TypeScript strict, Tailwind v4, shadcn base-nova, Recharts 3.x, Supabase JS 2.x, PostgREST (max_rows=1000 대응 range pagination).

**Spec:** `docs/superpowers/specs/2026-07-01-plan10-orders-analysis-design.md`

**참조 코드** (implementer가 read):
- `c:\Users\Jangkwon\Desktop\order-manager\api\cafe24.js` 라인 104~135 (analytics API 3 호출 패턴)
- `c:\Users\Jangkwon\Desktop\order-manager\src\App.js` 라인 2714~2923 (옛 결산조회 UI — KPI/방문통계/일별/상품순위)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker\lib\adapters.js` (cafe24Adapter — syncAnalytics 추가 위치)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\lib\queries\ad-stats.ts` (쿼리 헬퍼 패턴)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\components\ad-stats\date-range-filter.tsx` (재사용 가능)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker\lib\job-type-routing.js` (JOB_TYPE_TO_METHOD)

## Global Constraints

- **레포 위치**: `C:\Users\Jangkwon\Desktop\order-manager-saas`
- **가상서버**: `203.245.41.105` `/root/sync-worker/`
- **cafe24 analytics API base**: `https://ca-api.cafe24data.com` (일반 admin API와 다름)
- **KST 기준 날짜**: `new Date(Date.now() + 9*60*60*1000)` 패턴
- **PostgREST 1000행 limit 대응**: 큰 데이터 조회 시 `.range()` pagination loop (`2b7d477` 패턴)
- **cafe24 amount 매핑**: `actual_order_amount.payment_amount` / `actual_order_amount.order_price_amount` (`be4363a` 패턴)
- **URL query params 유지**: 탭/기간 변경 시 `router.push` — 새로고침·공유 안전
- **default 날짜 범위**: 당월 (월초~어제 KST)
- **preset 5종**: 7일 / 30일 / 당월 / 전월 / 사용자
- **default mall**: `all` (전체)
- **KPI 8** (mall 조건별):
  - 항상 표시: 총 주문금액 / 주문 건수 / 최종 매출 / 환불 금액 / 객단가
  - visitors 매칭 mall (cafe24 계열)만: 방문자수 / 구매 전환률
  - `is_new=true` 데이터 있는 mall (자사몰)만: 신규 주문 비율
- **차트 색상**: 자사몰=`#8B5CF6`, 브랜드스토어=`#10B981`, 도깨비나라=`#F59E0B` (Plan 9 mall-share-chart와 일관)
- **컴포넌트 네이밍**: kebab-case 파일명, PascalCase export
- **Button asChild 미지원** (base-ui): `<Link>` + `buttonVariants()` cn 패턴 (Plan 8/9)
- **cron 시각**: 매일 UTC 18:00 = KST 03:00 (orders/products는 08시라 시간 분리)
- **자동 테스트 무** — `npm run build` + 사용자 수동 검증

## File Structure (Plan 10 완료 시점)

```
order-manager-saas/
├── supabase/migrations/
│   ├── 015_visitors_table.sql                   # ★ Task 1
│   └── 016_enqueue_analytics_cron.sql           # ★ Task 2
├── lib/
│   ├── adapters/cafe24.ts                       # ★ syncAnalytics 시그니처(throw) 추가 — Task 3
│   └── queries/orders.ts                        # ★ Task 5
├── server/sync-worker/lib/
│   ├── job-type-routing.js                      # ★ analytics: 'syncAnalytics' 추가 — Task 2
│   └── adapters.js                              # ★ cafe24Adapter.syncAnalytics 실 구현 — Task 4
├── app/(dashboard)/brands/[brandId]/orders/
│   └── page.tsx                                 # ★ 기존 빠른 버전 → 본격 구현 — Task 9
└── components/orders/                           # ★ 신규 디렉토리
    ├── orders-page.tsx                          # Task 9
    ├── mall-tabs.tsx                            # Task 6
    ├── date-range-filter.tsx                    # Task 6 (Plan 8 재사용)
    ├── orders-kpi-cards.tsx                     # Task 6
    ├── daily-orders-table.tsx                   # Task 7
    ├── product-ranking-table.tsx                # Task 7
    ├── visitor-stats-card.tsx                   # Task 8
    └── traffic-sources-table.tsx                # Task 8
```

---

### Task 1: migration 015 — visitors 테이블

**Files:**
- Create: `supabase/migrations/015_visitors_table.sql`

**Interfaces:**
- Produces: `visitors` 테이블 (brand_id, channel_account, mall_type, date UNIQUE) + RLS policy

- [ ] **Step 1: 신규 migration 작성**

`supabase/migrations/015_visitors_table.sql`:

```sql
-- Plan 10: cafe24 방문자수 저장 테이블
CREATE TABLE visitors (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  brand_id uuid NOT NULL REFERENCES brands(id) ON DELETE CASCADE,
  channel_account text NOT NULL,
  mall_type text NOT NULL,
  date date NOT NULL,
  total_visits int NOT NULL DEFAULT 0,
  unique_visits int NOT NULL DEFAULT 0,
  metadata jsonb DEFAULT '{}'::jsonb,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE(brand_id, mall_type, date)
);

CREATE INDEX idx_visitors_brand_date ON visitors(brand_id, date);

ALTER TABLE visitors ENABLE ROW LEVEL SECURITY;

CREATE POLICY visitors_owner ON visitors
  FOR ALL
  USING (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = visitors.brand_id AND brands.owner_id = auth.uid()
  ))
  WITH CHECK (EXISTS (
    SELECT 1 FROM brands
    WHERE brands.id = visitors.brand_id AND brands.owner_id = auth.uid()
  ));
```

- [ ] **Step 2: 커밋 + push (사용자가 SQL Editor 실행은 Task 10 배포 시)**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
git add supabase/migrations/015_visitors_table.sql
git commit -m "feat(migrations): 015 — visitors 테이블 + RLS (Plan 10 방문자수/유입경로)"
git push
```

---

### Task 2: migration 016 — enqueue_analytics cron + JOB_TYPE 매핑

**Files:**
- Create: `supabase/migrations/016_enqueue_analytics_cron.sql`
- Modify: `server/sync-worker/lib/job-type-routing.js`

**Interfaces:**
- Consumes: Plan 4 pg_cron + sync_jobs 구조
- Produces: `enqueue_analytics` cron (매일 UTC 18=KST 03), `analytics` job_type → `syncAnalytics` 매핑

- [ ] **Step 1: 신규 migration 작성**

`supabase/migrations/016_enqueue_analytics_cron.sql`:

```sql
-- Plan 10: cafe24 analytics (방문자수/유입경로) 매일 03 KST enqueue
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

- [ ] **Step 2: JOB_TYPE_TO_METHOD 매핑 추가**

기존 `server/sync-worker/lib/job-type-routing.js`:

```javascript
const JOB_TYPE_TO_METHOD = {
  orders: 'syncOrders',
  products: 'syncProducts',
  ad_stats: 'syncAdStats',
  ad_units: 'syncAdUnits',
  token_refresh: 'refreshToken',
}
```

변경:

```javascript
const JOB_TYPE_TO_METHOD = {
  orders: 'syncOrders',
  products: 'syncProducts',
  ad_stats: 'syncAdStats',
  ad_units: 'syncAdUnits',
  token_refresh: 'refreshToken',
  analytics: 'syncAnalytics',
}
```

- [ ] **Step 3: 로컬 syntax check**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker
node --check lib/job-type-routing.js
```

- [ ] **Step 4: 커밋 + push**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
git add supabase/migrations/016_enqueue_analytics_cron.sql server/sync-worker/lib/job-type-routing.js
git commit -m "feat(sync-worker): enqueue_analytics cron (KST 03) + analytics job_type 매핑"
git push
```

---

### Task 3: TS `lib/adapters/cafe24.ts` syncAnalytics throw stub

**Files:**
- Modify: `lib/adapters/cafe24.ts`

**Interfaces:**
- Consumes: `SyncContext`, `CredentialPayload` from `lib/adapters/_types.ts`
- Produces: cafe24Adapter.syncAnalytics = throw stub (Vercel 외 호출 차단)

- [ ] **Step 1: 파일 현재 상태 read (import + adapter export 부분 확인)**

`cafe24.ts` 상단 import + 하단 export 객체 확인. Plan 5 패턴으로 이미 `syncOrders`, `syncProducts`, `refreshToken` 있음.

- [ ] **Step 2: syncAnalytics throw stub 함수 정의 추가**

`syncOrders` throw 함수 다음 자리에:

```typescript
async function syncAnalytics(
  _creds: CredentialPayload,
  _ctx: SyncContext
): Promise<{ ok: false; error: string; retryable: boolean }> {
  throw new Error('syncAnalytics must run on virtual server sync-worker (not Vercel)')
}
```

adapter export 객체에 `syncAnalytics` 추가:

```typescript
export const cafe24Adapter: ChannelAdapter = {
  channel: 'cafe24',
  category: 'shop',
  authType: 'oauth',
  credentialFields: [...],   // 기존 유지
  buildPayload,
  validate,
  refreshToken,
  syncOrders,
  syncProducts,
  syncAnalytics,
}
```

- [ ] **Step 3: 빌드 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm run build
```

기대: 타입 에러 없음.

- [ ] **Step 4: 커밋 + push**

```powershell
git add lib/adapters/cafe24.ts
git commit -m "feat(adapters): cafe24.ts에 syncAnalytics 시그니처 추가 (throw — 가상서버 전용)"
git push
```

---

### Task 4: 가상서버 cafe24Adapter.syncAnalytics 실 구현

**Files:**
- Modify: `server/sync-worker/lib/adapters.js`

**Interfaces:**
- Consumes: 기존 `httpsRequest` helper, `yesterdayKST`, `createAdminClient`
- Produces: `cafe24Adapter.syncAnalytics(creds, ctx)` — cafe24 analytics API 3 호출 + visitors 테이블 upsert. 반환 `{ok, rowsUpserted, meta:{days, inflow_count}}`

- [ ] **Step 1: cafe24Adapter의 syncOrders 메서드 다음(같은 객체 내)에 syncAnalytics 추가**

adapters.js에서 `cafe24Adapter.syncOrders` 메서드 닫힘 `},` 다음, adapter 객체 닫힘 `}` 이전에 다음 메서드 삽입:

```javascript
  async syncAnalytics(creds, ctx) {
    const { mallId, accessToken } = creds
    const brandId = ctx.brandId
    const channelAccount = ctx.channelAccount
    if (!mallId || !accessToken || !brandId || !channelAccount) {
      return { ok: false, error: 'syncAnalytics: 필수 인자 누락', retryable: false }
    }

    // 기본 범위: 어제-30일 ~ 어제 (KST)
    const endDate = ctx.dateRangeEnd || yesterdayKST()
    const startDate =
      ctx.dateRangeStart ||
      (() => {
        const d = new Date(new Date(endDate).getTime() - 30 * 86400000)
        return d.toISOString().slice(0, 10)
      })()

    const base = 'https://ca-api.cafe24data.com'
    const query = `mall_id=${mallId}&shop_no=1&start_date=${startDate}&end_date=${endDate}`
    const headers = { Authorization: `Bearer ${accessToken}`, 'Content-Type': 'application/json' }

    // 1. 일별 방문자 (visitors/view?date_type=date)
    let visitDaily
    try {
      visitDaily = await httpsRequest(`${base}/visitors/view?${query}&date_type=date`, { method: 'GET', headers })
    } catch (e) {
      return { ok: false, error: `analytics visitors 호출 실패: ${e.message}`, retryable: true }
    }
    if (visitDaily.status === 401) return { ok: false, error: 'access_token 만료 (401 analytics)', retryable: true }
    if (visitDaily.status !== 200) {
      return {
        ok: false,
        error: `analytics visitors API 에러 (${visitDaily.status}): ${JSON.stringify(visitDaily.data).slice(0, 200)}`,
        retryable: true,
      }
    }

    // 2. 유입경로 (visitpaths/domains)
    let inflows
    try {
      inflows = await httpsRequest(`${base}/visitpaths/domains?${query}`, { method: 'GET', headers })
    } catch (e) {
      return { ok: false, error: `analytics inflows 호출 실패: ${e.message}`, retryable: true }
    }
    if (inflows.status !== 200) {
      return {
        ok: false,
        error: `analytics inflows API 에러 (${inflows.status})`,
        retryable: true,
      }
    }

    // 응답 파싱 (cafe24 analytics 응답 포맷: {count, visitors: [...]})
    const dailyItems = Array.isArray(visitDaily.data?.visitors)
      ? visitDaily.data.visitors
      : Array.isArray(visitDaily.data?.data)
      ? visitDaily.data.data
      : []
    const inflowItems = Array.isArray(inflows.data?.paths)
      ? inflows.data.paths
      : Array.isArray(inflows.data?.data)
      ? inflows.data.data
      : []
    const inflowJson = inflowItems.slice(0, 50) // 상위 50개만 저장 (metadata jsonb 크기 제한)

    const { createAdminClient } = require('./supabase')
    const admin = createAdminClient()

    const rows = dailyItems.map((it) => ({
      brand_id: brandId,
      channel_account: mallId,
      mall_type: channelAccount,
      date: it.date || it.stat_date || it.visit_date,
      total_visits: Number(it.visit_count ?? it.total_visits ?? it.visit ?? 0),
      unique_visits: Number(it.unique_visit_count ?? it.unique_visits ?? it.unique_visit ?? 0),
      metadata: { inflows: inflowJson },
      updated_at: new Date().toISOString(),
    })).filter((r) => r.date)

    if (rows.length === 0) {
      return { ok: true, rowsUpserted: 0, meta: { days: 0, inflow_count: inflowJson.length } }
    }

    const { data, error: upsertErr } = await admin
      .from('visitors')
      .upsert(rows, { onConflict: 'brand_id,mall_type,date' })
      .select('id')

    if (upsertErr) {
      return { ok: false, error: `visitors upsert 실패: ${upsertErr.message}`, retryable: true }
    }

    return {
      ok: true,
      rowsUpserted: data?.length ?? 0,
      meta: { days: rows.length, inflow_count: inflowJson.length },
    }
  },
```

- [ ] **Step 2: 로컬 syntax check**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker
node --check lib/adapters.js
```

- [ ] **Step 3: 커밋 + push**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
git add server/sync-worker/lib/adapters.js
git commit -m "feat(sync-worker): cafe24Adapter.syncAnalytics — visitors/view + visitpaths/domains → visitors 테이블 upsert"
git push
```

---

### Task 5: `lib/queries/orders.ts` 쿼리 헬퍼

**Files:**
- Create: `lib/queries/orders.ts`

**Interfaces:**
- Consumes: `@supabase/supabase-js` SupabaseClient
- Produces:
  - `DateRange`, `OrderKpis`, `DailyRow`, `ProductRow`, `VisitorRow`, `TrafficRow` 타입
  - 6 함수 (KST 기준 날짜 헬퍼 포함):
    - `getMallList(supabase, brandId): Promise<string[]>` — orders.mall_type DISTINCT
    - `getOrdersKpis(supabase, brandId, mall, range): Promise<OrderKpis>` — mall이 'all'이면 필터 없음
    - `getDailyOrders(supabase, brandId, mall, range): Promise<DailyRow[]>`
    - `getProductRanking(supabase, brandId, mall, range): Promise<ProductRow[]>` — top 10 by amount SUM
    - `getVisitors(supabase, brandId, mall, range): Promise<VisitorRow>` — 방문자 SUM + 일별 시리즈
    - `getTrafficSources(supabase, brandId, mall, range): Promise<TrafficRow[]>` — 유입경로 top 10

- [ ] **Step 1: 신규 파일 작성**

`lib/queries/orders.ts`:

```typescript
import type { SupabaseClient } from '@supabase/supabase-js'

export type DateRange = { from: string; to: string }

export type OrderKpis = {
  totalRevenue: number
  orderCount: number
  finalRevenue: number
  refundAmount: number
  avgOrderValue: number | null
  visits: number | null
  conversionRate: number | null
  newOrderRate: number | null
}

export type DailyRow = {
  date: string
  revenue: number
  orderCount: number
  avgOrderValue: number | null
}

export type ProductRow = {
  product_name: string
  qty: number
  amount: number
  share: number
}

export type VisitorDailyPoint = { date: string; visits: number }
export type VisitorRow = {
  totalVisits: number
  uniqueVisits: number
  daily: VisitorDailyPoint[]
}

export type TrafficRow = {
  domain: string
  visits: number
  share: number
}

function toNum(v: number | string | null | undefined): number {
  if (typeof v === 'number') return v
  if (typeof v === 'string') return Number(v) || 0
  return 0
}

// PostgREST 1000행 우회 페이지네이션 (Plan 8/9 패턴)
async function fetchAllOrders(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange,
  columns: string
): Promise<Record<string, unknown>[]> {
  const PAGE = 1000
  const all: Record<string, unknown>[] = []
  let offset = 0
  while (true) {
    let q = supabase
      .from('orders')
      .select(columns)
      .eq('brand_id', brandId)
      .gte('date', range.from)
      .lte('date', range.to)
    if (mall !== 'all') q = q.eq('mall_type', mall)
    const { data, error } = await q.range(offset, offset + PAGE - 1)
    if (error) throw new Error(`orders 조회 실패: ${error.message}`)
    const chunk = (data ?? []) as Record<string, unknown>[]
    all.push(...chunk)
    if (chunk.length < PAGE) break
    offset += PAGE
    if (offset > 200000) break
  }
  return all
}

export async function getMallList(
  supabase: SupabaseClient,
  brandId: string
): Promise<string[]> {
  const { data, error } = await supabase
    .from('orders')
    .select('mall_type')
    .eq('brand_id', brandId)
    .limit(10000)
  if (error) throw new Error(`mall list 조회 실패: ${error.message}`)
  const set = new Set<string>()
  for (const r of (data ?? []) as { mall_type?: string }[]) {
    if (r.mall_type) set.add(r.mall_type)
  }
  return Array.from(set).sort()
}

export async function getOrdersKpis(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange
): Promise<OrderKpis> {
  const rows = await fetchAllOrders(
    supabase,
    brandId,
    mall,
    range,
    'total_amount, is_cancelled, is_new'
  )
  let totalRevenue = 0
  let orderCount = 0
  let refundAmount = 0
  let newCount = 0
  for (const r of rows) {
    const amount = toNum(r.total_amount as number | string | null)
    const cancelled = r.is_cancelled === true
    if (cancelled) {
      refundAmount += amount
    } else {
      totalRevenue += amount
      orderCount += 1
      if (r.is_new === true) newCount += 1
    }
  }
  const finalRevenue = totalRevenue - refundAmount
  const avgOrderValue = orderCount > 0 ? totalRevenue / orderCount : null
  const newOrderRate = orderCount > 0 ? (newCount / orderCount) * 100 : null

  // 방문자 (visitors 테이블에서 mall_type + range) — mall='all' 시 null
  let visits: number | null = null
  let conversionRate: number | null = null
  if (mall !== 'all') {
    const { data: vRows, error: vErr } = await supabase
      .from('visitors')
      .select('unique_visits')
      .eq('brand_id', brandId)
      .eq('mall_type', mall)
      .gte('date', range.from)
      .lte('date', range.to)
      .limit(10000)
    if (!vErr && vRows && vRows.length > 0) {
      visits = vRows.reduce((s, r) => s + toNum((r as { unique_visits?: number }).unique_visits), 0)
      conversionRate = visits > 0 ? (orderCount / visits) * 100 : null
    }
  }

  return {
    totalRevenue,
    orderCount,
    finalRevenue,
    refundAmount,
    avgOrderValue,
    visits,
    conversionRate,
    newOrderRate,
  }
}

export async function getDailyOrders(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange
): Promise<DailyRow[]> {
  const rows = await fetchAllOrders(
    supabase,
    brandId,
    mall,
    range,
    'date, total_amount, is_cancelled'
  )
  const byDate = new Map<string, { revenue: number; count: number }>()
  for (const r of rows) {
    if (r.is_cancelled === true) continue
    const d = String(r.date)
    const cur = byDate.get(d) ?? { revenue: 0, count: 0 }
    cur.revenue += toNum(r.total_amount as number | string | null)
    cur.count += 1
    byDate.set(d, cur)
  }
  return Array.from(byDate.entries())
    .map(([date, v]) => ({
      date,
      revenue: v.revenue,
      orderCount: v.count,
      avgOrderValue: v.count > 0 ? v.revenue / v.count : null,
    }))
    .sort((a, b) => a.date.localeCompare(b.date))
}

export async function getProductRanking(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange
): Promise<ProductRow[]> {
  // orders에서 브랜드 + 기간 + mall 필터로 order.id 목록 확보 후 order_items 조회
  const orderRows = await fetchAllOrders(
    supabase,
    brandId,
    mall,
    range,
    'id, is_cancelled'
  )
  const orderIds = orderRows
    .filter((r) => r.is_cancelled !== true)
    .map((r) => r.id as string)
  if (orderIds.length === 0) return []

  const PAGE = 1000
  const all: { product_name: string; qty: number; amount: number }[] = []
  for (let i = 0; i < orderIds.length; i += PAGE) {
    const batch = orderIds.slice(i, i + PAGE)
    const { data, error } = await supabase
      .from('order_items')
      .select('product_name, qty, amount')
      .in('order_id', batch)
      .limit(100000)
    if (error) throw new Error(`order_items 조회 실패: ${error.message}`)
    for (const r of (data ?? []) as {
      product_name?: string
      qty?: number
      amount?: number | string
    }[]) {
      all.push({
        product_name: r.product_name ?? '상품',
        qty: toNum(r.qty ?? 0),
        amount: toNum(r.amount ?? 0),
      })
    }
  }

  const byName = new Map<string, { qty: number; amount: number }>()
  for (const it of all) {
    const cur = byName.get(it.product_name) ?? { qty: 0, amount: 0 }
    cur.qty += it.qty
    cur.amount += it.amount
    byName.set(it.product_name, cur)
  }
  const totalAmount = Array.from(byName.values()).reduce((s, v) => s + v.amount, 0)
  return Array.from(byName.entries())
    .map(([product_name, v]) => ({
      product_name,
      qty: v.qty,
      amount: v.amount,
      share: totalAmount > 0 ? (v.amount / totalAmount) * 100 : 0,
    }))
    .sort((a, b) => b.amount - a.amount)
    .slice(0, 10)
}

export async function getVisitors(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange
): Promise<VisitorRow> {
  if (mall === 'all') return { totalVisits: 0, uniqueVisits: 0, daily: [] }
  const { data } = await supabase
    .from('visitors')
    .select('date, total_visits, unique_visits')
    .eq('brand_id', brandId)
    .eq('mall_type', mall)
    .gte('date', range.from)
    .lte('date', range.to)
    .order('date', { ascending: true })
    .limit(10000)
  const rows = (data ?? []) as { date: string; total_visits?: number; unique_visits?: number }[]
  const totalVisits = rows.reduce((s, r) => s + toNum(r.total_visits), 0)
  const uniqueVisits = rows.reduce((s, r) => s + toNum(r.unique_visits), 0)
  const daily = rows.map((r) => ({ date: r.date, visits: toNum(r.unique_visits) }))
  return { totalVisits, uniqueVisits, daily }
}

export async function getTrafficSources(
  supabase: SupabaseClient,
  brandId: string,
  mall: string,
  range: DateRange
): Promise<TrafficRow[]> {
  if (mall === 'all') return []
  // 최근 metadata.inflows 최신 1행에서 가져옴 (매일 upsert로 덮어써지므로 range 마지막날 사용)
  const { data } = await supabase
    .from('visitors')
    .select('metadata')
    .eq('brand_id', brandId)
    .eq('mall_type', mall)
    .lte('date', range.to)
    .order('date', { ascending: false })
    .limit(1)
  const row = (data ?? [])[0] as { metadata?: { inflows?: Array<Record<string, unknown>> } } | undefined
  const inflows = row?.metadata?.inflows ?? []
  const parsed = inflows.map((it) => ({
    domain: String(it.domain ?? it.host ?? it.name ?? '알 수 없음'),
    visits: toNum((it.visit_count ?? it.visits ?? it.count) as number | string | null),
  }))
  const total = parsed.reduce((s, r) => s + r.visits, 0)
  return parsed
    .map((r) => ({ ...r, share: total > 0 ? (r.visits / total) * 100 : 0 }))
    .sort((a, b) => b.visits - a.visits)
    .slice(0, 10)
}
```

- [ ] **Step 2: 빌드 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add lib/queries/orders.ts
git commit -m "feat(orders): lib/queries/orders.ts (6 함수 — KPI/일별/상품/방문자/유입/mall)"
git push
```

---

### Task 6: `mall-tabs.tsx` + `date-range-filter.tsx` + `orders-kpi-cards.tsx`

**Files:**
- Create: `components/orders/mall-tabs.tsx`
- Create: `components/orders/date-range-filter.tsx`
- Create: `components/orders/orders-kpi-cards.tsx`

**Interfaces:**
- Consumes: `OrderKpis` (Task 5), `next/link`, `next/navigation`
- Produces:
  - `<MallTabs brandId, malls, activeMall, range />` — 탭 클릭 시 URL 갱신
  - `<DateRangeFilter value, onChange />` — Plan 8 pattern, default '당월'
  - `<OrdersKpiCards data, showVisits, showNew />` — 조건부 KPI 8

- [ ] **Step 1: `mall-tabs.tsx` 작성**

```typescript
'use client'
import Link from 'next/link'
import type { Route } from 'next'
import { cn } from '@/lib/utils'
import type { DateRange } from '@/lib/queries/orders'

type Props = {
  brandId: string
  malls: string[]
  activeMall: string
  range: DateRange
}

function buildHref(brandId: string, mall: string, range: DateRange): string {
  const q = new URLSearchParams({ mall, from: range.from, to: range.to })
  return `/brands/${brandId}/orders?${q.toString()}`
}

export function MallTabs({ brandId, malls, activeMall, range }: Props) {
  const items = ['all', ...malls]
  return (
    <div className="flex flex-wrap gap-2 border-b pb-2">
      {items.map((m) => {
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
            {m === 'all' ? '전체' : m}
          </Link>
        )
      })}
    </div>
  )
}
```

- [ ] **Step 2: `date-range-filter.tsx` 작성**

Plan 8의 `components/ad-stats/date-range-filter.tsx`와 유사하지만 default가 '당월', URL 갱신 콜백 지원.

```typescript
'use client'
import { useRouter } from 'next/navigation'
import { Button } from '@/components/ui/button'
import type { DateRange } from '@/lib/queries/orders'

const PRESETS = ['7일', '30일', '당월', '전월'] as const
type Preset = (typeof PRESETS)[number]

function kstNow(): Date {
  return new Date(Date.now() + 9 * 60 * 60 * 1000)
}
function ymd(d: Date): string {
  return d.toISOString().slice(0, 10)
}

export function presetRange(p: Preset): DateRange {
  const now = kstNow()
  const yesterday = new Date(now.getTime() - 86400000)
  if (p === '7일')
    return { from: ymd(new Date(yesterday.getTime() - 6 * 86400000)), to: ymd(yesterday) }
  if (p === '30일')
    return { from: ymd(new Date(yesterday.getTime() - 29 * 86400000)), to: ymd(yesterday) }
  if (p === '당월')
    return {
      from: ymd(new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1))),
      to: ymd(yesterday),
    }
  const firstOfThis = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1))
  const lastOfPrev = new Date(firstOfThis.getTime() - 86400000)
  const firstOfPrev = new Date(Date.UTC(lastOfPrev.getUTCFullYear(), lastOfPrev.getUTCMonth(), 1))
  return { from: ymd(firstOfPrev), to: ymd(lastOfPrev) }
}

export function defaultRange(): DateRange {
  return presetRange('당월')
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
    router.push(`/brands/${brandId}/orders?${q.toString()}`)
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

- [ ] **Step 3: `orders-kpi-cards.tsx` 작성**

```typescript
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { OrderKpis } from '@/lib/queries/orders'

function fmtWon(n: number): string {
  return `₩${Math.round(n).toLocaleString('ko-KR')}`
}
function fmtCount(n: number): string {
  return `${n.toLocaleString('ko-KR')}건`
}
function fmtPercent(n: number | null): string {
  return n === null ? '—' : `${n.toFixed(1)}%`
}

type Props = {
  data: OrderKpis
  showVisits: boolean
  showNew: boolean
}

export function OrdersKpiCards({ data, showVisits, showNew }: Props) {
  const cards: { label: string; emoji: string; color: string; value: string }[] = [
    { label: '총 주문금액', emoji: '💰', color: 'text-emerald-600', value: fmtWon(data.totalRevenue) },
    { label: '주문 건수', emoji: '🛒', color: 'text-blue-600', value: fmtCount(data.orderCount) },
    { label: '최종 매출', emoji: '💵', color: 'text-emerald-700', value: fmtWon(data.finalRevenue) },
    { label: '환불 금액', emoji: '↩️', color: 'text-rose-600', value: fmtWon(data.refundAmount) },
    {
      label: '객단가',
      emoji: '📊',
      color: 'text-purple-600',
      value: data.avgOrderValue === null ? '—' : fmtWon(data.avgOrderValue),
    },
  ]
  if (showVisits) {
    cards.push({
      label: '방문자수',
      emoji: '👁',
      color: 'text-cyan-600',
      value: data.visits === null ? '—' : `${data.visits.toLocaleString('ko-KR')}명`,
    })
    cards.push({
      label: '구매 전환률',
      emoji: '🎯',
      color: 'text-amber-600',
      value: fmtPercent(data.conversionRate),
    })
  }
  if (showNew) {
    cards.push({
      label: '신규 주문 비율',
      emoji: '🆕',
      color: 'text-green-600',
      value: fmtPercent(data.newOrderRate),
    })
  }
  return (
    <div className="grid grid-cols-2 gap-3 md:grid-cols-4">
      {cards.map((c) => (
        <Card key={c.label}>
          <CardHeader className="pb-2">
            <CardTitle className="flex items-center gap-2 text-sm font-medium text-muted-foreground">
              <span>{c.emoji}</span>
              <span>{c.label}</span>
            </CardTitle>
          </CardHeader>
          <CardContent>
            <div className={`text-xl font-bold ${c.color}`}>{c.value}</div>
          </CardContent>
        </Card>
      ))}
    </div>
  )
}
```

- [ ] **Step 4: 빌드 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm run build
```

- [ ] **Step 5: 커밋 + push**

```powershell
git add components/orders/mall-tabs.tsx components/orders/date-range-filter.tsx components/orders/orders-kpi-cards.tsx
git commit -m "feat(orders): MallTabs + DateRangeFilter + OrdersKpiCards (URL query 기반 상태)"
git push
```

---

### Task 7: `daily-orders-table.tsx` + `product-ranking-table.tsx`

**Files:**
- Create: `components/orders/daily-orders-table.tsx`
- Create: `components/orders/product-ranking-table.tsx`

**Interfaces:**
- Consumes: `DailyRow`, `ProductRow` (Task 5)
- Produces: `<DailyOrdersTable data />`, `<ProductRankingTable data />`

- [ ] **Step 1: `daily-orders-table.tsx` 작성**

```typescript
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { DailyRow } from '@/lib/queries/orders'

function fmtWon(n: number): string {
  return `₩${Math.round(n).toLocaleString('ko-KR')}`
}

export function DailyOrdersTable({ data }: { data: DailyRow[] }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">📅 일별 매출</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">날짜</th>
                <th className="py-2 pr-4 text-right">매출</th>
                <th className="py-2 pr-4 text-right">주문 건수</th>
                <th className="py-2 pr-4 text-right">객단가</th>
              </tr>
            </thead>
            <tbody>
              {data.length === 0 && (
                <tr>
                  <td colSpan={4} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {data.map((r) => (
                <tr key={r.date} className="border-b">
                  <td className="py-2 pr-4">{r.date}</td>
                  <td className="py-2 pr-4 text-right">{fmtWon(r.revenue)}</td>
                  <td className="py-2 pr-4 text-right">
                    {r.orderCount.toLocaleString('ko-KR')}건
                  </td>
                  <td className="py-2 pr-4 text-right">
                    {r.avgOrderValue === null ? '—' : fmtWon(r.avgOrderValue)}
                  </td>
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

- [ ] **Step 2: `product-ranking-table.tsx` 작성**

```typescript
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { ProductRow } from '@/lib/queries/orders'

function fmtWon(n: number): string {
  return `₩${Math.round(n).toLocaleString('ko-KR')}`
}

export function ProductRankingTable({ data }: { data: ProductRow[] }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">🏆 상품 판매 순위 (Top 10)</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">#</th>
                <th className="py-2 pr-4">상품명</th>
                <th className="py-2 pr-4 text-right">판매 수량</th>
                <th className="py-2 pr-4 text-right">매출액</th>
                <th className="py-2 pr-4 text-right">비중</th>
              </tr>
            </thead>
            <tbody>
              {data.length === 0 && (
                <tr>
                  <td colSpan={5} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {data.map((r, i) => (
                <tr key={`${r.product_name}-${i}`} className="border-b">
                  <td className="py-2 pr-4 font-medium">{i + 1}</td>
                  <td className="py-2 pr-4">{r.product_name}</td>
                  <td className="py-2 pr-4 text-right">
                    {r.qty.toLocaleString('ko-KR')}개
                  </td>
                  <td className="py-2 pr-4 text-right">{fmtWon(r.amount)}</td>
                  <td className="py-2 pr-4 text-right">{r.share.toFixed(1)}%</td>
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

- [ ] **Step 3: 빌드 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm run build
```

- [ ] **Step 4: 커밋 + push**

```powershell
git add components/orders/daily-orders-table.tsx components/orders/product-ranking-table.tsx
git commit -m "feat(orders): DailyOrdersTable + ProductRankingTable (top 10)"
git push
```

---

### Task 8: `visitor-stats-card.tsx` + `traffic-sources-table.tsx`

**Files:**
- Create: `components/orders/visitor-stats-card.tsx`
- Create: `components/orders/traffic-sources-table.tsx`

**Interfaces:**
- Consumes: `VisitorRow`, `TrafficRow` (Task 5)
- Produces:
  - `<VisitorStatsCard data />` — 방문자 요약 + Recharts AreaChart mini
  - `<TrafficSourcesTable data />` — 유입경로 top 10

- [ ] **Step 1: `visitor-stats-card.tsx` 작성**

```typescript
'use client'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import {
  AreaChart,
  Area,
  XAxis,
  YAxis,
  Tooltip,
  CartesianGrid,
  ResponsiveContainer,
} from 'recharts'
import type { VisitorRow } from '@/lib/queries/orders'

export function VisitorStatsCard({ data }: { data: VisitorRow }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">👁 방문자 통계</CardTitle>
      </CardHeader>
      <CardContent className="space-y-4">
        <div className="grid grid-cols-2 gap-3">
          <div>
            <div className="text-xs text-muted-foreground">총 방문자</div>
            <div className="text-lg font-bold text-cyan-700">
              {data.totalVisits.toLocaleString('ko-KR')}
            </div>
          </div>
          <div>
            <div className="text-xs text-muted-foreground">순 방문자</div>
            <div className="text-lg font-bold text-cyan-600">
              {data.uniqueVisits.toLocaleString('ko-KR')}
            </div>
          </div>
        </div>
        <div className="h-40 w-full">
          {data.daily.length === 0 ? (
            <div className="flex h-full items-center justify-center text-sm text-muted-foreground">
              데이터 없음
            </div>
          ) : (
            <ResponsiveContainer width="100%" height="100%">
              <AreaChart data={data.daily}>
                <CartesianGrid strokeDasharray="3 3" />
                <XAxis dataKey="date" fontSize={11} />
                <YAxis fontSize={11} />
                <Tooltip
                  formatter={(v) => (typeof v === 'number' ? v.toLocaleString('ko-KR') : '—')}
                />
                <Area
                  type="monotone"
                  dataKey="visits"
                  stroke="#06B6D4"
                  fill="#06B6D4"
                  fillOpacity={0.2}
                  strokeWidth={2}
                />
              </AreaChart>
            </ResponsiveContainer>
          )}
        </div>
      </CardContent>
    </Card>
  )
}
```

- [ ] **Step 2: `traffic-sources-table.tsx` 작성**

```typescript
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { TrafficRow } from '@/lib/queries/orders'

export function TrafficSourcesTable({ data }: { data: TrafficRow[] }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">🌐 유입경로 (Top 10)</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">#</th>
                <th className="py-2 pr-4">도메인</th>
                <th className="py-2 pr-4 text-right">방문 수</th>
                <th className="py-2 pr-4 text-right">비중</th>
              </tr>
            </thead>
            <tbody>
              {data.length === 0 && (
                <tr>
                  <td colSpan={4} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {data.map((r, i) => (
                <tr key={`${r.domain}-${i}`} className="border-b">
                  <td className="py-2 pr-4 font-medium">{i + 1}</td>
                  <td className="py-2 pr-4">{r.domain}</td>
                  <td className="py-2 pr-4 text-right">
                    {r.visits.toLocaleString('ko-KR')}
                  </td>
                  <td className="py-2 pr-4 text-right">{r.share.toFixed(1)}%</td>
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

- [ ] **Step 3: 빌드 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm run build
```

- [ ] **Step 4: 커밋 + push**

```powershell
git add components/orders/visitor-stats-card.tsx components/orders/traffic-sources-table.tsx
git commit -m "feat(orders): VisitorStatsCard (Recharts AreaChart) + TrafficSourcesTable"
git push
```

---

### Task 9: `orders-page.tsx` + `page.tsx` 본격 구현

**Files:**
- Create: `components/orders/orders-page.tsx`
- Modify: `app/(dashboard)/brands/[brandId]/orders/page.tsx` (기존 빠른 버전 완전 교체)

**Interfaces:**
- Consumes: 모든 이전 Task 결과 (MallTabs, DateRangeFilter, OrdersKpiCards, DailyOrdersTable, ProductRankingTable, VisitorStatsCard, TrafficSourcesTable) + `lib/queries/orders.ts` 6 함수 + `createServerClient`
- Produces: 본격 매출 분석 페이지

- [ ] **Step 1: `orders-page.tsx` 작성 (Server-renderable — 데이터 받아 렌더링)**

```typescript
import { MallTabs } from './mall-tabs'
import { DateRangeFilter } from './date-range-filter'
import { OrdersKpiCards } from './orders-kpi-cards'
import { DailyOrdersTable } from './daily-orders-table'
import { ProductRankingTable } from './product-ranking-table'
import { VisitorStatsCard } from './visitor-stats-card'
import { TrafficSourcesTable } from './traffic-sources-table'
import type {
  DateRange,
  OrderKpis,
  DailyRow,
  ProductRow,
  VisitorRow,
  TrafficRow,
} from '@/lib/queries/orders'

type Props = {
  brand: { id: string; name: string }
  malls: string[]
  mall: string
  range: DateRange
  kpis: OrderKpis
  daily: DailyRow[]
  products: ProductRow[]
  visitors: VisitorRow
  traffic: TrafficRow[]
  hasVisitors: boolean
  hasNewData: boolean
}

export function OrdersPage({
  brand,
  malls,
  mall,
  range,
  kpis,
  daily,
  products,
  visitors,
  traffic,
  hasVisitors,
  hasNewData,
}: Props) {
  return (
    <div className="space-y-6">
      <div className="flex flex-wrap items-end justify-between gap-3">
        <h1 className="text-2xl font-bold">{brand.name} — 매출 분석</h1>
        <DateRangeFilter brandId={brand.id} mall={mall} value={range} />
      </div>

      <MallTabs brandId={brand.id} malls={malls} activeMall={mall} range={range} />

      {malls.length === 0 ? (
        <div className="rounded-md border p-4 text-sm text-muted-foreground">
          아직 쇼핑몰이 등록되지 않았습니다. 매체 연결에서 카페24 또는 스마트스토어를 등록하세요.
        </div>
      ) : (
        <>
          <OrdersKpiCards data={kpis} showVisits={hasVisitors} showNew={hasNewData} />
          <DailyOrdersTable data={daily} />
          <ProductRankingTable data={products} />
          {hasVisitors && (
            <div className="grid gap-4 md:grid-cols-2">
              <VisitorStatsCard data={visitors} />
              <TrafficSourcesTable data={traffic} />
            </div>
          )}
        </>
      )}
    </div>
  )
}
```

- [ ] **Step 2: `page.tsx` 전체 교체 (기존 빠른 버전 → 본격)**

`app/(dashboard)/brands/[brandId]/orders/page.tsx` 완전 교체:

```typescript
import { notFound } from 'next/navigation'
import { createServerClient } from '@/lib/supabase/server'
import { OrdersPage } from '@/components/orders/orders-page'
import {
  getMallList,
  getOrdersKpis,
  getDailyOrders,
  getProductRanking,
  getVisitors,
  getTrafficSources,
  type DateRange,
} from '@/lib/queries/orders'
import { defaultRange } from '@/components/orders/date-range-filter'

export default async function BrandOrdersPage({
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

  // 쿼리 params 검증
  const dr = defaultRange()
  const range: DateRange = {
    from: sp.from ?? dr.from,
    to: sp.to ?? dr.to,
  }
  const malls = await getMallList(supabase, brandId)
  const mall = sp.mall && (sp.mall === 'all' || malls.includes(sp.mall)) ? sp.mall : 'all'

  const [kpis, daily, products, visitors, traffic] = await Promise.all([
    getOrdersKpis(supabase, brandId, mall, range),
    getDailyOrders(supabase, brandId, mall, range),
    getProductRanking(supabase, brandId, mall, range),
    getVisitors(supabase, brandId, mall, range),
    getTrafficSources(supabase, brandId, mall, range),
  ])

  const hasVisitors = mall !== 'all' && visitors.daily.length > 0
  const hasNewData = kpis.newOrderRate !== null

  return (
    <OrdersPage
      brand={brand}
      malls={malls}
      mall={mall}
      range={range}
      kpis={kpis}
      daily={daily}
      products={products}
      visitors={visitors}
      traffic={traffic}
      hasVisitors={hasVisitors}
      hasNewData={hasNewData}
    />
  )
}
```

- [ ] **Step 3: 빌드 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm run build
```

기대: 빌드 성공. `/brands/{id}/orders` 접근 시 쇼핑몰 탭 + KPI + 표 표시.

- [ ] **Step 4: 커밋 + push**

```powershell
git add components/orders/orders-page.tsx 'app/(dashboard)/brands/[brandId]/orders/page.tsx'
git commit -m "feat(orders): 매출 분석 페이지 본격 구현 (URL query + 8 KPI + 일별/상품/방문자/유입)"
git push
```

---

### Task 10: 가상서버 deploy + Supabase migration 실행 (사용자)

**Files:** 외부 작업 (Supabase SQL Editor + scp + pm2 reload)

**Interfaces:**
- Produces: 운영에 Plan 10 반영 (visitors 테이블 + cron + syncAnalytics 코드)

- [ ] **Step 1: Supabase SQL Editor에서 migration 015 + 016 순차 실행**

015_visitors_table.sql 내용 그대로 붙여 실행 → "Success".

016_enqueue_analytics_cron.sql 내용 붙여 실행 → "Success".

확인:
```sql
SELECT * FROM cron.job WHERE jobname='enqueue_analytics';
```
기대: 1행, schedule='0 18 * * *', command에 `channel = 'cafe24'`.

- [ ] **Step 2: 가상서버에 adapters.js + job-type-routing.js scp**

로컬 PowerShell:

```powershell
scp C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker\lib\adapters.js root@203.245.41.105:/root/sync-worker/lib/adapters.js
scp C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker\lib\job-type-routing.js root@203.245.41.105:/root/sync-worker/lib/job-type-routing.js
```

- [ ] **Step 3: 가상서버 pm2 reload**

가상서버 SSH:

```bash
pm2 reload sync-worker
sleep 5
pm2 logs sync-worker --lines 10 --nostream
```

기대: `sync-worker starting` + 에러 없음.

- [ ] **Step 4: manual syncAnalytics enqueue 검증**

Supabase SQL Editor:

```sql
INSERT INTO sync_jobs (brand_id, credential_id, channel, job_type, scheduled_at)
SELECT brand_id, id, channel, 'analytics', now()
FROM brand_credentials WHERE channel='cafe24' AND status='active' LIMIT 1;
```

1~2분 후:

```sql
SELECT status, result_summary, error_message
FROM sync_jobs WHERE job_type='analytics' AND channel='cafe24'
ORDER BY created_at DESC LIMIT 3;
```

기대: `status='completed'`, `result_summary={rowsUpserted:N, meta:{days, inflow_count}}`.

- [ ] **Step 5: visitors 테이블 확인**

```sql
SELECT count(*), min(date), max(date) FROM visitors WHERE brand_id='fd66b113-548b-44b0-8510-b7f49e302145';
```

기대: 최근 30일치 행 존재.

> 만약 응답 파싱 에러 (필드명 다름)이면 result_summary.error_message 확인 후 Task 4의 dailyItems/inflowItems 파싱 부분 fix.

이 task는 외부 작업이라 커밋 없음.

---

### Task 11: 사용자 검증 (Vercel deploy 후 7 시나리오)

**Files:** 외부 작업 (Vercel + 브라우저)

**Interfaces:**
- Produces: spec §10 검증 7 시나리오 통과

- [ ] **Step 1: Vercel deploy Ready 확인**

`https://order-manager-saas-bay.vercel.app` 접근 가능 확인.

- [ ] **Step 2: 팔레오 브랜드 매출 페이지 진입 (전체 탭)**

`/brands/fd66b113-.../orders` (default `?mall=all`):
- 쇼핑몰 탭: 전체 / 팔레오 자사몰 / 브랜드스토어 / 도깨비나라
- KPI 5 (총 주문 / 건수 / 최종 / 환불 / 객단가) — 방문자/전환/신규 X
- 일별 매출 표 + 상품 top 10

- [ ] **Step 3: 팔레오 자사몰 탭 클릭**

URL `?mall=팔레오 자사몰`:
- KPI 8 (방문자 + 전환 + 신규 포함)
- 방문자 통계 카드 + Recharts AreaChart
- 유입경로 top 10 표

- [ ] **Step 4: 브랜드스토어 탭 클릭**

URL `?mall=브랜드스토어`:
- KPI 5 + 신규(있으면) = 6 (방문자/전환/유입 없음)
- 일별 + 상품 top 10

- [ ] **Step 5: 기간 preset 변경**

당월 → 전월 클릭 → URL `?from=...&to=...` 갱신 → 자동 refetch. 데이터 갱신 확인.

- [ ] **Step 6: 자격증명 없는 브랜드 (아프리모)**

`/brands/02616464-.../orders`: "아직 쇼핑몰이 등록되지 않았습니다" 안내.

- [ ] **Step 7: 모바일 dev tools**

폭 < 768px: KPI 그리드 2열, 탭 가로 스크롤, 표 가로 스크롤. 확인.

이 task는 외부 작업이라 커밋 없음.

---

## Plan 10 완료 기준

- [ ] migration 015 visitors 테이블 + RLS
- [ ] migration 016 enqueue_analytics + JOB_TYPE 매핑
- [ ] TS cafe24.ts syncAnalytics throw stub
- [ ] 가상서버 cafe24Adapter.syncAnalytics 실 구현
- [ ] lib/queries/orders.ts (6 함수)
- [ ] components/orders/ (7 컴포넌트)
- [ ] page.tsx 본격 구현
- [ ] Supabase migration 실행 + 가상서버 deploy + syncAnalytics 검증
- [ ] 7 검증 시나리오 통과

## Plan 10 이후

- Plan 11: 상품 분석 페이지 (`/products` — catalog_products + 이미지 + order_items JOIN)
- Plan 12: 광고비 vs 매출 통합 ROAS
- 카테고리별 매출 (product_category_map 이관)
- Plan 9 minor Plan 10에서 처리: `getHomeKpis` 내부 Promise.all 병렬화 + `monthOrders`의 `lte(today)` 방어

---

## 위험 + 완화

| 위험 | 완화 |
|---|---|
| cafe24 analytics 응답 필드명이 실제와 다름 (visit_count vs visitors 등) | Task 4 코드에 fallback (`it.visit_count ?? it.total_visits ?? it.visit`). Task 10 검증에서 실제 응답 확인 후 Task 4 fix |
| visitors 테이블 최근 데이터만 있음 (30일치) → 30일 초과 range 조회 시 부족 | Task 4가 매일 30일치 upsert → 자연 누적. 초기 backfill은 manual enqueue with `dateRangeStart` |
| mall_type 별칭이 사용자 정의라 visitors 매칭 실패 가능 | 자격증명 등록 시 channel_account와 orders의 mall_type이 같은 값 (Plan 6 hotfix 이후 규칙). Task 4의 mall_type=ctx.channelAccount로 매칭 유지 |
| PostgREST 1000행 limit → orders/order_items 큰 데이터 truncate | Task 5 `fetchAllOrders` range() 페이지네이션 loop + `.limit(100000)` 방어 |
| Server Component가 매 요청 refetch → 잦은 클릭 시 부하 | orders는 하루 최대 수백~수천건이라 5개 병렬 쿼리 합쳐 500ms 이내. SWR 마이그레이션은 후속 |
| shopping mall이 아닌 광고 자격증명(naver_ad)이 mall list에 포함? | getMallList는 orders.mall_type DISTINCT라 광고 데이터 미포함. 안전 |
| syncAnalytics 4xx 시 잡 계속 실패 | retryable=true. MAX_RETRY(3)까지 재시도 후 final fail. Plan 7a syncAdUnits 패턴과 다름 (analytics는 매일 cron이라 retry 유의미) |
| Task 5 상품 top10에서 order_id IN 절이 큰 배열이면 응답 느림 | 1000개씩 batch. `orders.id IN (batch)` PostgREST 처리 안전 |
| 광고 채널 탭(Plan 8 patch)과 유사한 자격증명 기반 탭 필요 여부 | mall-tabs는 orders 데이터 기반이라 이미 등록 자격증명 반영됨. 별도 조회 불필요 |
| Task 4의 KST 기준 계산이 UTC/KST 혼동 | `.toISOString().slice(0, 10)`는 UTC 기준 — kstNow() 후 slice면 KST 날짜. 검증에서 확인 |
