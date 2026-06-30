# Plan 8 — 광고 분석 뷰 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** SaaS 브랜드 페이지에 광고 분석 sub-route `/brands/[brandId]/ad-stats` 구축. KPI 카드 + 일별/광고영역별/캠페인별/키워드별 테이블 + Recharts 트렌드 모달.

**Architecture:** Next.js 16 App Router. page.tsx는 Server Component (auth + brand + 자격증명 count) → 그 안에 Client `<AdStatsPage>` (SWR + Supabase browser client 직접 쿼리). 컴포넌트 8개로 분리. Recharts + shadcn dialog.

**Tech Stack:** Next.js 16, React 19, TypeScript strict, Tailwind v4, shadcn base-nova, SWR 2.x, Recharts, Supabase JS 2.x.

**Spec:** `docs/superpowers/specs/2026-06-30-plan8-ad-analytics-design.md`

**참조 코드** (implementer가 read):
- `c:\Users\Jangkwon\Desktop\order-manager\src\App.js` 라인 1955~ (옛 광고 페이지 — KPI/일별/광고영역/캠페인/키워드 테이블 + 정렬/필터 패턴)
- `c:\Users\Jangkwon\Desktop\order-manager\src\components\TrendChartModal.js` (Recharts LineChart + metric 탭 + 평균/최대/최소/변화율 카드 패턴)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\app\(dashboard)\brands\[brandId]\page.tsx` (Server Component + createServerClient 패턴, Card 사용)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\lib\supabase\client.ts` (browser client)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\components\ui\card.tsx` (shadcn Card 사용 패턴)

## Global Constraints

- **레포 위치**: `C:\Users\Jangkwon\Desktop\order-manager-saas`
- **Next.js**: 16.2.9 (App Router, async cookies). `createServerClient()`는 async — `await createServerClient()`.
- **TypeScript**: strict
- **스타일**: shadcn base-nova + Tailwind v4 (oklch 컬러)
- **컴포넌트 네이밍**: kebab-case 파일명 (예: `ad-kpi-cards.tsx`), PascalCase export
- **import 'server-only'**: 안 씀 (브라우저 클라이언트라 server only 표시 금지)
- **'use client' directive**: 인터랙티브/SWR/state 사용 컴포넌트에만
- **shadcn 컴포넌트 추가**: `npx shadcn@4.12.0 add <name> --yes`
- **데이터 fetch 위치**: 모든 ad_stats 쿼리는 client component에서 `lib/queries/ad-stats.ts` 함수 호출
- **기본 날짜 범위**: D-7 ~ D-1 (KST 기준)
- **Preset 5종**: 7일 / 30일 / 당월 / 전월 / custom
- **응답 매핑** (Plan 7 sync에서 저장): impCnt→impressions, clkCnt→clicks, salesAmt→cost, ccnt→conversions, convAmt→conversion_revenue
- **CAMPAIGN_TYPE_LABEL**: `WEB_SITE`→파워링크, `SHOPPING`→쇼핑검색, `POWER_CONTENTS`→파워컨텐츠, `BRAND_SEARCH`→브랜드검색, `BRAND_SEARCH_ADS`→브랜드검색ADS, `PLACE`→플레이스. 그 외 raw 값 그대로.
- **CTR/CPC 계산**: 클라이언트에서 derivation (CTR = clicks/impressions × 100, CPC = cost/clicks, ROAS = conversion_revenue/cost × 100). 0 division 방어.
- **자동 테스트 무** — `npm run build` + 사용자 수동 검증
- **모바일**: Tailwind breakpoint `md:` 이상 데스크탑, 미만 모바일

## File Structure (Plan 8 완료 시점)

```
order-manager-saas/
├── package.json                              # ★ recharts + 의존성 추가
├── app/(dashboard)/brands/[brandId]/
│   ├── page.tsx                              # ★ "광고 분석" Card 추가 (Task 9)
│   └── ad-stats/page.tsx                     # ★ 신규 — Server Component shell (Task 3)
├── components/
│   ├── ui/dialog.tsx                         # ★ 신규 — shadcn dialog (Task 1)
│   └── ad-stats/                             # ★ 신규 디렉토리
│       ├── ad-stats-page.tsx                 # Task 4의 main container (state, SWR keys, layout)
│       ├── date-range-filter.tsx             # Task 4
│       ├── ad-kpi-cards.tsx                  # Task 4
│       ├── daily-table.tsx                   # Task 5
│       ├── campaign-type-table.tsx           # Task 5
│       ├── campaign-table.tsx                # Task 6
│       ├── keyword-table.tsx                 # Task 7
│       └── trend-chart-modal.tsx             # Task 8
└── lib/queries/ad-stats.ts                   # ★ 신규 — Task 2
```

---

### Task 1: 의존성 설치 (recharts + shadcn dialog)

**Files:**
- Modify: `package.json` (+ `package-lock.json`)
- Create: `components/ui/dialog.tsx` (shadcn 자동 생성)

**Interfaces:**
- Produces: `recharts` import 가능, `@/components/ui/dialog`의 `Dialog`/`DialogContent`/`DialogHeader`/`DialogTitle`/`DialogClose` 사용 가능

- [ ] **Step 1: recharts 설치**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npm install recharts
```

기대: `package.json` dependencies에 `recharts: "^2.x"` 추가.

- [ ] **Step 2: shadcn dialog 컴포넌트 추가**

```powershell
npx shadcn@4.12.0 add dialog --yes
```

기대: `components/ui/dialog.tsx` 생성. `@radix-ui/react-dialog` 의존성 자동 추가.

- [ ] **Step 3: Vercel 빌드 확인**

```powershell
npm run build
```

기대: 빌드 성공 (recharts/dialog import는 안 했지만 설치만 확인).

- [ ] **Step 4: 커밋 + push**

```powershell
git add package.json package-lock.json components/ui/dialog.tsx
git commit -m "feat(ad-stats): recharts + shadcn dialog 설치 (Plan 8 의존성)"
git push
```

---

### Task 2: `lib/queries/ad-stats.ts` 쿼리 헬퍼

**Files:**
- Create: `lib/queries/ad-stats.ts`

**Interfaces:**
- Consumes: Supabase types from `@supabase/supabase-js`
- Produces:
  - `DateRange = { from: string; to: string }` (YYYY-MM-DD)
  - `Kpis`, `DailyRow`, `ByTypeRow`, `CampaignRow`, `KeywordRow`, `TrendPoint` 타입
  - 함수 6개:
    - `getKpis(supabase, brandId, range): Promise<Kpis>`
    - `getDaily(supabase, brandId, range): Promise<DailyRow[]>` — date ASC
    - `getByType(supabase, brandId, range): Promise<ByTypeRow[]>` — cost DESC
    - `getCampaigns(supabase, brandId, range): Promise<CampaignRow[]>` — cost DESC
    - `getKeywords(supabase, brandId, range): Promise<KeywordRow[]>` — cost DESC
    - `getTrendByUnitId(supabase, unitId, range): Promise<TrendPoint[]>` — date ASC

- [ ] **Step 1: 신규 파일 작성**

`lib/queries/ad-stats.ts`:

```typescript
import type { SupabaseClient } from '@supabase/supabase-js'

export type DateRange = { from: string; to: string }

export type Kpis = {
  cost: number
  impressions: number
  clicks: number
  conversions: number
  conversion_revenue: number
}

export type DailyRow = Kpis & { date: string }
export type ByTypeRow = Kpis & { type: string }
export type CampaignRow = Kpis & {
  ad_unit_id: string
  campaign_id: string
  campaign_name: string
  campaign_type: string
}
export type KeywordRow = Kpis & {
  ad_unit_id: string
  keyword_id: string
  keyword_name: string
  campaign_id: string
  campaign_name: string
  ad_group_name: string
}
export type TrendPoint = Kpis & { date: string }

const emptyKpis: Kpis = { cost: 0, impressions: 0, clicks: 0, conversions: 0, conversion_revenue: 0 }

function addKpis(a: Kpis, b: Kpis): Kpis {
  return {
    cost: a.cost + b.cost,
    impressions: a.impressions + b.impressions,
    clicks: a.clicks + b.clicks,
    conversions: a.conversions + b.conversions,
    conversion_revenue: a.conversion_revenue + b.conversion_revenue,
  }
}

type RawStatsRow = {
  date: string
  impressions: number
  clicks: number
  cost: number | string
  conversions: number
  conversion_revenue: number | string
  ad_units: {
    id: string
    external_id: string
    external_name: string
    level: 'campaign' | 'keyword' | 'ad_group'
    parent_id: string | null
    metadata: Record<string, unknown> | null
  } | null
}

async function fetchAllRows(
  supabase: SupabaseClient,
  brandId: string,
  range: DateRange
): Promise<RawStatsRow[]> {
  const { data, error } = await supabase
    .from('ad_stats')
    .select(`
      date, impressions, clicks, cost, conversions, conversion_revenue,
      ad_units!inner ( id, external_id, external_name, level, parent_id, metadata )
    `)
    .eq('brand_id', brandId)
    .gte('date', range.from)
    .lte('date', range.to)
  if (error) throw new Error(`ad_stats 조회 실패: ${error.message}`)
  return (data ?? []) as unknown as RawStatsRow[]
}

function toNum(v: number | string | null | undefined): number {
  if (typeof v === 'number') return v
  if (typeof v === 'string') return Number(v) || 0
  return 0
}

function rowToKpis(r: RawStatsRow): Kpis {
  return {
    cost: toNum(r.cost),
    impressions: toNum(r.impressions),
    clicks: toNum(r.clicks),
    conversions: toNum(r.conversions),
    conversion_revenue: toNum(r.conversion_revenue),
  }
}

export async function getKpis(
  supabase: SupabaseClient,
  brandId: string,
  range: DateRange
): Promise<Kpis> {
  const rows = await fetchAllRows(supabase, brandId, range)
  // campaign 행만 합산 (keyword 행은 campaign 안에 포함되므로 중복 방지)
  return rows
    .filter((r) => r.ad_units?.level === 'campaign')
    .reduce((acc, r) => addKpis(acc, rowToKpis(r)), emptyKpis)
}

export async function getDaily(
  supabase: SupabaseClient,
  brandId: string,
  range: DateRange
): Promise<DailyRow[]> {
  const rows = await fetchAllRows(supabase, brandId, range)
  const byDate = new Map<string, Kpis>()
  for (const r of rows) {
    if (r.ad_units?.level !== 'campaign') continue
    const cur = byDate.get(r.date) ?? emptyKpis
    byDate.set(r.date, addKpis(cur, rowToKpis(r)))
  }
  return Array.from(byDate.entries())
    .map(([date, k]) => ({ date, ...k }))
    .sort((a, b) => a.date.localeCompare(b.date))
}

export async function getByType(
  supabase: SupabaseClient,
  brandId: string,
  range: DateRange
): Promise<ByTypeRow[]> {
  const rows = await fetchAllRows(supabase, brandId, range)
  const byType = new Map<string, Kpis>()
  for (const r of rows) {
    if (r.ad_units?.level !== 'campaign') continue
    const type = String((r.ad_units?.metadata as { type?: string })?.type ?? 'unknown')
    const cur = byType.get(type) ?? emptyKpis
    byType.set(type, addKpis(cur, rowToKpis(r)))
  }
  return Array.from(byType.entries())
    .map(([type, k]) => ({ type, ...k }))
    .sort((a, b) => b.cost - a.cost)
}

export async function getCampaigns(
  supabase: SupabaseClient,
  brandId: string,
  range: DateRange
): Promise<CampaignRow[]> {
  const rows = await fetchAllRows(supabase, brandId, range)
  const byUnit = new Map<string, { meta: RawStatsRow; kpi: Kpis }>()
  for (const r of rows) {
    if (r.ad_units?.level !== 'campaign') continue
    const id = r.ad_units.id
    const cur = byUnit.get(id) ?? { meta: r, kpi: emptyKpis }
    byUnit.set(id, { meta: r, kpi: addKpis(cur.kpi, rowToKpis(r)) })
  }
  return Array.from(byUnit.entries())
    .map(([ad_unit_id, { meta, kpi }]) => ({
      ad_unit_id,
      campaign_id: meta.ad_units!.external_id,
      campaign_name: meta.ad_units!.external_name,
      campaign_type: String((meta.ad_units!.metadata as { type?: string })?.type ?? 'unknown'),
      ...kpi,
    }))
    .sort((a, b) => b.cost - a.cost)
}

export async function getKeywords(
  supabase: SupabaseClient,
  brandId: string,
  range: DateRange
): Promise<KeywordRow[]> {
  const rows = await fetchAllRows(supabase, brandId, range)
  // 캠페인 id→name 매핑 빌드 (parent_id로 lookup)
  const campaignsById = new Map<string, { external_id: string; external_name: string }>()
  for (const r of rows) {
    if (r.ad_units?.level === 'campaign') {
      campaignsById.set(r.ad_units.id, {
        external_id: r.ad_units.external_id,
        external_name: r.ad_units.external_name,
      })
    }
  }
  const byUnit = new Map<string, { meta: RawStatsRow; kpi: Kpis }>()
  for (const r of rows) {
    if (r.ad_units?.level !== 'keyword') continue
    const id = r.ad_units.id
    const cur = byUnit.get(id) ?? { meta: r, kpi: emptyKpis }
    byUnit.set(id, { meta: r, kpi: addKpis(cur.kpi, rowToKpis(r)) })
  }
  return Array.from(byUnit.entries())
    .map(([ad_unit_id, { meta, kpi }]) => {
      const parentDb = meta.ad_units!.parent_id
      const parent = parentDb ? campaignsById.get(parentDb) : undefined
      const m = (meta.ad_units!.metadata ?? {}) as { ad_group_id?: string; ad_group_name?: string }
      return {
        ad_unit_id,
        keyword_id: meta.ad_units!.external_id,
        keyword_name: meta.ad_units!.external_name,
        campaign_id: parent?.external_id ?? '',
        campaign_name: parent?.external_name ?? '',
        ad_group_name: m.ad_group_name ?? '',
        ...kpi,
      }
    })
    .sort((a, b) => b.cost - a.cost)
}

export async function getTrendByUnitId(
  supabase: SupabaseClient,
  unitId: string,
  range: DateRange
): Promise<TrendPoint[]> {
  const { data, error } = await supabase
    .from('ad_stats')
    .select('date, impressions, clicks, cost, conversions, conversion_revenue')
    .eq('ad_unit_id', unitId)
    .gte('date', range.from)
    .lte('date', range.to)
    .order('date', { ascending: true })
  if (error) throw new Error(`trend 조회 실패: ${error.message}`)
  return (data ?? []).map((r) => ({
    date: r.date as string,
    cost: toNum(r.cost),
    impressions: toNum(r.impressions),
    clicks: toNum(r.clicks),
    conversions: toNum(r.conversions),
    conversion_revenue: toNum(r.conversion_revenue),
  }))
}
```

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

기대: 타입 에러 없음.

- [ ] **Step 3: 커밋 + push**

