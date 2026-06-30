# Plan 8 — 광고 분석 뷰 디자인 문서

> 브랜드별 광고 분석 페이지 `/brands/[brandId]/ad-stats`. KPI 카드 + 일별/광고영역별/캠페인별/키워드별 테이블 + 트렌드 모달. SWR + Recharts.

## 1. 목표 & 범위

- **목표**: 옛 order-manager 광고 분석 페이지를 SaaS 정규화 스키마(`ad_units` + `ad_stats`) 위에 재구현. 광고 sync 데이터를 다양한 관점으로 분석 (사용자 메모리: "한 번 sync → 다양한 뷰").
- **범위 (In)**:
  - 새 라우트 `app/(dashboard)/brands/[brandId]/ad-stats/page.tsx` (Server Component shell + Client interactive)
  - 컴포넌트 분리: AdStatsPage, DateRangeFilter, AdKpiCards, DailyTable, CampaignTypeTable, CampaignTable, KeywordTable, TrendChartModal
  - 데이터 쿼리 헬퍼 `lib/queries/ad-stats.ts`
  - 브랜드 페이지에 "광고" 링크/카드 추가 (사이드바 없음 — brand 메인 페이지에서 navigate)
  - 의존성 추가: `recharts`, `@radix-ui/react-dialog` (shadcn `dialog` 컴포넌트)
- **범위 (Out)**:
  - 다른 채널(Google Ads, Meta 등) 분석 — Plan 7 어댑터 추가 후 별도 Plan
  - 자동 사이드바 (Plan 1에 없는 신규 UI 컴포넌트) — 후속
  - 광고비 vs 매출 통합 ROAS 비교 — 후속 (orders 테이블 join 필요)

## 2. 핵심 결정 (확정)

| 항목 | 값 |
|---|---|
| 라우팅 | `/brands/[brandId]/ad-stats` (브랜드 페이지 내 sub-route) |
| 데이터 fetch | Client component + SWR + Supabase browser client |
| 차트 | Recharts (트렌드 모달용) |
| 기본 날짜 | 최근 7일 (D-7 ~ D-1) |
| Preset | 7일 / 30일 / 당월 / 전월 / custom |
| 표시 컴포넌트 | KPI(4) + 일별 + 광고영역별 + 캠페인별 + 키워드별 + 트렌드 모달 (옛 동일 풀세트) |
| 사이드바 | SaaS는 사이드바 없음 — brand 메인 페이지에 "광고 분석" 링크 카드 추가 |
| 메뉴 표시 조건 | 항상 표시 (자격증명 없는 브랜드는 페이지 진입 시 "광고 자격증명 미등록" 안내) |
| 모달 | shadcn `dialog` (Plan 8에서 install) |
| 모바일 | KPI 4→2열, 테이블 가로 스크롤 |

## 3. 컴포넌트 구조

```
app/(dashboard)/brands/[brandId]/
├── page.tsx                                    # ★ "광고 분석" 카드 추가
└── ad-stats/
    └── page.tsx                                # ★ 신규 — Server Component shell (auth + brand fetch + <AdStatsPage>)

components/ad-stats/                            # ★ 신규 디렉토리
├── ad-stats-page.tsx                          # 메인 client container ('use client')
├── date-range-filter.tsx                      # 날짜 input + preset 버튼 5종
├── ad-kpi-cards.tsx                           # 4 KPI 카드
├── daily-table.tsx                            # 일별 광고 성과
├── campaign-type-table.tsx                    # 광고영역별 (metadata.type 집계)
├── campaign-table.tsx                         # 캠페인별 + 검색 + 정렬 + 행클릭→모달
├── keyword-table.tsx                          # 키워드별 + 검색 + 캠페인 필터
└── trend-chart-modal.tsx                      # Recharts LineChart 모달

components/ui/dialog.tsx                        # ★ 신규 (shadcn install)

lib/queries/ad-stats.ts                         # ★ 신규 — Supabase 쿼리 함수
```

## 4. 인터페이스 & 데이터 흐름

### 4.1 `app/(dashboard)/brands/[brandId]/ad-stats/page.tsx` (Server)

```typescript
import { createServerClient } from '@/lib/supabase/server'
import { AdStatsPage } from '@/components/ad-stats/ad-stats-page'
import { notFound } from 'next/navigation'

export default async function Page({
  params,
}: { params: Promise<{ brandId: string }> }) {
  const { brandId } = await params
  const supabase = await createServerClient()
  const { data: brand } = await supabase
    .from('brands')
    .select('id, name')
    .eq('id', brandId)
    .single()
  if (!brand) notFound()

  // 자격증명 확인 (없으면 안내 페이지)
  const { count } = await supabase
    .from('brand_credentials')
    .select('id', { count: 'exact', head: true })
    .eq('brand_id', brandId)
    .eq('channel', 'naver_ad')
    .eq('status', 'active')

  return <AdStatsPage brand={brand} hasCredential={(count ?? 0) > 0} />
}
```

