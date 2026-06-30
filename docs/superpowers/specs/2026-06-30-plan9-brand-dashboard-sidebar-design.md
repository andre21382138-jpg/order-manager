# Plan 9 — 브랜드 홈 대시보드 + 사이드바 디자인 문서

> 브랜드 메인 페이지(`/brands/[brandId]`)를 실용 dashboard로 전환 + 좌측 고정 사이드바 추가. 8 KPI 카드 + 일별 매출 차트 + 매체별 점유율 PieChart.

## 1. 목표 & 범위

- **목표**: SaaS의 UI/UX를 운영 가능한 수준으로 끌어올림. 브랜드 페이지에서 한눈에 매출/광고/주요 KPI를 보고, 사이드바로 다른 분석으로 빠르게 이동.
- **범위 (In)**:
  - 브랜드 dashboard layout (사이드바 + main wrapper)
  - 사이드바 컴포넌트 5 메뉴 (홈/매출/광고/상품/설정) + 모바일 햄버거 drawer
  - 8 KPI 카드 (오늘 매출 / 주문 건수 / 이번달 누적 / 평균 주문가 / 어제 광고비 / 30일 광고비 / 7일 ROAS / 활성 캠페인)
  - 일별 매출 7일 AreaChart (Recharts)
  - 매체별 점유율 PieChart (Recharts)
  - lib/queries/home-kpis.ts 쿼리 헬퍼
- **범위 (Out)**:
  - 매출 분석 페이지 자체 (Plan 10 후속)
  - 상품 분석 페이지 (Plan 11 후속)
  - 사이드바 collapse 토글 (단순화 위해)
  - 광고비 vs 매출 통합 ROAS 페이지 (별도 Plan)

## 2. 핵심 결정 (확정)

| 항목 | 값 |
|---|---|
| KPI | 8개 (4×2 그리드) |
| 사이드바 메뉴 | 5개: 홈 / 매출 / 광고 / 상품 / 설정(매체연동) |
| 사이드바 디자인 | 데스크탑 220px 고정 / 모바일 햄버거 → shadcn Sheet drawer |
| 추가 콘텐츠 | 일별 매출 7일 AreaChart + 매체별 점유율 PieChart |
| Data fetch | Server Component (page.tsx에서 한 번에 모든 KPI 쿼리). SWR 미사용 |
| 사이드바 아이콘 | lucide-react (Home, BarChart3, Megaphone, Package, Settings) |
| 매출 KPI 제외 조건 | `is_cancelled=false` 행만 |
| 광고비 합산 조건 | `ad_units.level='campaign'` 행만 (keyword 중복 방지) |
| 모바일 KPI 그리드 | 4×2 → 2×4 (모바일 grid-cols-2) |

## 3. 컴포넌트 구조

```
app/(dashboard)/brands/[brandId]/
├── layout.tsx                 # ★ 신규 — 사이드바 + main wrapper
└── page.tsx                   # ★ 본격 대시보드 (기존 단순 Card 교체)

components/dashboard/
├── sidebar.tsx                # 5 메뉴 + 모바일 햄버거 trigger ('use client')
├── home-kpi-cards.tsx         # 8 KPI 카드 (Server-renderable)
├── daily-revenue-chart.tsx    # 7일 매출 AreaChart ('use client' — Recharts)
└── mall-share-chart.tsx       # 매체별 점유율 PieChart ('use client')

components/ui/sheet.tsx        # ★ 신규 (shadcn install — 모바일 drawer)

lib/queries/home-kpis.ts       # 8 KPI + chart 데이터 조회
```

## 4. 인터페이스 & 데이터 흐름

### 4.1 `app/(dashboard)/brands/[brandId]/layout.tsx`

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
    <div className="flex">
      <Sidebar brandId={brandId} />
      <main className="flex-1 p-4 md:p-6">{children}</main>
    </div>
  )
}
```

### 4.2 `components/dashboard/sidebar.tsx`

```typescript
'use client'
import Link from 'next/link'
import { usePathname } from 'next/navigation'
import { useState } from 'react'
import { Home, BarChart3, Megaphone, Package, Settings, Menu } from 'lucide-react'
import { Sheet, SheetContent, SheetTrigger } from '@/components/ui/sheet'
import { Button } from '@/components/ui/button'
import { cn } from '@/lib/utils'

