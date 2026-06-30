# Plan 9 — 브랜드 홈 대시보드 + 사이드바 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 브랜드 메인 페이지(`/brands/[brandId]`)를 실용 대시보드로 전환 + 좌측 고정 사이드바 추가. 8 KPI 카드 + 일별 매출 7일 AreaChart + 매체별 점유율 PieChart.

**Architecture:** Next.js 16 App Router. `[brandId]` 폴더에 신규 `layout.tsx`로 사이드바 + main 래퍼 도입. page.tsx는 Server Component (모든 KPI/차트 데이터를 한 번에 fetch). 차트만 'use client'. 사이드바는 desktop 220px 고정 / 모바일 햄버거 → shadcn Sheet drawer.

**Tech Stack:** Next.js 16.2.9, React 19, TypeScript strict, Tailwind v4, shadcn base-nova, recharts 3.x, lucide-react 1.22, @supabase/ssr.

**Spec:** `docs/superpowers/specs/2026-06-30-plan9-brand-dashboard-sidebar-design.md`

**참조 코드** (implementer가 read):
- `c:\Users\Jangkwon\Desktop\order-manager\src\App.js` 라인 1417~1553 (옛 사이드바 230px 패턴)
- `c:\Users\Jangkwon\Desktop\order-manager\src\App.js` 라인 2664~2674 (옛 KPI 4×2 그리드 패턴)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\app\(dashboard)\brands\[brandId]\page.tsx` (현재 단순 Card — 본격 교체 대상)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\app\(dashboard)\layout.tsx` (Header 위치 확인 — 위쪽 그대로 유지)
- `C:\Users\Jangkwon\Desktop\order-manager-saas\lib\queries\ad-stats.ts` (쿼리 패턴 참고)

## Global Constraints

- **레포 위치**: `C:\Users\Jangkwon\Desktop\order-manager-saas`
- **Next.js**: 16.2.9 (App Router, async cookies). `await createServerClient()` async 패턴
- **TypeScript**: strict
- **스타일**: shadcn base-nova + Tailwind v4 (oklch 컬러)
- **shadcn add 패턴**: `npx shadcn@4.12.0 add <name> --yes`
- **Recharts**: 'use client' 컴포넌트 안에서만
- **lucide-react**: ^1.22 이미 설치됨. import 패턴 `import { Home, BarChart3 } from 'lucide-react'`
- **데이터 fetch**: Server Component에서 Promise.all로 병렬. SWR 미사용
- **Supabase 1000행 limit**: 명시적 `.limit(N)` 추가 권장 (Plan 8 hotfix 7b1d793 패턴)
- **매출 KPI 제외 조건**: `is_cancelled=false` (orders 컬럼)
- **광고비 합산**: `ad_units.level='campaign'` 행만
- **KST 기준 날짜**: `new Date(Date.now() + 9*60*60*1000)` 패턴 (Plan 8 date-range-filter.tsx와 동일)
- **CAMPAIGN_TYPE_LABEL** / 매출 KPI 라벨: 한국어
- **mall_type별 색상** (옛 패턴 참고):
  - 자사몰=`#8B5CF6`(보라)
  - 브랜드스토어=`#10B981`(녹색)
  - 도깨비나라=`#F59E0B`(주황)
  - paleo=`#3B82F6`(파랑)
  - 스마트스토어=`#EC4899`(분홍)
  - 그 외=`#94A3B8`(회색)
- **Button asChild 미지원** (base-ui Button) — Plan 8과 동일하게 `<Link>` + `buttonVariants()` cn 클래스로 처리
- **자동 테스트 무** — `npm run build` + 사용자 수동 검증
- **모바일 breakpoint**: Tailwind `md:` (768px)

## File Structure (Plan 9 완료 시점)

```
order-manager-saas/
├── app/(dashboard)/brands/[brandId]/
│   ├── layout.tsx                            # ★ 신규 — 사이드바 + main wrapper
│   └── page.tsx                              # ★ 본격 대시보드 (기존 단순 Card 교체)
├── components/
│   ├── ui/sheet.tsx                          # ★ 신규 (shadcn install — Task 1)
│   └── dashboard/                            # ★ 신규 디렉토리
│       ├── sidebar.tsx                       # Task 3
│       ├── home-kpi-cards.tsx                # Task 5
│       ├── daily-revenue-chart.tsx           # Task 6
│       └── mall-share-chart.tsx              # Task 7
└── lib/queries/home-kpis.ts                  # ★ 신규 (Task 2)
```

---

### Task 1: shadcn sheet 컴포넌트 설치