### 4.2 `lib/queries/ad-stats.ts` (Client에서 호출, supabase browser client 받음)

```typescript
import type { SupabaseClient } from '@supabase/supabase-js'

export type DateRange = { from: string; to: string } // YYYY-MM-DD

export type Kpis = {
  cost: number
  impressions: number
  clicks: number
  conversions: number
  conversion_revenue: number
}

export type DailyRow = Kpis & { date: string }
export type ByTypeRow = Kpis & { type: string }
export type CampaignRow = Kpis & { ad_unit_id: string; campaign_id: string; campaign_name: string; campaign_type: string }
export type KeywordRow = Kpis & { ad_unit_id: string; keyword_id: string; keyword_name: string; campaign_id: string; campaign_name: string; ad_group_name?: string }
export type TrendPoint = Kpis & { date: string }

// 광고 자격증명 있는 brand 한정 + brand_id RLS 자동 적용
export async function getKpis(supabase: SupabaseClient, brandId: string, range: DateRange): Promise<Kpis>
export async function getDaily(supabase: SupabaseClient, brandId: string, range: DateRange): Promise<DailyRow[]>
export async function getByType(supabase: SupabaseClient, brandId: string, range: DateRange): Promise<ByTypeRow[]>
export async function getCampaigns(supabase: SupabaseClient, brandId: string, range: DateRange): Promise<CampaignRow[]>
export async function getKeywords(supabase: SupabaseClient, brandId: string, range: DateRange): Promise<KeywordRow[]>
export async function getTrendByUnitId(supabase: SupabaseClient, unitId: string, range: DateRange): Promise<TrendPoint[]>
```

**구현 패턴**: ad_stats JOIN ad_units WHERE brand_id = ? AND date BETWEEN ?. campaign vs keyword 구분은 `ad_units.level`.

`getByType`: ad_units.metadata.type (Plan 7에서 `campaignTp` 저장)로 GROUP BY.

`getTrendByUnitId`: ad_stats WHERE ad_unit_id = ? AND date BETWEEN ?. ORDER BY date.

> Supabase JS는 raw SQL aggregate를 지원 안 함. 따라서 ad_stats 전체 행을 받아서 클라이언트에서 GROUP BY. 또는 future RPC. 1차는 client aggregate.

### 4.3 `AdStatsPage` (Client component)

```typescript
'use client'
import useSWR from 'swr'
import { createBrowserClient } from '@/lib/supabase/client'
import { useState } from 'react'
import * as queries from '@/lib/queries/ad-stats'

export function AdStatsPage({ brand, hasCredential }: { brand: { id: string; name: string }; hasCredential: boolean }) {
  const [range, setRange] = useState<{ from: string; to: string }>(/* D-7 ~ D-1 default */)
  const supabase = createBrowserClient()
  const swrKey = (name: string) => [name, brand.id, range.from, range.to]

  const kpis = useSWR(swrKey('kpis'), () => queries.getKpis(supabase, brand.id, range))
  const daily = useSWR(swrKey('daily'), () => queries.getDaily(supabase, brand.id, range))
  const byType = useSWR(swrKey('byType'), () => queries.getByType(supabase, brand.id, range))
  const campaigns = useSWR(swrKey('campaigns'), () => queries.getCampaigns(supabase, brand.id, range))
  const keywords = useSWR(swrKey('keywords'), () => queries.getKeywords(supabase, brand.id, range))

  if (!hasCredential) return <NoCredentialBanner brandName={brand.name} />

  return (
    <div className="space-y-6">
      <DateRangeFilter value={range} onChange={setRange} />
      <AdKpiCards data={kpis.data} isLoading={kpis.isLoading} />
      <DailyTable data={daily.data ?? []} />
      <CampaignTypeTable data={byType.data ?? []} />
      <CampaignTable data={campaigns.data ?? []} onRowClick={(unitId, name) => setTrendUnit({ id: unitId, name })} />
      <KeywordTable data={keywords.data ?? []} campaigns={campaigns.data ?? []} onRowClick={(unitId, name) => setTrendUnit({ id: unitId, name })} />
      {trendUnit && <TrendChartModal brandId={brand.id} unit={trendUnit} range={range} onClose={() => setTrendUnit(null)} />}
    </div>
  )
}
```

### 4.4 `TrendChartModal` (Recharts)

```typescript
'use client'
import { Dialog, DialogContent } from '@/components/ui/dialog'
import { LineChart, Line, XAxis, YAxis, Tooltip, CartesianGrid, ResponsiveContainer } from 'recharts'
import useSWR from 'swr'

export function TrendChartModal({ brandId, unit, range, onClose }) {
  const [metric, setMetric] = useState<'cost' | 'clicks' | 'conversions' | 'roas'>('cost')
  const supabase = createBrowserClient()
  const { data } = useSWR(['trend', unit.id, range.from, range.to],
    () => getTrendByUnitId(supabase, unit.id, range))
  return <Dialog open onOpenChange={onClose}><DialogContent>
    {/* metric tabs */}
    <LineChart data={data}>...</LineChart>
    {/* 평균/최대/최소/변화율 카드 */}
  </DialogContent></Dialog>
}
```