const menus = [
  { href: '', label: '홈', icon: Home },
  { href: '/ad-stats', label: '광고', icon: Megaphone },
  { href: '/orders', label: '매출', icon: BarChart3 },
  { href: '/products', label: '상품', icon: Package },
  { href: '/settings/connections', label: '설정', icon: Settings },
]

export function Sidebar({ brandId }: { brandId: string }) {
  // 데스크탑: aside 고정 / 모바일: Sheet drawer
  // pathname active 표시
}
```

### 4.3 `lib/queries/home-kpis.ts`

```typescript
import type { SupabaseClient } from '@supabase/supabase-js'

export type HomeKpis = {
  todayRevenue: number
  todayOrderCount: number
  monthRevenue: number
  avgOrderValue: number
  yesterdayAdCost: number
  thirtyDayAdCost: number
  sevenDayRoas: number      // (7일 매출 / 7일 광고비) × 100
  activeCampaignCount: number
}

export type DailyRevenuePoint = { date: string; revenue: number }
export type MallSharePoint = { mall_type: string; revenue: number; share: number }

export async function getHomeKpis(supabase: SupabaseClient, brandId: string): Promise<HomeKpis>
export async function getDailyRevenue7d(supabase: SupabaseClient, brandId: string): Promise<DailyRevenuePoint[]>
export async function getMallShare30d(supabase: SupabaseClient, brandId: string): Promise<MallSharePoint[]>
```

쿼리 구현:
- `getHomeKpis`: orders + ad_stats JOIN ad_units 합산. KST 기준 today/yesterday.
- `getDailyRevenue7d`: orders WHERE date BETWEEN D-7 AND D-1 GROUP BY date.
- `getMallShare30d`: orders WHERE date BETWEEN D-30 AND D-1 GROUP BY mall_type.

### 4.4 `page.tsx` 대시보드

```typescript
import { createServerClient } from '@/lib/supabase/server'
import { HomeKpiCards } from '@/components/dashboard/home-kpi-cards'
import { DailyRevenueChart } from '@/components/dashboard/daily-revenue-chart'
import { MallShareChart } from '@/components/dashboard/mall-share-chart'
import * as queries from '@/lib/queries/home-kpis'

export default async function HomePage({ params }) {
  const { brandId } = await params
  const supabase = await createServerClient()
  const [brand, kpis, daily, share] = await Promise.all([
    supabase.from('brands').select('id, name').eq('id', brandId).single(),
    queries.getHomeKpis(supabase, brandId),
    queries.getDailyRevenue7d(supabase, brandId),
    queries.getMallShare30d(supabase, brandId),
  ])
  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">{brand.data.name}</h1>
      <HomeKpiCards data={kpis} />
      <div className="grid gap-4 md:grid-cols-2">
        <DailyRevenueChart data={daily} />
        <MallShareChart data={share} />
      </div>
    </div>
  )
}
```

### 4.5 차트 컴포넌트

- `DailyRevenueChart`: Recharts AreaChart (XAxis date, YAxis revenue, Area type=monotone).
- `MallShareChart`: Recharts PieChart with Cell (mall_type별 색상).

## 5. KPI 정의 (확정)

| # | 이름 | 쿼리 |
|---|---|---|
| 1 | 오늘 매출 | orders.total_amount SUM WHERE date=today AND is_cancelled=false |
| 2 | 주문 건수 | orders COUNT WHERE date=today AND is_cancelled=false |
| 3 | 이번달 누적 매출 | SUM WHERE date ≥ 월초 AND is_cancelled=false |
| 4 | 평균 주문가 | 이번달 매출 / 이번달 건수 (0 division 방어 → '—') |
| 5 | 어제 광고비 | ad_stats.cost SUM WHERE date=yesterday AND ad_unit.level='campaign' |
| 6 | 30일 광고비 | SUM WHERE date ≥ D-30 AND ad_unit.level='campaign' |
| 7 | 7일 ROAS | 7일 매출 / 7일 광고비 × 100 (광고비=0 시 '—') |
| 8 | 활성 캠페인 | ad_units COUNT WHERE level='campaign' AND active=true |

## 6. 사이드바 동작

- **데스크탑** (`md:` 이상): 좌측 고정 `width: 220px`. 메뉴 5개 세로 list. 현재 path 기반 활성 표시 (배경/굵기).
- **모바일** (`md:` 미만): 사이드바 hidden. 상단 헤더에 햄버거 버튼 (Menu icon) → 클릭 → shadcn Sheet drawer (좌측 슬라이드). drawer 안에 같은 메뉴.
- **활성 path**: `pathname` 기반. 메뉴 href와 비교 (`/brands/${brandId}${menu.href}` 또는 `pathname.endsWith(menu.href)`).
- **아이콘**: lucide-react. 각 메뉴 좌측 16px 아이콘.

## 7. 데이터 흐름

```
[사용자] /brands/[brandId] 접근
   ↓