**Files:**
- Create: `components/ui/sheet.tsx` (shadcn 자동 생성)
- Modify: `package.json`, `package-lock.json` (의존성 자동 추가)

**Interfaces:**
- Produces: `@/components/ui/sheet`에서 `Sheet`, `SheetTrigger`, `SheetContent`, `SheetHeader`, `SheetTitle`, `SheetDescription`, `SheetClose` 사용 가능

- [ ] **Step 1: shadcn sheet 추가**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
npx shadcn@4.12.0 add sheet --yes
```

기대: `components/ui/sheet.tsx` 생성. `@radix-ui/react-dialog` 또는 base-ui sheet primitive 자동 추가.

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

기대: 빌드 성공 (sheet import는 안 했지만 설치만 확인).

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/ui/sheet.tsx package.json package-lock.json
git commit -m "feat(dashboard): shadcn sheet 설치 (Plan 9 모바일 햄버거 drawer 의존성)"
git push
```

> 주의: package.json + package-lock.json도 같이 add. Plan 8 swr 누락 hotfix와 같은 실수 반복 방지.

---

### Task 2: `lib/queries/home-kpis.ts` 쿼리 헬퍼

**Files:**
- Create: `lib/queries/home-kpis.ts`

**Interfaces:**
- Consumes: `@supabase/supabase-js` SupabaseClient 타입
- Produces:
  - `HomeKpis`, `DailyRevenuePoint`, `MallSharePoint` 타입
  - `getHomeKpis(supabase, brandId): Promise<HomeKpis>` — 8 KPI 한 번에
  - `getDailyRevenue7d(supabase, brandId): Promise<DailyRevenuePoint[]>` — date ASC
  - `getMallShare30d(supabase, brandId): Promise<MallSharePoint[]>` — share DESC

- [ ] **Step 1: 신규 파일 작성**

`lib/queries/home-kpis.ts`:

```typescript
import type { SupabaseClient } from '@supabase/supabase-js'

export type HomeKpis = {
  todayRevenue: number
  todayOrderCount: number
  monthRevenue: number
  avgOrderValue: number
  yesterdayAdCost: number
  thirtyDayAdCost: number
  sevenDayRoas: number | null
  activeCampaignCount: number
}

export type DailyRevenuePoint = { date: string; revenue: number }
export type MallSharePoint = { mall_type: string; revenue: number; share: number }

function kstNow(): Date {
  return new Date(Date.now() + 9 * 60 * 60 * 1000)
}

function ymd(d: Date): string {
  return d.toISOString().slice(0, 10)
}

function firstOfMonthKst(): string {
  const now = kstNow()
  return ymd(new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1)))
}

function todayKst(): string {
  return ymd(kstNow())
}

function yesterdayKst(): string {
  return ymd(new Date(kstNow().getTime() - 86400000))
}

function daysAgoKst(n: number): string {
  return ymd(new Date(kstNow().getTime() - n * 86400000))
}

function toNum(v: number | string | null | undefined): number {
  if (typeof v === 'number') return v
  if (typeof v === 'string') return Number(v) || 0
  return 0
}

export async function getHomeKpis(
  supabase: SupabaseClient,
  brandId: string
): Promise<HomeKpis> {
  const today = todayKst()
  const yesterday = yesterdayKst()
  const firstOfMonth = firstOfMonthKst()
  const sevenDaysAgo = daysAgoKst(7)
  const thirtyDaysAgo = daysAgoKst(30)

  // 1. 오늘 매출 + 주문 건수
  const { data: todayOrders } = await supabase
    .from('orders')
    .select('total_amount')
    .eq('brand_id', brandId)
    .eq('is_cancelled', false)
    .eq('date', today)
    .limit(100000)

  const todayRevenue = (todayOrders ?? []).reduce(
    (sum, r) => sum + toNum(r.total_amount),
    0
  )
  const todayOrderCount = todayOrders?.length ?? 0

  // 2. 이번달 누적 매출 + 평균 주문가
  const { data: monthOrders } = await supabase
    .from('orders')
    .select('total_amount')
    .eq('brand_id', brandId)
    .eq('is_cancelled', false)
    .gte('date', firstOfMonth)
    .limit(100000)

  const monthRevenue = (monthOrders ?? []).reduce(
    (sum, r) => sum + toNum(r.total_amount),
    0
  )
  const monthOrderCount = monthOrders?.length ?? 0
  const avgOrderValue = monthOrderCount > 0 ? monthRevenue / monthOrderCount : 0

  // 3. 어제 광고비 (ad_stats JOIN ad_units level=campaign)
  const { data: yesterdayAd } = await supabase
    .from('ad_stats')
    .select('cost, ad_units!inner(level)')
    .eq('brand_id', brandId)
    .eq('date', yesterday)
    .limit(100000)

  const yesterdayAdCost = (yesterdayAd ?? [])
    .filter((r) => {
      const u = r.ad_units as unknown as { level?: string } | { level?: string }[]
      const level = Array.isArray(u) ? u[0]?.level : u?.level
      return level === 'campaign'
    })
    .reduce((sum, r) => sum + toNum(r.cost), 0)

  // 4. 30일 광고비
  const { data: thirtyDayAd } = await supabase
    .from('ad_stats')
    .select('cost, ad_units!inner(level)')
    .eq('brand_id', brandId)
    .gte('date', thirtyDaysAgo)
    .limit(100000)

  const thirtyDayAdCost = (thirtyDayAd ?? [])
    .filter((r) => {
      const u = r.ad_units as unknown as { level?: string } | { level?: string }[]
      const level = Array.isArray(u) ? u[0]?.level : u?.level
      return level === 'campaign'
    })
    .reduce((sum, r) => sum + toNum(r.cost), 0)

  // 5. 7일 ROAS (7일 매출 / 7일 광고비 × 100)
  const { data: sevenDayOrders } = await supabase
    .from('orders')
    .select('total_amount')
    .eq('brand_id', brandId)
    .eq('is_cancelled', false)
    .gte('date', sevenDaysAgo)
    .limit(100000)

  const sevenDayRevenue = (sevenDayOrders ?? []).reduce(
    (sum, r) => sum + toNum(r.total_amount),
    0
  )

  const { data: sevenDayAd } = await supabase
    .from('ad_stats')
    .select('cost, ad_units!inner(level)')
    .eq('brand_id', brandId)
    .gte('date', sevenDaysAgo)
    .limit(100000)

  const sevenDayAdCost = (sevenDayAd ?? [])
    .filter((r) => {
      const u = r.ad_units as unknown as { level?: string } | { level?: string }[]
      const level = Array.isArray(u) ? u[0]?.level : u?.level
      return level === 'campaign'
    })
    .reduce((sum, r) => sum + toNum(r.cost), 0)

  const sevenDayRoas =
    sevenDayAdCost > 0 ? (sevenDayRevenue / sevenDayAdCost) * 100 : null

  // 6. 활성 캠페인
  const { count: activeCampaignCount } = await supabase
    .from('ad_units')
    .select('id', { count: 'exact', head: true })
    .eq('brand_id', brandId)
    .eq('channel', 'naver_ad')
    .eq('level', 'campaign')
    .eq('active', true)

  return {
    todayRevenue,
    todayOrderCount,
    monthRevenue,
    avgOrderValue,
    yesterdayAdCost,
    thirtyDayAdCost,
    sevenDayRoas,
    activeCampaignCount: activeCampaignCount ?? 0,
  }
}

export async function getDailyRevenue7d(
  supabase: SupabaseClient,
  brandId: string
): Promise<DailyRevenuePoint[]> {
  const sevenDaysAgo = daysAgoKst(7)
  const yesterday = yesterdayKst()

  const { data } = await supabase
    .from('orders')
    .select('date, total_amount')
    .eq('brand_id', brandId)
    .eq('is_cancelled', false)
    .gte('date', sevenDaysAgo)
    .lte('date', yesterday)
    .limit(100000)

  const byDate = new Map<string, number>()
  for (const r of data ?? []) {
    const d = r.date as string
    byDate.set(d, (byDate.get(d) ?? 0) + toNum(r.total_amount))
  }

  return Array.from(byDate.entries())
    .map(([date, revenue]) => ({ date, revenue }))
    .sort((a, b) => a.date.localeCompare(b.date))
}

export async function getMallShare30d(
  supabase: SupabaseClient,
  brandId: string
): Promise<MallSharePoint[]> {
  const thirtyDaysAgo = daysAgoKst(30)
  const yesterday = yesterdayKst()

  const { data } = await supabase
    .from('orders')
    .select('mall_type, total_amount')
    .eq('brand_id', brandId)
    .eq('is_cancelled', false)
    .gte('date', thirtyDaysAgo)
    .lte('date', yesterday)
    .limit(100000)

  const byMall = new Map<string, number>()
  for (const r of data ?? []) {
    const m = String(r.mall_type ?? '미분류')
    byMall.set(m, (byMall.get(m) ?? 0) + toNum(r.total_amount))
  }

  const total = Array.from(byMall.values()).reduce((a, b) => a + b, 0)

  return Array.from(byMall.entries())
    .map(([mall_type, revenue]) => ({
      mall_type,
      revenue,
      share: total > 0 ? (revenue / total) * 100 : 0,
    }))
    .sort((a, b) => b.share - a.share)
}
```

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