## 5. 데이터 흐름

```
[사용자] /brands/[brandId]/ad-stats 접근
   ↓
Server: brand 확인 + 자격증명 count → <AdStatsPage hasCredential={...}>
   ↓
Client: AdStatsPage mount → SWR 5개 동시 fetch (KPI/일별/광고영역/캠페인/키워드)
   ↓
Supabase browser client: ad_stats JOIN ad_units WHERE brand_id + date — RLS 자동 적용 (Plan 1)
   ↓
컴포넌트별 데이터 렌더링 (Card + Table + Recharts)
   ↓
사용자가 캠페인/키워드 행 클릭 → TrendChartModal open → 그 ad_unit_id로 일별 추이 fetch → Recharts LineChart
   ↓
사용자가 날짜 range 변경 → SWR key 변경 → 자동 refetch
```

## 6. 에러 처리

| 시나리오 | 처리 |
|---|---|
| 자격증명 없음 | 페이지 진입 시 안내 카드 + "매체 연동" 페이지 링크 |
| ad_units/ad_stats 데이터 없음 | "데이터 없음 — sync 수행 필요" 안내 + sync 트리거 가이드 |
| Supabase 쿼리 실패 (RLS 403, 네트워크) | useSWR.error 처리 — 카드별 error 메시지 |
| 날짜 range invalid (from > to) | 입력 시 즉시 차단 + 알림 |

## 7. 파일 변경 요약

```
order-manager-saas/
├── app/(dashboard)/brands/[brandId]/
│   ├── page.tsx                                   # 광고 분석 링크 카드 추가
│   └── ad-stats/page.tsx                          # ★ 신규
├── components/
│   ├── ui/dialog.tsx                              # ★ 신규 (shadcn install)
│   └── ad-stats/                                  # ★ 신규 8 파일
│       ├── ad-stats-page.tsx
│       ├── date-range-filter.tsx
│       ├── ad-kpi-cards.tsx
│       ├── daily-table.tsx
│       ├── campaign-type-table.tsx
│       ├── campaign-table.tsx
│       ├── keyword-table.tsx
│       └── trend-chart-modal.tsx
├── lib/queries/ad-stats.ts                        # ★ 신규
└── package.json                                   # recharts + @radix-ui/react-dialog 추가
```

## 8. 검증 시나리오

1. **자격증명 있는 브랜드 (코코엘/팔레오)**: `/brands/{id}/ad-stats` 진입 → 5 컴포넌트 렌더링 + 데이터 표시
2. **자격증명 없는 브랜드**: "광고 자격증명 미등록" 안내 카드
3. **날짜 range 변경**: preset 클릭/custom 입력 → 5 SWR 자동 refetch
4. **캠페인 행 클릭**: 트렌드 모달 open + Recharts 표시
5. **키워드 검색**: 캠페인 필터 + 키워드 텍스트 → 즉시 필터링
6. **정렬**: 캠페인/키워드 테이블 열 클릭 → asc/desc 토글
7. **모바일**: KPI 4→2열 + 테이블 가로 스크롤
8. **빈 데이터**: ad_units 없는 브랜드 → "데이터 없음" 안내

## 9. 위험 + 완화

| 위험 | 완화 |
|---|---|
| Supabase JS aggregate 미지원 → 전 행 받아 client aggregate | 7일치 데이터는 작음 (수백~수천 행). 향후 30일+ 시 RPC 도입 |
| keyword 행 많음 (수백~수천) | 캠페인 필터 + 검색으로 사용자가 좁힘. lazy load 또는 paginate 후속 |
| Recharts SSR 호환성 | 'use client' 컴포넌트로 전환 — SSR 영향 X |
| metadata.type이 모든 캠페인에 있는지 | Plan 7 운영 데이터에서 170 캠페인 모두 확인됨. type 없으면 'unknown' 라벨 |
| ad_group_name이 keyword metadata에만 — campaign metadata에는 type만 | spec OK. ad_group은 키워드 부속 정보로만 표시 |
| RLS가 brand_id 외 다른 검증 — owner_id 매칭 | Plan 1 RLS는 brand_id IN (사용자 owned brands) — auto enforced |
| Plan 6 이후 광고 분석 vs 광고 sync 코드 의존 | Plan 7 syncAdStats가 ad_units + ad_stats 일관 채움. Plan 8은 read-only |

## 10. Plan 8 이후

- 광고비 vs orders 매출 통합 ROAS 비교 (orders.total_amount 매칭) — 별도 Plan
- 다른 채널 sync (Google Ads, Meta) — Plan 7과 같은 패턴 어댑터 추가
- Plan 5b (팔레오 카페24 컷오버) — 안정 운영 1~2주 후
- 모바일 햄버거 사이드바 (필요 시 후속)