```powershell
git add lib/queries/ad-stats.ts
git commit -m "feat(ad-stats): lib/queries/ad-stats.ts 쿼리 헬퍼 6종 (KPI/일별/광고영역/캠페인/키워드/트렌드)"
git push
```

---

### Task 3: 라우트 entry `app/(dashboard)/brands/[brandId]/ad-stats/page.tsx`

**Files:**
- Create: `app/(dashboard)/brands/[brandId]/ad-stats/page.tsx`

**Interfaces:**
- Consumes: `createServerClient` (lib/supabase/server.ts), `AdStatsPage` (Task 4)
- Produces: `/brands/[brandId]/ad-stats` 라우트가 Server Component shell + Client `<AdStatsPage>` 마운트

- [ ] **Step 1: 신규 파일 작성**

`app/(dashboard)/brands/[brandId]/ad-stats/page.tsx`:

```typescript
import { notFound } from 'next/navigation'
import { createServerClient } from '@/lib/supabase/server'
import { AdStatsPage } from '@/components/ad-stats/ad-stats-page'

export default async function Page({
  params,
}: {
  params: Promise<{ brandId: string }>
}) {
  const { brandId } = await params
  const supabase = await createServerClient()

  const { data: brand } = await supabase
    .from('brands')
    .select('id, name')
    .eq('id', brandId)
    .single()

  if (!brand) notFound()

  const { count } = await supabase
    .from('brand_credentials')
    .select('id', { count: 'exact', head: true })
    .eq('brand_id', brandId)
    .eq('channel', 'naver_ad')
    .eq('status', 'active')

  return <AdStatsPage brand={brand} hasCredential={(count ?? 0) > 0} />
}
```

- [ ] **Step 2: stub `AdStatsPage` 임시 생성 (Task 4가 채울 자리)**

`components/ad-stats/ad-stats-page.tsx` 임시 stub:

```typescript
'use client'

export function AdStatsPage({
  brand,
  hasCredential,
}: {
  brand: { id: string; name: string }
  hasCredential: boolean
}) {
  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold">{brand.name} — 광고 분석</h1>
      <p className="mt-2 text-sm text-muted-foreground">
        hasCredential: {String(hasCredential)} (Task 4에서 본격 구현)
      </p>
    </div>
  )
}
```

- [ ] **Step 3: 빌드 + 브라우저 확인**

```powershell
npm run build
```

기대: 빌드 성공. `/brands/{id}/ad-stats` 진입 시 brand name + hasCredential 표시.

- [ ] **Step 4: 커밋 + push**

```powershell
git add app/\(dashboard\)/brands/\[brandId\]/ad-stats/page.tsx components/ad-stats/ad-stats-page.tsx
git commit -m "feat(ad-stats): /brands/[brandId]/ad-stats 라우트 entry + AdStatsPage stub"
git push
```

---

### Task 4: AdStatsPage 본체 + DateRangeFilter + AdKpiCards

**Files:**
- Modify: `components/ad-stats/ad-stats-page.tsx`
- Create: `components/ad-stats/date-range-filter.tsx`
- Create: `components/ad-stats/ad-kpi-cards.tsx`

**Interfaces:**
- Consumes: `getKpis` (Task 2), `createBrowserClient` (lib/supabase/client.ts), `Kpis`, `DateRange` types
- Produces:
  - `<DateRangeFilter value={range} onChange={setRange} />` 컴포넌트
  - `<AdKpiCards data={kpis} isLoading={loading} />` 컴포넌트
  - `<AdStatsPage>` 본체: state(range, trendUnit) + SWR for kpis + 5 child 컴포넌트 (Task 5/6/7/8이 채움)
  - SWR 키 패턴: `[name, brandId, range.from, range.to]` 배열

- [ ] **Step 1: `date-range-filter.tsx` 작성**

```typescript
'use client'
import { Button } from '@/components/ui/button'
import type { DateRange } from '@/lib/queries/ad-stats'

const PRESETS = ['7일', '30일', '당월', '전월', '직접'] as const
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
  if (p === '7일') return { from: ymd(new Date(yesterday.getTime() - 6 * 86400000)), to: ymd(yesterday) }
  if (p === '30일') return { from: ymd(new Date(yesterday.getTime() - 29 * 86400000)), to: ymd(yesterday) }
  if (p === '당월') return { from: ymd(new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1))), to: ymd(yesterday) }
  if (p === '전월') {
    const firstOfThisMonth = new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1))
    const lastOfPrev = new Date(firstOfThisMonth.getTime() - 86400000)
    const firstOfPrev = new Date(Date.UTC(lastOfPrev.getUTCFullYear(), lastOfPrev.getUTCMonth(), 1))
    return { from: ymd(firstOfPrev), to: ymd(lastOfPrev) }
  }
  return { from: ymd(yesterday), to: ymd(yesterday) }
}

export function DateRangeFilter({
  value,
  onChange,
}: {
  value: DateRange
  onChange: (r: DateRange) => void
}) {
  return (
    <div className="flex flex-wrap items-center gap-2">
      {(['7일', '30일', '당월', '전월'] as Preset[]).map((p) => (
        <Button key={p} variant="outline" size="sm" onClick={() => onChange(presetRange(p))}>
          {p}
        </Button>
      ))}
      <input
        type="date"
        className="rounded-md border border-input bg-background px-3 py-1 text-sm"
        value={value.from}
        onChange={(e) => onChange({ ...value, from: e.target.value })}
      />
      <span className="text-sm text-muted-foreground">~</span>
      <input
        type="date"
        className="rounded-md border border-input bg-background px-3 py-1 text-sm"
        value={value.to}
        onChange={(e) => onChange({ ...value, to: e.target.value })}
      />
    </div>
  )
}

export function defaultRange(): DateRange {
  return presetRange('7일')
}
```

- [ ] **Step 2: `ad-kpi-cards.tsx` 작성**

```typescript
'use client'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { Kpis } from '@/lib/queries/ad-stats'

const CARDS: { key: keyof Kpis | 'ctr'; label: string; color: string; format: (k: Kpis) => string }[] = [
  { key: 'cost', label: '광고비', color: 'text-red-500', format: (k) => `₩${k.cost.toLocaleString('ko-KR')}` },
  { key: 'impressions', label: '노출수', color: 'text-blue-500', format: (k) => k.impressions.toLocaleString('ko-KR') },
  { key: 'clicks', label: '클릭수', color: 'text-green-500', format: (k) => k.clicks.toLocaleString('ko-KR') },
  {
    key: 'ctr',
    label: 'CTR',
    color: 'text-purple-500',
    format: (k) => (k.impressions === 0 ? '—' : `${((k.clicks / k.impressions) * 100).toFixed(2)}%`),
  },
]

export function AdKpiCards({ data, isLoading }: { data: Kpis | undefined; isLoading: boolean }) {
  return (
    <div className="grid grid-cols-2 gap-4 md:grid-cols-4">
      {CARDS.map((c) => (
        <Card key={c.label}>
          <CardHeader className="pb-2">
            <CardTitle className="text-sm font-medium text-muted-foreground">{c.label}</CardTitle>
          </CardHeader>
          <CardContent>
            <div className={`text-2xl font-bold ${c.color}`}>
              {isLoading || !data ? '—' : c.format(data)}
            </div>
          </CardContent>
        </Card>
      ))}
    </div>
  )
}
```

- [ ] **Step 3: `ad-stats-page.tsx` 본체 교체 (stub → 본체)**

기존 stub 코드 전체를 다음으로 교체:

```typescript
'use client'
import { useState } from 'react'
import useSWR from 'swr'
import { createBrowserClient } from '@/lib/supabase/client'
import {
  getKpis,
  type DateRange,
} from '@/lib/queries/ad-stats'
import { DateRangeFilter, defaultRange } from './date-range-filter'
import { AdKpiCards } from './ad-kpi-cards'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import Link from 'next/link'
import { Button } from '@/components/ui/button'

type TrendUnit = { id: string; name: string }

export function AdStatsPage({
  brand,
  hasCredential,
}: {
  brand: { id: string; name: string }
  hasCredential: boolean
}) {
  const [range, setRange] = useState<DateRange>(defaultRange)
  const [, setTrendUnit] = useState<TrendUnit | null>(null) // Task 8에서 사용
  const supabase = createBrowserClient()

  const kpis = useSWR(
    hasCredential ? ['kpis', brand.id, range.from, range.to] : null,
    () => getKpis(supabase, brand.id, range)
  )

  if (!hasCredential) {
    return (
      <div className="space-y-6 p-6">
        <h1 className="text-2xl font-bold">{brand.name} — 광고 분석</h1>
        <Card>
          <CardHeader>
            <CardTitle>광고 자격증명 미등록</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            <p className="text-sm text-muted-foreground">
              이 브랜드에 네이버광고 자격증명이 등록되어 있지 않습니다. 매체 연동 페이지에서 등록 후 다시 이용해 주세요.
            </p>
            <Button asChild>
              <Link href={`/brands/${brand.id}/settings/connections`}>매체 연동으로 이동</Link>
            </Button>
          </CardContent>
        </Card>
      </div>
    )
  }

  return (
    <div className="space-y-6 p-6">
      <div className="flex flex-wrap items-end justify-between gap-4">
        <h1 className="text-2xl font-bold">{brand.name} — 광고 분석</h1>
        <DateRangeFilter value={range} onChange={setRange} />
      </div>

      <AdKpiCards data={kpis.data} isLoading={kpis.isLoading} />

      {/* Task 5/6/7 가 채움: DailyTable, CampaignTypeTable, CampaignTable, KeywordTable */}
      {/* Task 8: TrendChartModal */}

      <Card>
        <CardContent className="p-4 text-sm text-muted-foreground">
          이후 일별 / 광고영역 / 캠페인 / 키워드 테이블 + 트렌드 모달 (Task 5~8)
        </CardContent>
      </Card>
    </div>
  )
}
```

- [ ] **Step 4: 빌드 + 브라우저 확인**

```powershell
npm run build
```

기대: 빌드 성공. `/brands/{id}/ad-stats` 진입 시 KPI 4 카드 (광고비/노출/클릭/CTR) + 날짜 필터 표시.

- [ ] **Step 5: 커밋 + push**

```powershell
git add components/ad-stats/
git commit -m "feat(ad-stats): AdStatsPage 본체 + DateRangeFilter + AdKpiCards (KPI 4종)"
git push
```

---

### Task 5: DailyTable + CampaignTypeTable

**Files:**
- Create: `components/ad-stats/daily-table.tsx`
- Create: `components/ad-stats/campaign-type-table.tsx`
- Modify: `components/ad-stats/ad-stats-page.tsx` (테이블 2개 마운트)

**Interfaces:**
- Consumes: `getDaily`, `getByType` (Task 2), `DailyRow`, `ByTypeRow` types
- Produces:
  - `<DailyTable data={daily} isLoading={...} />`
  - `<CampaignTypeTable data={byType} isLoading={...} />`
  - AdStatsPage에 2개 컴포넌트 마운트

- [ ] **Step 1: `daily-table.tsx` 작성**

```typescript
'use client'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { DailyRow } from '@/lib/queries/ad-stats'

function fmt(n: number): string {
  return n.toLocaleString('ko-KR')
}

function ctr(r: DailyRow): string {
  return r.impressions === 0 ? '—' : `${((r.clicks / r.impressions) * 100).toFixed(2)}%`
}

function cpc(r: DailyRow): string {
  return r.clicks === 0 ? '—' : `₩${Math.round(r.cost / r.clicks).toLocaleString('ko-KR')}`
}

export function DailyTable({ data, isLoading }: { data: DailyRow[]; isLoading: boolean }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>📅 일별 광고 성과</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">날짜</th>
                <th className="py-2 pr-4 text-right">광고비</th>
                <th className="py-2 pr-4 text-right">노출</th>
                <th className="py-2 pr-4 text-right">클릭</th>
                <th className="py-2 pr-4 text-right">CTR</th>
                <th className="py-2 pr-4 text-right">CPC</th>
                <th className="py-2 pr-4 text-right">전환매출</th>
              </tr>
            </thead>
            <tbody>
              {isLoading && (
                <tr>
                  <td colSpan={7} className="py-4 text-center text-muted-foreground">
                    로딩 중...
                  </td>
                </tr>
              )}
              {!isLoading && data.length === 0 && (
                <tr>
                  <td colSpan={7} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {data.map((r) => (
                <tr key={r.date} className="border-b">
                  <td className="py-2 pr-4">{r.date}</td>
                  <td className="py-2 pr-4 text-right">₩{fmt(r.cost)}</td>
                  <td className="py-2 pr-4 text-right">{fmt(r.impressions)}</td>
                  <td className="py-2 pr-4 text-right">{fmt(r.clicks)}</td>
                  <td className="py-2 pr-4 text-right">{ctr(r)}</td>
                  <td className="py-2 pr-4 text-right">{cpc(r)}</td>
                  <td className="py-2 pr-4 text-right">₩{fmt(r.conversion_revenue)}</td>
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

- [ ] **Step 2: `campaign-type-table.tsx` 작성**

```typescript
'use client'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { ByTypeRow } from '@/lib/queries/ad-stats'

const TYPE_LABEL: Record<string, string> = {
  WEB_SITE: '파워링크',
  SHOPPING: '쇼핑검색',
  POWER_CONTENTS: '파워컨텐츠',
  BRAND_SEARCH: '브랜드검색',
  BRAND_SEARCH_ADS: '브랜드검색ADS',
  PLACE: '플레이스',
  unknown: '미분류',
}

function fmt(n: number): string {
  return n.toLocaleString('ko-KR')
}

function roas(r: ByTypeRow): string {
  return r.cost === 0 ? '—' : `${((r.conversion_revenue / r.cost) * 100).toFixed(0)}%`
}

function ctr(r: ByTypeRow): string {
  return r.impressions === 0 ? '—' : `${((r.clicks / r.impressions) * 100).toFixed(2)}%`
}

function cpc(r: ByTypeRow): string {
  return r.clicks === 0 ? '—' : `₩${Math.round(r.cost / r.clicks).toLocaleString('ko-KR')}`
}