기대: 타입 에러 없음.

- [ ] **Step 3: 커밋 + push**

```powershell
git add lib/queries/home-kpis.ts
git commit -m "feat(dashboard): lib/queries/home-kpis.ts (KPI 8종 + 일별/매체별 차트 데이터)"
git push
```

---

### Task 3: `components/dashboard/sidebar.tsx` (5 메뉴 + 모바일 햄버거)

**Files:**
- Create: `components/dashboard/sidebar.tsx`

**Interfaces:**
- Consumes: `@/components/ui/sheet` (Task 1), `lucide-react`, `next/link`, `next/navigation`
- Produces: `<Sidebar brandId={...} />` — desktop fixed aside + 모바일 햄버거 Sheet

- [ ] **Step 1: 신규 파일 작성**

`components/dashboard/sidebar.tsx`:

```typescript
'use client'
import Link from 'next/link'
import { usePathname } from 'next/navigation'
import { useState } from 'react'
import {
  Home,
  BarChart3,
  Megaphone,
  Package,
  Settings,
  Menu,
} from 'lucide-react'
import {
  Sheet,
  SheetContent,
  SheetTitle,
  SheetTrigger,
} from '@/components/ui/sheet'
import { Button } from '@/components/ui/button'
import { cn } from '@/lib/utils'

type MenuItem = {
  href: string // brand 상대 경로 ('' 또는 '/ad-stats' 등)
  label: string
  icon: typeof Home
}

const MENUS: MenuItem[] = [
  { href: '', label: '홈', icon: Home },
  { href: '/orders', label: '매출', icon: BarChart3 },
  { href: '/ad-stats', label: '광고', icon: Megaphone },
  { href: '/products', label: '상품', icon: Package },
  { href: '/settings/connections', label: '설정', icon: Settings },
]

function MenuList({
  brandId,
  pathname,
  onNavigate,
}: {
  brandId: string
  pathname: string
  onNavigate?: () => void
}) {
  const base = `/brands/${brandId}`
  return (
    <nav className="space-y-1">
      {MENUS.map((m) => {
        const href = `${base}${m.href}`
        const Icon = m.icon
        const active =
          m.href === ''
            ? pathname === base || pathname === `${base}/`
            : pathname === href || pathname.startsWith(`${href}/`)
        return (
          <Link
            key={m.label}
            href={href}
            onClick={onNavigate}
            className={cn(
              'flex items-center gap-2 rounded-md px-3 py-2 text-sm transition-colors',
              active
                ? 'bg-foreground text-background font-medium'
                : 'text-muted-foreground hover:bg-muted'
            )}
          >
            <Icon className="h-4 w-4" />
            <span>{m.label}</span>
          </Link>
        )
      })}
    </nav>
  )
}

export function Sidebar({ brandId }: { brandId: string }) {
  const pathname = usePathname()
  const [mobileOpen, setMobileOpen] = useState(false)

  return (
    <>
      {/* 데스크탑 사이드바 */}
      <aside className="hidden md:block w-[220px] shrink-0 border-r bg-background">
        <div className="sticky top-0 p-4">
          <MenuList brandId={brandId} pathname={pathname} />
        </div>
      </aside>

      {/* 모바일 햄버거 트리거 + Sheet */}
      <div className="md:hidden">
        <Sheet open={mobileOpen} onOpenChange={setMobileOpen}>
          <SheetTrigger asChild>
            <Button variant="ghost" size="sm" className="fixed top-3 left-3 z-40">
              <Menu className="h-5 w-5" />
            </Button>
          </SheetTrigger>
          <SheetContent side="left" className="w-[240px] p-4">
            <SheetTitle className="mb-4 text-base">메뉴</SheetTitle>
            <MenuList
              brandId={brandId}
              pathname={pathname}
              onNavigate={() => setMobileOpen(false)}
            />
          </SheetContent>
        </Sheet>
      </div>
    </>
  )
}
```