Server: brand + 3 쿼리 (KPI + daily + share) 병렬 Promise.all
   ↓
Server: HTML 한 번에 렌더링 (SWR 없음 — SSR 빠른 초기 로드)
   ↓
[클라이언트] Recharts 차트 hydrate (use client)
   ↓
[사용자 사이드바 클릭] → Next.js Link → 다음 페이지 (광고/매출 등)
```

## 8. 에러 처리

| 시나리오 | 처리 |
|---|---|
| brand 없음 | notFound() |
| orders/ad_stats 0행 | KPI 값 0 또는 '—' (0 division 시) |
| Supabase 쿼리 실패 | 페이지에 에러 카드 (500 redirect 안 함) |
| 모바일 Sheet open 실패 | shadcn 기본 동작 — 이슈 없음 |

## 9. 모바일 반응형

- KPI grid: 데스크탑 `md:grid-cols-4` (2행) → 모바일 `grid-cols-2` (4행)
- 차트 grid: 데스크탑 2열 → 모바일 1열 (자연 stack)
- 사이드바: 데스크탑 220px → 모바일 hidden + 햄버거
- 헤더는 그대로 (현재 BrandSwitcher + 로그아웃)

## 10. 파일 변경 요약

```
order-manager-saas/
├── app/(dashboard)/brands/[brandId]/
│   ├── layout.tsx                              # ★ 신규
│   └── page.tsx                                # ★ 대시보드 콘텐츠 교체
├── components/
│   ├── ui/sheet.tsx                            # ★ shadcn install
│   └── dashboard/                              # ★ 신규 디렉토리
│       ├── sidebar.tsx
│       ├── home-kpi-cards.tsx
│       ├── daily-revenue-chart.tsx
│       └── mall-share-chart.tsx
└── lib/queries/home-kpis.ts                    # ★ 신규
```

## 11. 검증 시나리오

1. **팔레오 브랜드 접근**: 사이드바 5 메뉴 + KPI 8 카드 + 차트 2개 표시. KPI에 실제 값 (오늘/이번달 매출, 광고비 등).
2. **자격증명 없는 브랜드 (아프리모)**: KPI 모두 0 또는 '—'. 차트는 빈 데이터.
3. **사이드바 네비게이션**: "광고" 클릭 → ad-stats 페이지. 사이드바 "광고" 활성 표시. "홈" 클릭 → 다시 dashboard.
4. **모바일** (브라우저 dev tools): 사이드바 햄버거 → 클릭 → Sheet drawer 슬라이드.
5. **KPI 모바일 grid**: 4×2 → 2×4 자동 전환.
6. **차트 데이터**: AreaChart는 7일치 line. PieChart는 mall_type별 비율.

## 12. 위험 + 완화

| 위험 | 완화 |
|---|---|
| Server Component에서 쿼리 다 fetch — 초기 로드 시간 | 쿼리 4개 Promise.all로 병렬. 평균 200~500ms 예상 |
| orders 행이 많음 (수만 건) | KPI는 SUM/COUNT aggregate라 Supabase 처리. count('exact') 사용 |
| ad_stats 행이 많음 | 30일치 5,000~10,000 행. ad_stats.cost SUM도 Supabase 처리 OK |
| Sheet 모바일에서 첫 클릭 후 stuck | shadcn 안정. 기본 패턴 |
| KPI mini chart 미포함 | 후속 PR로 추가 가능. 현 spec scope 외 |
| 사이드바 메뉴 활성 표시가 path 매칭 실수 | pathname.endsWith(menu.href) 또는 startsWith 사용 — 정확히 테스트 |

## 13. Plan 9 이후

- Plan 10: 매출 분석 페이지 (orders 시각화 — 광고 분석과 같은 패턴)
- Plan 11: 상품 분석 페이지 (catalog_products + orders join)
- Plan 12: 광고비 vs 매출 통합 ROAS 페이지 (orders + ad_stats join 비교)
- 사이드바 collapse 토글 (후속)
- KPI mini chart 추가 (후속)