export function CampaignTypeTable({ data, isLoading }: { data: ByTypeRow[]; isLoading: boolean }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>📊 광고영역별 광고 성과</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">광고영역</th>
                <th className="py-2 pr-4 text-right">광고비</th>
                <th className="py-2 pr-4 text-right">노출</th>
                <th className="py-2 pr-4 text-right">클릭</th>
                <th className="py-2 pr-4 text-right">CTR</th>
                <th className="py-2 pr-4 text-right">CPC</th>
                <th className="py-2 pr-4 text-right">전환수</th>
                <th className="py-2 pr-4 text-right">전환매출</th>
                <th className="py-2 pr-4 text-right">ROAS</th>
              </tr>
            </thead>
            <tbody>
              {isLoading && (
                <tr>
                  <td colSpan={9} className="py-4 text-center text-muted-foreground">로딩 중...</td>
                </tr>
              )}
              {!isLoading && data.length === 0 && (
                <tr>
                  <td colSpan={9} className="py-4 text-center text-muted-foreground">데이터 없음</td>
                </tr>
              )}
              {data.map((r) => (
                <tr key={r.type} className="border-b">
                  <td className="py-2 pr-4">{TYPE_LABEL[r.type] ?? r.type}</td>
                  <td className="py-2 pr-4 text-right">₩{fmt(r.cost)}</td>
                  <td className="py-2 pr-4 text-right">{fmt(r.impressions)}</td>
                  <td className="py-2 pr-4 text-right">{fmt(r.clicks)}</td>
                  <td className="py-2 pr-4 text-right">{ctr(r)}</td>
                  <td className="py-2 pr-4 text-right">{cpc(r)}</td>
                  <td className="py-2 pr-4 text-right">{fmt(r.conversions)}</td>
                  <td className="py-2 pr-4 text-right">₩{fmt(r.conversion_revenue)}</td>
                  <td className="py-2 pr-4 text-right">{roas(r)}</td>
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

- [ ] **Step 3: `ad-stats-page.tsx`에 2개 컴포넌트 마운트 + SWR**

`ad-stats-page.tsx`에서 다음 변경:

추가 import:
```typescript
import { getDaily, getByType } from '@/lib/queries/ad-stats'
import { DailyTable } from './daily-table'
import { CampaignTypeTable } from './campaign-type-table'
```

`kpis` SWR 다음 라인에 추가:
```typescript
  const daily = useSWR(
    hasCredential ? ['daily', brand.id, range.from, range.to] : null,
    () => getDaily(supabase, brand.id, range)
  )
  const byType = useSWR(
    hasCredential ? ['byType', brand.id, range.from, range.to] : null,
    () => getByType(supabase, brand.id, range)
  )
```

JSX에서 placeholder Card를 다음으로 교체:
```typescript
      <DailyTable data={daily.data ?? []} isLoading={daily.isLoading} />
      <CampaignTypeTable data={byType.data ?? []} isLoading={byType.isLoading} />

      {/* Task 6/7 가 채움: CampaignTable, KeywordTable */}
      {/* Task 8: TrendChartModal */}

      <Card>
        <CardContent className="p-4 text-sm text-muted-foreground">
          이후 캠페인 / 키워드 테이블 + 트렌드 모달 (Task 6~8)
        </CardContent>
      </Card>
```

- [ ] **Step 4: 빌드**

```powershell
npm run build
```

기대: 빌드 성공.

- [ ] **Step 5: 커밋 + push**

```powershell
git add components/ad-stats/
git commit -m "feat(ad-stats): DailyTable + CampaignTypeTable (일별/광고영역별 성과)"
git push
```

---

### Task 6: CampaignTable (검색 + 정렬 + 행클릭)

**Files:**
- Create: `components/ad-stats/campaign-table.tsx`
- Modify: `components/ad-stats/ad-stats-page.tsx`

**Interfaces:**
- Consumes: `getCampaigns`, `CampaignRow` (Task 2)
- Produces:
  - `<CampaignTable data={campaigns} isLoading={...} onRowClick={(unit) => void} />`
  - `onRowClick`은 `{ id: string; name: string }` 인자
  - AdStatsPage에서 `setTrendUnit`을 onRowClick에 전달

- [ ] **Step 1: `campaign-table.tsx` 작성**

```typescript
'use client'
import { useMemo, useState } from 'react'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { CampaignRow } from '@/lib/queries/ad-stats'

const TYPE_LABEL: Record<string, string> = {
  WEB_SITE: '파워링크',
  SHOPPING: '쇼핑검색',
  POWER_CONTENTS: '파워컨텐츠',
  BRAND_SEARCH: '브랜드검색',
  BRAND_SEARCH_ADS: '브랜드검색ADS',
  PLACE: '플레이스',
  unknown: '미분류',
}

type SortKey = 'cost' | 'impressions' | 'clicks' | 'ctr' | 'cpc' | 'conversions' | 'conversion_revenue' | 'roas'

function fmt(n: number): string {
  return n.toLocaleString('ko-KR')
}

function derived(r: CampaignRow): Record<SortKey, number> {
  return {
    cost: r.cost,
    impressions: r.impressions,
    clicks: r.clicks,
    ctr: r.impressions === 0 ? 0 : (r.clicks / r.impressions) * 100,
    cpc: r.clicks === 0 ? 0 : r.cost / r.clicks,
    conversions: r.conversions,
    conversion_revenue: r.conversion_revenue,
    roas: r.cost === 0 ? 0 : (r.conversion_revenue / r.cost) * 100,
  }
}

export function CampaignTable({
  data,
  isLoading,
  onRowClick,
}: {
  data: CampaignRow[]
  isLoading: boolean
  onRowClick: (unit: { id: string; name: string }) => void
}) {
  const [query, setQuery] = useState('')
  const [typeFilter, setTypeFilter] = useState<string>('all')
  const [sort, setSort] = useState<{ key: SortKey; dir: 'asc' | 'desc' }>({ key: 'cost', dir: 'desc' })

  const allTypes = useMemo(() => {
    const s = new Set<string>()
    for (const r of data) s.add(r.campaign_type)
    return Array.from(s).sort()
  }, [data])

  const filtered = useMemo(() => {
    const q = query.toLowerCase()
    return data.filter(
      (r) =>
        (typeFilter === 'all' || r.campaign_type === typeFilter) &&
        (q === '' || r.campaign_name.toLowerCase().includes(q))
    )
  }, [data, query, typeFilter])

  const sorted = useMemo(() => {
    const dArr = filtered.slice()
    dArr.sort((a, b) => {
      const av = derived(a)[sort.key]
      const bv = derived(b)[sort.key]
      return sort.dir === 'asc' ? av - bv : bv - av
    })
    return dArr
  }, [filtered, sort])

  function toggleSort(k: SortKey) {
    setSort((s) => (s.key === k ? { key: k, dir: s.dir === 'asc' ? 'desc' : 'asc' } : { key: k, dir: 'desc' }))
  }

  function header(label: string, k: SortKey) {
    const arrow = sort.key === k ? (sort.dir === 'asc' ? ' ▲' : ' ▼') : ''
    return (
      <th
        className="cursor-pointer py-2 pr-4 text-right hover:underline"
        onClick={() => toggleSort(k)}
      >
        {label}
        {arrow}
      </th>
    )
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>📣 캠페인별 광고 성과</CardTitle>
      </CardHeader>
      <CardContent className="space-y-3">
        <div className="flex flex-wrap items-center gap-2">
          <select
            className="rounded-md border border-input bg-background px-3 py-1 text-sm"
            value={typeFilter}
            onChange={(e) => setTypeFilter(e.target.value)}
          >
            <option value="all">광고영역 전체</option>
            {allTypes.map((t) => (
              <option key={t} value={t}>
                {TYPE_LABEL[t] ?? t}
              </option>
            ))}
          </select>
          <input
            type="search"
            placeholder="캠페인 검색"
            className="rounded-md border border-input bg-background px-3 py-1 text-sm"
            value={query}
            onChange={(e) => setQuery(e.target.value)}
          />
        </div>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">캠페인</th>
                <th className="py-2 pr-4">광고영역</th>
                {header('광고비', 'cost')}
                {header('노출', 'impressions')}
                {header('클릭', 'clicks')}
                {header('CTR', 'ctr')}
                {header('CPC', 'cpc')}
                {header('전환수', 'conversions')}
                {header('전환매출', 'conversion_revenue')}
                {header('ROAS', 'roas')}
              </tr>
            </thead>
            <tbody>
              {isLoading && (
                <tr>
                  <td colSpan={10} className="py-4 text-center text-muted-foreground">
                    로딩 중...
                  </td>
                </tr>
              )}
              {!isLoading && sorted.length === 0 && (
                <tr>
                  <td colSpan={10} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {sorted.map((r) => {
                const d = derived(r)
                return (
                  <tr
                    key={r.ad_unit_id}
                    className="cursor-pointer border-b hover:bg-muted/40"
                    onClick={() => onRowClick({ id: r.ad_unit_id, name: r.campaign_name })}
                  >
                    <td className="py-2 pr-4 font-medium">{r.campaign_name}</td>
                    <td className="py-2 pr-4">{TYPE_LABEL[r.campaign_type] ?? r.campaign_type}</td>
                    <td className="py-2 pr-4 text-right">₩{fmt(r.cost)}</td>
                    <td className="py-2 pr-4 text-right">{fmt(r.impressions)}</td>
                    <td className="py-2 pr-4 text-right">{fmt(r.clicks)}</td>
                    <td className="py-2 pr-4 text-right">{d.ctr === 0 && r.impressions === 0 ? '—' : `${d.ctr.toFixed(2)}%`}</td>
                    <td className="py-2 pr-4 text-right">{d.cpc === 0 && r.clicks === 0 ? '—' : `₩${Math.round(d.cpc).toLocaleString('ko-KR')}`}</td>
                    <td className="py-2 pr-4 text-right">{fmt(r.conversions)}</td>
                    <td className="py-2 pr-4 text-right">₩{fmt(r.conversion_revenue)}</td>
                    <td className="py-2 pr-4 text-right">{d.roas === 0 && r.cost === 0 ? '—' : `${d.roas.toFixed(0)}%`}</td>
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

- [ ] **Step 2: `ad-stats-page.tsx`에 마운트 + SWR**

추가 import:
```typescript
import { getCampaigns, type CampaignRow } from '@/lib/queries/ad-stats'
import { CampaignTable } from './campaign-table'
```

기존 SWR 다음에:
```typescript
  const campaigns = useSWR(
    hasCredential ? ['campaigns', brand.id, range.from, range.to] : null,
    () => getCampaigns(supabase, brand.id, range)
  )
```

JSX placeholder 자리에:
```typescript
      <CampaignTable
        data={campaigns.data ?? []}
        isLoading={campaigns.isLoading}
        onRowClick={(u) => setTrendUnit(u)}
      />
```

> trendUnit setter는 Task 4의 useState. 이번 step에서 활성화.

`useState`에서 setter 사용 표시:
```typescript
  const [trendUnit, setTrendUnit] = useState<TrendUnit | null>(null)
```

`,` 콤마 사용 X 변경. 변수명 그대로.

- [ ] **Step 3: 빌드**

```powershell
npm run build
```

- [ ] **Step 4: 커밋 + push**

```powershell
git add components/ad-stats/
git commit -m "feat(ad-stats): CampaignTable (검색 + 광고영역 필터 + 정렬 + 행클릭 콜백)"
git push
```

---

### Task 7: KeywordTable (검색 + 캠페인 필터 + 행클릭)

**Files:**
- Create: `components/ad-stats/keyword-table.tsx`
- Modify: `components/ad-stats/ad-stats-page.tsx`

**Interfaces:**
- Consumes: `getKeywords`, `KeywordRow`, `CampaignRow` (Task 2)
- Produces:
  - `<KeywordTable data={keywords} campaigns={campaigns} isLoading={...} onRowClick={(unit) => void} />`

- [ ] **Step 1: `keyword-table.tsx` 작성**

```typescript
'use client'
import { useMemo, useState } from 'react'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { KeywordRow, CampaignRow } from '@/lib/queries/ad-stats'

type SortKey = 'cost' | 'impressions' | 'clicks' | 'ctr' | 'cpc' | 'conversions' | 'conversion_revenue' | 'roas'

function fmt(n: number): string {
  return n.toLocaleString('ko-KR')
}

function derived(r: KeywordRow): Record<SortKey, number> {
  return {
    cost: r.cost,
    impressions: r.impressions,
    clicks: r.clicks,
    ctr: r.impressions === 0 ? 0 : (r.clicks / r.impressions) * 100,
    cpc: r.clicks === 0 ? 0 : r.cost / r.clicks,
    conversions: r.conversions,
    conversion_revenue: r.conversion_revenue,
    roas: r.cost === 0 ? 0 : (r.conversion_revenue / r.cost) * 100,
  }
}

export function KeywordTable({
  data,
  campaigns,
  isLoading,
  onRowClick,
}: {
  data: KeywordRow[]
  campaigns: CampaignRow[]
  isLoading: boolean
  onRowClick: (unit: { id: string; name: string }) => void
}) {
  const [query, setQuery] = useState('')
  const [campaignFilter, setCampaignFilter] = useState<string>('all')
  const [sort, setSort] = useState<{ key: SortKey; dir: 'asc' | 'desc' }>({ key: 'cost', dir: 'desc' })

  const filtered = useMemo(() => {
    const q = query.toLowerCase()
    return data.filter(
      (r) =>
        (campaignFilter === 'all' || r.campaign_id === campaignFilter) &&
        (q === '' || r.keyword_name.toLowerCase().includes(q))
    )
  }, [data, query, campaignFilter])

  const sorted = useMemo(() => {
    const dArr = filtered.slice()
    dArr.sort((a, b) => {
      const av = derived(a)[sort.key]
      const bv = derived(b)[sort.key]
      return sort.dir === 'asc' ? av - bv : bv - av
    })
    return dArr
  }, [filtered, sort])

  function toggleSort(k: SortKey) {
    setSort((s) => (s.key === k ? { key: k, dir: s.dir === 'asc' ? 'desc' : 'asc' } : { key: k, dir: 'desc' }))
  }

  function header(label: string, k: SortKey) {
    const arrow = sort.key === k ? (sort.dir === 'asc' ? ' ▲' : ' ▼') : ''
    return (
      <th
        className="cursor-pointer py-2 pr-4 text-right hover:underline"
        onClick={() => toggleSort(k)}
      >
        {label}
        {arrow}
      </th>
    )
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>🔑 키워드별 광고 성과</CardTitle>
      </CardHeader>
      <CardContent className="space-y-3">
        <div className="flex flex-wrap items-center gap-2">
          <select
            className="rounded-md border border-input bg-background px-3 py-1 text-sm"
            value={campaignFilter}
            onChange={(e) => setCampaignFilter(e.target.value)}
          >
            <option value="all">캠페인 전체</option>
            {campaigns
              .slice()
              .sort((a, b) => a.campaign_name.localeCompare(b.campaign_name))
              .map((c) => (
                <option key={c.ad_unit_id} value={c.campaign_id}>
                  {c.campaign_name}
                </option>
              ))}
          </select>
          <input
            type="search"
            placeholder="키워드 검색"
            className="rounded-md border border-input bg-background px-3 py-1 text-sm"
            value={query}
            onChange={(e) => setQuery(e.target.value)}
          />
          <span className="text-xs text-muted-foreground">{sorted.length}개</span>
        </div>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b text-left text-muted-foreground">
                <th className="py-2 pr-4">키워드</th>
                <th className="py-2 pr-4">캠페인</th>
                <th className="py-2 pr-4">광고그룹</th>
                {header('광고비', 'cost')}
                {header('노출', 'impressions')}
                {header('클릭', 'clicks')}
                {header('CTR', 'ctr')}
                {header('CPC', 'cpc')}
                {header('전환수', 'conversions')}
                {header('전환매출', 'conversion_revenue')}
                {header('ROAS', 'roas')}
              </tr>
            </thead>
            <tbody>
              {isLoading && (
                <tr>
                  <td colSpan={11} className="py-4 text-center text-muted-foreground">
                    로딩 중...
                  </td>
                </tr>
              )}
              {!isLoading && sorted.length === 0 && (
                <tr>
                  <td colSpan={11} className="py-4 text-center text-muted-foreground">
                    데이터 없음
                  </td>
                </tr>
              )}
              {sorted.map((r) => {
                const d = derived(r)
                return (
                  <tr
                    key={r.ad_unit_id}
                    className="cursor-pointer border-b hover:bg-muted/40"
                    onClick={() => onRowClick({ id: r.ad_unit_id, name: r.keyword_name })}
                  >
                    <td className="py-2 pr-4 font-medium">{r.keyword_name}</td>
                    <td className="py-2 pr-4">{r.campaign_name}</td>
                    <td className="py-2 pr-4">{r.ad_group_name}</td>
                    <td className="py-2 pr-4 text-right">₩{fmt(r.cost)}</td>
                    <td className="py-2 pr-4 text-right">{fmt(r.impressions)}</td>
                    <td className="py-2 pr-4 text-right">{fmt(r.clicks)}</td>
                    <td className="py-2 pr-4 text-right">{d.ctr === 0 && r.impressions === 0 ? '—' : `${d.ctr.toFixed(2)}%`}</td>
                    <td className="py-2 pr-4 text-right">{d.cpc === 0 && r.clicks === 0 ? '—' : `₩${Math.round(d.cpc).toLocaleString('ko-KR')}`}</td>
                    <td className="py-2 pr-4 text-right">{fmt(r.conversions)}</td>
                    <td className="py-2 pr-4 text-right">₩{fmt(r.conversion_revenue)}</td>
                    <td className="py-2 pr-4 text-right">{d.roas === 0 && r.cost === 0 ? '—' : `${d.roas.toFixed(0)}%`}</td>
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

- [ ] **Step 2: `ad-stats-page.tsx`에 마운트 + SWR**

추가 import:
```typescript
import { getKeywords } from '@/lib/queries/ad-stats'
import { KeywordTable } from './keyword-table'
```

기존 SWR 다음에:
```typescript
  const keywords = useSWR(
    hasCredential ? ['keywords', brand.id, range.from, range.to] : null,
    () => getKeywords(supabase, brand.id, range)
  )
```

JSX `CampaignTable` 다음에 추가:
```typescript
      <KeywordTable
        data={keywords.data ?? []}
        campaigns={campaigns.data ?? []}
        isLoading={keywords.isLoading}
        onRowClick={(u) => setTrendUnit(u)}
      />
```

기존 placeholder Card는 Task 8에서 TrendChartModal로 교체. 우선 다음으로 변경:
```typescript
      <Card>
        <CardContent className="p-4 text-sm text-muted-foreground">
          트렌드 모달 (Task 8)
        </CardContent>
      </Card>
```

- [ ] **Step 3: 빌드**

```powershell
npm run build
```

- [ ] **Step 4: 커밋 + push**

```powershell
git add components/ad-stats/
git commit -m "feat(ad-stats): KeywordTable (캠페인 필터 + 검색 + 정렬 + 행클릭 콜백)"
git push
```

---

### Task 8: TrendChartModal (Recharts)

**Files:**
- Create: `components/ad-stats/trend-chart-modal.tsx`
- Modify: `components/ad-stats/ad-stats-page.tsx`

**Interfaces:**
- Consumes: `getTrendByUnitId`, `TrendPoint`, `DateRange` (Task 2). shadcn `dialog` (Task 1). Recharts (Task 1).
- Produces:
  - `<TrendChartModal brandId={...} unit={...} range={...} onClose={...} />` — Dialog 사용. 4 metric 탭 (광고비/클릭/전환/ROAS) + 평균/최대/최소/변화율 카드.

- [ ] **Step 1: `trend-chart-modal.tsx` 작성**

```typescript
'use client'
import { useMemo, useState } from 'react'
import useSWR from 'swr'
import {
  LineChart,
  Line,
  XAxis,
  YAxis,
  Tooltip,
  CartesianGrid,
  ResponsiveContainer,
} from 'recharts'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { createBrowserClient } from '@/lib/supabase/client'
import { getTrendByUnitId, type DateRange, type TrendPoint } from '@/lib/queries/ad-stats'

type Metric = 'cost' | 'clicks' | 'conversions' | 'roas'

const METRIC_LABEL: Record<Metric, string> = {
  cost: '광고비',
  clicks: '클릭',
  conversions: '전환',
  roas: 'ROAS',
}

const METRIC_COLOR: Record<Metric, string> = {
  cost: '#EF4444',
  clicks: '#10B981',
  conversions: '#F59E0B',
  roas: '#8B5CF6',
}

function value(p: TrendPoint, m: Metric): number {
  if (m === 'cost') return p.cost
  if (m === 'clicks') return p.clicks
  if (m === 'conversions') return p.conversions
  return p.cost === 0 ? 0 : (p.conversion_revenue / p.cost) * 100
}

function fmt(n: number, m: Metric): string {
  if (m === 'cost') return `₩${n.toLocaleString('ko-KR')}`
  if (m === 'roas') return `${n.toFixed(0)}%`
  return n.toLocaleString('ko-KR')
}

export function TrendChartModal({
  brandId: _brandId,
  unit,
  range,
  onClose,
}: {
  brandId: string
  unit: { id: string; name: string }
  range: DateRange
  onClose: () => void
}) {
  const [metric, setMetric] = useState<Metric>('cost')
  const supabase = createBrowserClient()
  const { data, isLoading } = useSWR(['trend', unit.id, range.from, range.to], () =>
    getTrendByUnitId(supabase, unit.id, range)
  )

  const series = useMemo(
    () => (data ?? []).map((p) => ({ date: p.date, value: value(p, metric) })),
    [data, metric]
  )

  const stats = useMemo(() => {
    if (series.length === 0) return { avg: 0, max: 0, min: 0, change: 0 }
    const values = series.map((s) => s.value)
    const avg = values.reduce((a, b) => a + b, 0) / values.length
    const max = Math.max(...values)
    const min = Math.min(...values)
    const first = values[0]
    const last = values[values.length - 1]
    const change = first === 0 ? 0 : ((last - first) / first) * 100
    return { avg, max, min, change }
  }, [series])

  return (
    <Dialog open onOpenChange={(o) => { if (!o) onClose() }}>
      <DialogContent className="max-w-3xl">
        <DialogHeader>
          <DialogTitle>{unit.name} — 추이</DialogTitle>
        </DialogHeader>

        <div className="flex flex-wrap gap-2">
          {(Object.keys(METRIC_LABEL) as Metric[]).map((m) => (
            <button
              key={m}
              onClick={() => setMetric(m)}
              className={`rounded-md border px-3 py-1 text-sm ${
                metric === m ? 'border-foreground bg-foreground text-background' : 'border-input bg-background'
              }`}
            >
              {METRIC_LABEL[m]}
            </button>
          ))}
        </div>

        <div className="h-64 w-full">
          {isLoading && <div className="flex h-full items-center justify-center text-muted-foreground">로딩 중...</div>}
          {!isLoading && series.length === 0 && (
            <div className="flex h-full items-center justify-center text-muted-foreground">데이터 없음</div>
          )}
          {!isLoading && series.length > 0 && (
            <ResponsiveContainer width="100%" height="100%">
              <LineChart data={series}>
                <CartesianGrid strokeDasharray="3 3" />
                <XAxis dataKey="date" fontSize={12} />
                <YAxis fontSize={12} />
                <Tooltip formatter={(v: number) => fmt(v, metric)} />
                <Line type="monotone" dataKey="value" stroke={METRIC_COLOR[metric]} strokeWidth={2} dot={false} />
              </LineChart>
            </ResponsiveContainer>
          )}
        </div>

        <div className="grid grid-cols-2 gap-3 md:grid-cols-4">
          <StatCard label="평균" value={fmt(stats.avg, metric)} />
          <StatCard label="최대" value={fmt(stats.max, metric)} />
          <StatCard label="최소" value={fmt(stats.min, metric)} />
          <StatCard label="변화율" value={`${stats.change >= 0 ? '+' : ''}${stats.change.toFixed(1)}%`} />
        </div>
      </DialogContent>
    </Dialog>
  )
}

function StatCard({ label, value }: { label: string; value: string }) {
  return (
    <div className="rounded-md border p-3">
      <div className="text-xs text-muted-foreground">{label}</div>
      <div className="mt-1 text-base font-semibold">{value}</div>
    </div>
  )
}
```

- [ ] **Step 2: `ad-stats-page.tsx`에 마운트**

추가 import:
```typescript
import { TrendChartModal } from './trend-chart-modal'
```

JSX 끝부분 placeholder Card 자리를 다음으로 교체:
```typescript
      {trendUnit && (
        <TrendChartModal
          brandId={brand.id}
          unit={trendUnit}
          range={range}
          onClose={() => setTrendUnit(null)}
        />
      )}
```

- [ ] **Step 3: 빌드**

```powershell
npm run build
```

기대: 빌드 성공.

- [ ] **Step 4: 커밋 + push**

```powershell
git add components/ad-stats/
git commit -m "feat(ad-stats): TrendChartModal (Recharts + 4 metric 탭 + 평균/최대/최소/변화율)"
git push
```

---

### Task 9: 브랜드 메인 페이지에 "광고 분석" 링크 카드 추가

**Files:**
- Modify: `app/(dashboard)/brands/[brandId]/page.tsx`

**Interfaces:**
- Consumes: 기존 page.tsx 구조 (Card 사용)
- Produces: 브랜드 페이지에 "광고 분석" Card → `/brands/{id}/ad-stats` 링크

- [ ] **Step 1: 기존 page.tsx 읽기**

`app/(dashboard)/brands/[brandId]/page.tsx`의 현재 구조 확인. Card grid 영역에 "광고 분석" Card 1개 추가.

- [ ] **Step 2: Card 추가**

기존 Card 패턴(예: 매체 연동 Card)을 참고하여 같은 위치에 다음 Card 추가:

```tsx
<Card>
  <CardHeader>
    <CardTitle>광고 분석</CardTitle>
  </CardHeader>
  <CardContent className="space-y-3">
    <p className="text-sm text-muted-foreground">
      네이버 검색광고 KPI, 캠페인/키워드별 성과, 트렌드 추이.
    </p>
    <Button asChild>
      <Link href={`/brands/${brand.id}/ad-stats`}>광고 분석 보기</Link>
    </Button>
  </CardContent>
</Card>
```

> 정확한 import (`Link from 'next/link'`, `Button from '@/components/ui/button'`) 확인 후 누락 시 추가. 기존 page.tsx의 import 구조 따름.

- [ ] **Step 3: 빌드 + 브라우저 확인**

```powershell
npm run build
```

브라우저에서 브랜드 페이지 → "광고 분석 보기" 클릭 → `/brands/{id}/ad-stats` 진입.

- [ ] **Step 4: 커밋 + push**

```powershell
git add app/\(dashboard\)/brands/\[brandId\]/page.tsx
git commit -m "feat(brand): 광고 분석 Card 추가 (광고 분석 페이지 진입)"
git push
```

---

### Task 10: 사용자 검증 (Vercel deploy 후 8 시나리오)

**Files:** 외부 작업 (Vercel deploy + 브라우저)

**Interfaces:**
- Produces: spec §8 검증 시나리오 8개 통과

- [ ] **Step 1: Vercel 자동 deploy 확인**

push 후 Vercel에서 자동 빌드. https://order-manager-saas-bay.vercel.app 에서 새 페이지 진입 가능 확인.

- [ ] **Step 2: 자격증명 있는 브랜드 (팔레오/코코엘) 진입 → KPI + 4 테이블 + 트렌드 모달 동작 확인**

`/brands/{팔레오 id}/ad-stats` 진입. KPI 4개 카드 + 일별/광고영역/캠페인/키워드 테이블 + 캠페인 행 클릭 시 트렌드 모달.

- [ ] **Step 3: 자격증명 없는 브랜드 진입 → "광고 자격증명 미등록" 안내 + 매체 연동 링크**

- [ ] **Step 4: preset 5종 동작 + custom date 입력**

7일 / 30일 / 당월 / 전월 클릭 → SWR 자동 refetch. custom date input 변경 → 동일.

- [ ] **Step 5: 캠페인/키워드 검색 + 정렬 + 필터**

캠페인 검색 입력 → 즉시 필터. 정렬 열 클릭 → asc/desc 토글.

- [ ] **Step 6: 트렌드 모달 — metric 탭 4종 전환 + 평균/최대/최소/변화율 카드**

캠페인 행 클릭 → 모달 open → 광고비/클릭/전환/ROAS 탭 클릭 시 chart line 색 + 데이터 변경. 모달 닫기.

- [ ] **Step 7: 모바일 (브라우저 dev tools 모바일 모드)**

KPI 4→2열 grid + 테이블 가로 스크롤. 결과 확인.

- [ ] **Step 8: cleanup (선택)**

검증 중 만든 더미 sync_jobs 정리.

이 task는 외부 작업이라 커밋 없음.

---

## Plan 8 완료 기준 체크리스트

- [ ] 의존성 설치 (recharts + shadcn dialog)
- [ ] lib/queries/ad-stats.ts 쿼리 6종
- [ ] 라우트 entry + Server Component shell
- [ ] AdStatsPage 본체 + DateRangeFilter + AdKpiCards
- [ ] DailyTable + CampaignTypeTable
- [ ] CampaignTable (검색/광고영역 필터/정렬)
- [ ] KeywordTable (캠페인 필터/검색/정렬)
- [ ] TrendChartModal (Recharts + 4 metric + 통계 카드)
- [ ] 브랜드 페이지 "광고 분석" Card
- [ ] 검증 8 시나리오 통과

## Plan 8 이후

- 광고비 vs orders 매출 통합 ROAS 비교 (orders.total_amount join)
- 다른 채널 sync (Google Ads, Meta) — Plan 7 어댑터 패턴
- Plan 5b (팔레오 카페24 컷오버)

---

## 위험 + 완화

| 위험 | 완화 |
|---|---|
| Supabase aggregate 미지원 → client aggregate | 7일치 데이터 작음. 30일+ 시 RPC 도입 후속 |
| keyword 수 많음 | 캠페인 필터 + 검색으로 좁힘. lazy load는 후속 |
| Recharts SSR 호환 | 'use client'로 회피 |
| metadata.type 없는 캠페인 | 'unknown' → '미분류' 라벨 |
| RLS 검증 | Plan 1 brand_id RLS 자동 적용 |
| 트렌드 모달이 ad_unit_id로 쿼리 (campaign과 keyword 모두) | 둘 다 ad_units 행이라 동일 쿼리 동작 |
| Plan 7의 ad_units.metadata 키 정확 (type, ad_group_id, ad_group_name) | Plan 7 운영 데이터 확인됨. metadata 키 정확 |