> 활성 path 판정: `''` 메뉴(홈)는 정확히 `/brands/{id}` 매칭. 그 외는 `pathname === href || pathname.startsWith(href + '/')`.

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/dashboard/sidebar.tsx
git commit -m "feat(dashboard): Sidebar 컴포넌트 (5 메뉴 + 모바일 햄버거 Sheet drawer)"
git push
```

---

### Task 4: `app/(dashboard)/brands/[brandId]/layout.tsx` (사이드바 + main wrapper)

**Files:**
- Create: `app/(dashboard)/brands/[brandId]/layout.tsx`

**Interfaces:**
- Consumes: `@/components/dashboard/sidebar` (Task 3)
- Produces: `[brandId]` 하위 모든 페이지에 사이드바 + main wrapper 적용

- [ ] **Step 1: 신규 파일 작성**

`app/(dashboard)/brands/[brandId]/layout.tsx`:

```typescript
import { Sidebar } from '@/components/dashboard/sidebar'

export default async function BrandLayout({
  params,
  children,
}: {
  params: Promise<{ brandId: string }>
  children: React.ReactNode
}) {
  const { brandId } = await params
  return (
    <div className="flex min-h-[calc(100vh-3.5rem)]">
      <Sidebar brandId={brandId} />
      <main className="flex-1 p-4 md:p-6 pt-14 md:pt-6">{children}</main>
    </div>
  )
}
```

> `pt-14`: 모바일에서 햄버거가 화면 좌상단(`fixed top-3`)에 떠 있으므로 메인 콘텐츠가 가려지지 않도록 여백 확보. 데스크탑은 `md:pt-6`.
> `min-h-[calc(100vh-3.5rem)]`: 상단 Header `h-14`(56px)을 제외한 viewport height.

- [ ] **Step 2: 빌드 확인 + 브라우저 확인**

```powershell
npm run build
```

기대: 빌드 성공. `/brands/{id}` 진입 시 좌측 사이드바 표시 (기존 page.tsx 콘텐츠 그대로 main 영역에).

- [ ] **Step 3: 커밋 + push**

```powershell
git add app/\(dashboard\)/brands/\[brandId\]/layout.tsx
git commit -m "feat(dashboard): brand layout.tsx — 사이드바 + main wrapper"
git push
```

---

### Task 5: `components/dashboard/home-kpi-cards.tsx` (8 KPI 카드)

**Files:**
- Create: `components/dashboard/home-kpi-cards.tsx`

**Interfaces:**
- Consumes: `HomeKpis` 타입 (Task 2), shadcn Card
- Produces: `<HomeKpiCards data={kpis} />` — 4×2 grid (모바일 2×4)

- [ ] **Step 1: 신규 파일 작성**

`components/dashboard/home-kpi-cards.tsx`:

```typescript
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import type { HomeKpis } from '@/lib/queries/home-kpis'

type CardDef = {
  label: string
  emoji: string
  color: string
  format: (k: HomeKpis) => string
}

const CARDS: CardDef[] = [
  {
    label: '오늘 매출',
    emoji: '💰',
    color: 'text-emerald-600',
    format: (k) => `₩${Math.round(k.todayRevenue).toLocaleString('ko-KR')}`,
  },
  {
    label: '오늘 주문',
    emoji: '🛒',
    color: 'text-blue-600',
    format: (k) => `${k.todayOrderCount.toLocaleString('ko-KR')}건`,
  },
  {
    label: '이번달 누적',
    emoji: '📅',
    color: 'text-emerald-700',
    format: (k) => `₩${Math.round(k.monthRevenue).toLocaleString('ko-KR')}`,
  },
  {
    label: '평균 주문가',
    emoji: '📊',
    color: 'text-purple-600',
    format: (k) =>
      k.avgOrderValue === 0
        ? '—'
        : `₩${Math.round(k.avgOrderValue).toLocaleString('ko-KR')}`,
  },
  {
    label: '어제 광고비',
    emoji: '📣',
    color: 'text-rose-600',
    format: (k) => `₩${Math.round(k.yesterdayAdCost).toLocaleString('ko-KR')}`,
  },
  {
    label: '30일 광고비',
    emoji: '💸',
    color: 'text-rose-700',
    format: (k) => `₩${Math.round(k.thirtyDayAdCost).toLocaleString('ko-KR')}`,
  },
  {
    label: '7일 ROAS',
    emoji: '🎯',
    color: 'text-amber-600',
    format: (k) =>
      k.sevenDayRoas === null ? '—' : `${k.sevenDayRoas.toFixed(0)}%`,
  },
  {
    label: '활성 캠페인',
    emoji: '🟢',
    color: 'text-cyan-600',
    format: (k) => `${k.activeCampaignCount.toLocaleString('ko-KR')}개`,
  },
]

export function HomeKpiCards({ data }: { data: HomeKpis }) {
  return (
    <div className="grid grid-cols-2 gap-3 md:grid-cols-4">
      {CARDS.map((c) => (
        <Card key={c.label}>
          <CardHeader className="pb-2">
            <CardTitle className="flex items-center gap-2 text-sm font-medium text-muted-foreground">
              <span>{c.emoji}</span>
              <span>{c.label}</span>
            </CardTitle>
          </CardHeader>
          <CardContent>
            <div className={`text-xl font-bold ${c.color}`}>{c.format(data)}</div>
          </CardContent>
        </Card>
      ))}
    </div>
  )
}
```

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/dashboard/home-kpi-cards.tsx
git commit -m "feat(dashboard): HomeKpiCards (8 KPI 4×2 그리드)"
git push
```

---

### Task 6: `components/dashboard/daily-revenue-chart.tsx` (Recharts AreaChart)

**Files:**
- Create: `components/dashboard/daily-revenue-chart.tsx`

**Interfaces:**
- Consumes: `DailyRevenuePoint` 타입 (Task 2), recharts
- Produces: `<DailyRevenueChart data={points} />` — 7일 일별 매출 line

- [ ] **Step 1: 신규 파일 작성**

`components/dashboard/daily-revenue-chart.tsx`:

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
import type { DailyRevenuePoint } from '@/lib/queries/home-kpis'

export function DailyRevenueChart({ data }: { data: DailyRevenuePoint[] }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">📈 일별 매출 (최근 7일)</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="h-64 w-full">
          {data.length === 0 ? (
            <div className="flex h-full items-center justify-center text-sm text-muted-foreground">
              데이터 없음
            </div>
          ) : (
            <ResponsiveContainer width="100%" height="100%">
              <AreaChart data={data}>
                <CartesianGrid strokeDasharray="3 3" />
                <XAxis dataKey="date" fontSize={12} />
                <YAxis
                  fontSize={12}
                  tickFormatter={(v: number) =>
                    v >= 1_000_000
                      ? `${Math.round(v / 10000) / 100}M`
                      : v >= 1000
                      ? `${Math.round(v / 1000)}K`
                      : String(v)
                  }
                />
                <Tooltip
                  formatter={(v) => {
                    if (typeof v !== 'number') return '—'
                    return `₩${v.toLocaleString('ko-KR')}`
                  }}
                />
                <Area
                  type="monotone"
                  dataKey="revenue"
                  stroke="#10B981"
                  fill="#10B981"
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

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/dashboard/daily-revenue-chart.tsx
git commit -m "feat(dashboard): DailyRevenueChart (7일 매출 AreaChart)"
git push
```

---

### Task 7: `components/dashboard/mall-share-chart.tsx` (Recharts PieChart)

**Files:**
- Create: `components/dashboard/mall-share-chart.tsx`

**Interfaces:**
- Consumes: `MallSharePoint` 타입 (Task 2), recharts
- Produces: `<MallShareChart data={points} />` — 매체별 매출 점유율 원형

- [ ] **Step 1: 신규 파일 작성**

`components/dashboard/mall-share-chart.tsx`:

```typescript
'use client'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import {
  PieChart,
  Pie,
  Cell,
  Tooltip,
  ResponsiveContainer,
  Legend,
} from 'recharts'
import type { MallSharePoint } from '@/lib/queries/home-kpis'

const COLORS: Record<string, string> = {
  자사몰: '#8B5CF6',
  브랜드스토어: '#10B981',
  도깨비나라: '#F59E0B',
  paleo: '#3B82F6',
  스마트스토어: '#EC4899',
  미분류: '#94A3B8',
}

function colorOf(mall: string): string {
  return COLORS[mall] ?? '#64748B'
}

export function MallShareChart({ data }: { data: MallSharePoint[] }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-base">🥧 매체별 매출 점유율 (30일)</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="h-64 w-full">
          {data.length === 0 ? (
            <div className="flex h-full items-center justify-center text-sm text-muted-foreground">
              데이터 없음
            </div>
          ) : (
            <ResponsiveContainer width="100%" height="100%">
              <PieChart>
                <Pie
                  data={data}
                  dataKey="revenue"
                  nameKey="mall_type"
                  innerRadius="40%"
                  outerRadius="75%"
                  paddingAngle={2}
                >
                  {data.map((d) => (
                    <Cell key={d.mall_type} fill={colorOf(d.mall_type)} />
                  ))}
                </Pie>
                <Tooltip
                  formatter={(v, _name, item) => {
                    if (typeof v !== 'number') return '—'
                    const payload = item?.payload as MallSharePoint | undefined
                    const share = payload?.share ?? 0
                    return [
                      `₩${v.toLocaleString('ko-KR')} (${share.toFixed(1)}%)`,
                      payload?.mall_type ?? '',
                    ]
                  }}
                />
                <Legend />
              </PieChart>
            </ResponsiveContainer>
          )}
        </div>
      </CardContent>
    </Card>
  )
}
```

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

- [ ] **Step 3: 커밋 + push**

```powershell
git add components/dashboard/mall-share-chart.tsx
git commit -m "feat(dashboard): MallShareChart (매체별 점유율 PieChart)"
git push
```

---

### Task 8: `app/(dashboard)/brands/[brandId]/page.tsx` 본격 대시보드 교체

**Files:**
- Modify: `app/(dashboard)/brands/[brandId]/page.tsx` (기존 단순 Card 2개 → 본격 대시보드 콘텐츠)

**Interfaces:**
- Consumes: `createServerClient` (lib/supabase/server), `HomeKpiCards` (Task 5), `DailyRevenueChart` (Task 6), `MallShareChart` (Task 7), `lib/queries/home-kpis` 함수 3개
- Produces: 브랜드 홈 페이지에 KPI 8 카드 + 일별 매출 + 매체 점유율 표시. 자격증명 없는 브랜드도 0/빈 차트로 렌더링 (사이드바는 layout.tsx가 항상 표시)

- [ ] **Step 1: page.tsx 전체 교체**

`app/(dashboard)/brands/[brandId]/page.tsx`를 다음으로 완전 교체:

```typescript
import { notFound } from 'next/navigation'
import { createServerClient } from '@/lib/supabase/server'
import { HomeKpiCards } from '@/components/dashboard/home-kpi-cards'
import { DailyRevenueChart } from '@/components/dashboard/daily-revenue-chart'
import { MallShareChart } from '@/components/dashboard/mall-share-chart'
import {
  getHomeKpis,
  getDailyRevenue7d,
  getMallShare30d,
} from '@/lib/queries/home-kpis'

export default async function BrandHomePage({
  params,
}: {
  params: Promise<{ brandId: string }>
}) {
  const { brandId } = await params
  const supabase = await createServerClient()

  const { data: brand } = await supabase
    .from('brands')
    .select('id, name, color')
    .eq('id', brandId)
    .single()

  if (!brand) notFound()

  const [kpis, daily, share] = await Promise.all([
    getHomeKpis(supabase, brandId),
    getDailyRevenue7d(supabase, brandId),
    getMallShare30d(supabase, brandId),
  ])

  return (
    <div className="space-y-6">
      <div className="flex items-center gap-3">
        <span
          className="inline-block h-4 w-4 rounded-full"
          style={{ backgroundColor: brand.color ?? '#94a3b8' }}
        />
        <h1 className="text-2xl font-bold">{brand.name}</h1>
      </div>

      <HomeKpiCards data={kpis} />

      <div className="grid gap-4 md:grid-cols-2">
        <DailyRevenueChart data={daily} />
        <MallShareChart data={share} />
      </div>
    </div>
  )
}
```

> 기존 Card 2개 ("매체 연결하기" / "광고 분석 보기")는 사이드바로 대체되어 제거. 사용자가 메뉴 클릭으로 이동.

- [ ] **Step 2: 빌드 확인**

```powershell
npm run build
```

기대: 빌드 성공.

- [ ] **Step 3: 커밋 + push**

```powershell
git add app/\(dashboard\)/brands/\[brandId\]/page.tsx
git commit -m "feat(dashboard): 브랜드 홈 페이지 본격 대시보드 (KPI 8 + 차트 2) — Plan 9 완료"
git push
```

---

### Task 9: 사용자 검증 (Vercel deploy 후 6 시나리오)

**Files:** 외부 작업 (Vercel deploy + 브라우저)

**Interfaces:**
- Produces: spec §11 검증 시나리오 6개 통과

- [ ] **Step 1: Vercel 자동 deploy 확인**

push 후 Vercel에서 자동 빌드. https://order-manager-saas-bay.vercel.app 에서 진입 가능 확인.

> 주의: package.json/package-lock.json 변경 (Task 1 shadcn install) — 커밋에 누락 없는지 git log로 확인.

- [ ] **Step 2: 팔레오 브랜드 dashboard 진입**

`/brands/fd66b113-548b-44b0-8510-b7f49e302145` 진입:
- 좌측 사이드바 5 메뉴 (홈/매출/광고/상품/설정) 표시
- "홈" 메뉴 활성 (배경 진하게)
- KPI 8 카드 (실제 값 — 오늘 매출, 이번달 누적, 광고비 등)
- 일별 매출 7일 AreaChart
- 매체별 점유율 PieChart

- [ ] **Step 3: 사이드바 네비게이션**

"광고" 클릭 → `/brands/{id}/ad-stats` 이동 + 사이드바 "광고" 활성. "홈" 클릭 → 다시 dashboard.

- [ ] **Step 4: 자격증명 없는 브랜드 (아프리모)**

`/brands/02616464-3214-4909-999a-170376bd1dc6` 진입:
- 사이드바 동일 표시
- KPI 모두 0 또는 '—'
- 차트는 "데이터 없음"

- [ ] **Step 5: 모바일 (브라우저 dev tools)**

화면 폭 < 768px:
- 사이드바 hidden + 좌상단 햄버거 버튼 (Menu icon)
- 클릭 → Sheet drawer 좌측에서 슬라이드
- 메뉴 클릭 → drawer 자동 닫히고 페이지 이동
- KPI 그리드 4 → 2열
- 차트 2개 세로 stack

- [ ] **Step 6: 기존 페이지 영향**

다음 페이지가 사이드바와 함께 정상 표시:
- `/brands/{id}/ad-stats` (광고 분석) — 기존 동작 유지
- `/brands/{id}/settings/connections` (매체 연동) — 기존 동작 유지

이 task는 외부 작업이라 커밋 없음.

---

## Plan 9 완료 기준 체크리스트

- [ ] shadcn sheet 설치 (Task 1) + package.json/lock 커밋
- [ ] lib/queries/home-kpis.ts (3 함수)
- [ ] Sidebar 컴포넌트 (5 메뉴 + 모바일 햄버거)
- [ ] brand layout.tsx (사이드바 + main wrapper)
- [ ] HomeKpiCards (8 KPI 4×2)
- [ ] DailyRevenueChart (7일 AreaChart)
- [ ] MallShareChart (매체 PieChart)
- [ ] page.tsx 본격 대시보드 교체
- [ ] 검증 시나리오 6개 통과

## Plan 9 이후

- Plan 10: 매출 분석 페이지 (`/brands/{id}/orders` — 광고 분석과 같은 패턴)
- Plan 11: 상품 분석 페이지 (`/brands/{id}/products`)
- Plan 12: 광고비 vs 매출 통합 ROAS 페이지
- 사이드바 collapse 토글 (후속)
- KPI mini chart (후속)

---

## 위험 + 완화

| 위험 | 완화 |
|---|---|
| Task 1 shadcn install이 package.json만 변경되고 lock 미반영 | Step 3에서 `package.json package-lock.json` 둘 다 add. Plan 8 swr 누락 hotfix와 같은 실수 방지 |
| Supabase 1000행 limit으로 KPI 합산 누락 | 모든 쿼리에 `.limit(100000)` 명시 (Plan 8 7b1d793 패턴) |
| ad_units.level join 결과가 array vs object 모호 | `Array.isArray(u) ? u[0]?.level : u?.level` 가드 패턴 |
| 사이드바 활성 path 매칭 오류 (`/brands/{id}` vs `/brands/{id}/`) | 홈 메뉴는 `pathname === base \|\| pathname === base+'/'` 두 케이스 모두 체크 |
| 모바일 햄버거가 main 콘텐츠를 가림 | layout.tsx에 `pt-14 md:pt-6` 여백 |
| Sheet 모바일 메뉴 클릭 후 페이지 이동했는데 drawer 닫히지 않음 | onNavigate prop으로 setMobileOpen(false) 호출 |
| Recharts SSR 호환 | DailyRevenueChart/MallShareChart에 'use client' |
| KPI 8개 전부 fetch 시 시간 과다 | Promise.all 병렬. orders 쿼리는 `is_cancelled=false`로 필터 |
| activeCampaignCount의 channel='naver_ad' 필터 누락 시 다른 채널까지 카운트 | 쿼리에 `.eq('channel', 'naver_ad')` 명시 (Task 2 코드 그대로) |
| Plan 8과 사이드바 layout 충돌 (ad-stats 페이지가 이제 사이드바 안에 표시) | 자연스러운 동작 — main wrapper가 child page 그대로 렌더 |
| 브랜드가 없을 때 (notFound) 사이드바 표시 | layout.tsx가 먼저 사이드바 그리고, page.tsx에서 notFound() 호출 시 Next.js가 404 페이지로 전환 — 사이드바 같이 안 보임 (정상) |
