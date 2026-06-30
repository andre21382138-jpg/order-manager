# Plan 7a — sync-worker 운영 안정화 핫픽스 디자인

> 2026-06-30 운영 중 발견된 2개 이슈 동시 처리. (1) smartstore token_refresh 잡 노이즈 제거 (2) syncAdUnits keyword upsert 실패 시 retry loop 차단.

## 1. 이슈 1 — smartstore token_refresh 노이즈

**현상**: pg_cron `enqueue_token_refresh` (5분 주기)가 smartstore 자격증명에도 잡 enqueue. worker가 매번 `method refreshToken not implemented` skip. smartstore는 client_credentials grant라 refresh 없음.

**원인**: `supabase/migrations/011_pg_cron_jobs.sql`의 WHERE에 `channel IN ('cafe24', 'smartstore')` — smartstore 포함됨.

**Fix**: WHERE를 `channel = 'cafe24'`로 좁힘.

**위치**: SaaS 레포 `supabase/migrations/`에 신규 migration 추가 (012) + Supabase SQL Editor에서 한 번 실행.

## 2. 이슈 2 — syncAdUnits fetch failed retry loop

**현상**: Plan 7 manual ad_units 잡이 keyword upsert 단계에서 fetch failed (Supabase 일시 끊김) → retryable=true → 동일 잡 무한 retry (20분 단위 × 다회). 큐 막음.

**원인**: `server/sync-worker/lib/adapters.js`의 `naverAdAdapter.syncAdUnits`가 keyword upsert 실패를 retryable=true로 반환. ad_units는 manual 잡이라 cron 자동 재시도 안 함 — retry 의미 없음.

**Fix**: syncAdUnits의 keyword upsert 실패 시 retryable=false. syncAdStats (cron 자동 잡)는 retryable=true 유지.

**위치**: 가상서버 `/root/sync-worker/lib/adapters.js` 한 줄.

## 3. 핵심 결정 (확정)

| 항목 | 값 |
|---|---|
| 이슈 1: 새 migration 파일 vs SQL Editor 직접 | 둘 다 — migration 파일로 versioning + SQL Editor에서 1회 실행 |
| 이슈 1 변경 | `enqueue_token_refresh` WHERE → `channel = 'cafe24'` |
| 이슈 2 변경 | `naverAdAdapter.syncAdUnits` 의 keyword upsert 실패: retryable=true → false |
| syncAdStats (cron) | 변경 없음 (retryable 유지 — cron 자동 잡이라 retry 유의미) |
| 이슈 2 campaign upsert 실패 | 그대로 retryable=true 유지 (campaign이 먼저, 실패 시 keyword 미실행 — 큰 손실 없음) |

## 4. 컴포넌트 변경

### 4.1 SaaS 레포 신규 migration

`order-manager-saas/supabase/migrations/012_token_refresh_cafe24_only.sql`:

```sql
-- Plan 7a: smartstore는 client_credentials grant라 token_refresh 불필요
-- enqueue_token_refresh를 cafe24 전용으로 좁힘
SELECT cron.unschedule('enqueue_token_refresh');

SELECT cron.schedule(
  'enqueue_token_refresh',
  '*/5 * * * *',
  $$
  INSERT INTO sync_jobs (brand_id, credential_id, channel, job_type, scheduled_at)
  SELECT bc.brand_id, bc.id, bc.channel, 'token_refresh', now()
  FROM brand_credentials bc
  WHERE bc.channel = 'cafe24'
    AND bc.status = 'active'
    AND (
      bc.metadata->>'expires_at' IS NULL
      OR (bc.metadata->>'expires_at')::timestamptz < now() + interval '30 minutes'
    )
  $$
);
```

### 4.2 가상서버 adapters.js

`server/sync-worker/lib/adapters.js`의 `naverAdAdapter.syncAdUnits` 안 keyword upsert 분기:

기존:
```javascript
if (kwErr) {
  return { ok: false, error: `ad_units (keyword) upsert 실패: ${kwErr.message}`, retryable: true }
}
```

변경:
```javascript
if (kwErr) {
  return { ok: false, error: `ad_units (keyword) upsert 실패: ${kwErr.message}`, retryable: false }
}
```

campaign upsert 실패 분기는 변경 안 함.

## 5. 검증 시나리오

1. **migration 적용**: SQL Editor에서 012_*.sql 실행 → `SELECT * FROM cron.job WHERE jobname='enqueue_token_refresh';` 확인 — command에 `channel = 'cafe24'`만 있어야 함.
2. **smartstore token_refresh 잡 멈춤**: 5분 후 sync_jobs 확인 → 새 smartstore/token_refresh 잡 없음.
3. **cafe24 token_refresh는 정상**: cafe24 자격증명 만료 임박 또는 expires_at IS NULL 행이 있으면 cafe24/token_refresh 잡 enqueue.
4. **syncAdUnits retryable=false 검증**:
   - manual ad_units 잡 enqueue
   - 만약 upsert 실패 시 sync_jobs.status='failed' (retry_count > 1 안 됨)
   - 또는 정상 완료 시 status='completed'

## 6. 파일 변경 요약

```
order-manager-saas/
├── supabase/migrations/012_token_refresh_cafe24_only.sql     # ★ 신규
└── server/sync-worker/lib/adapters.js                       # ★ 한 줄 변경
```

가상서버 sync-worker는 4.2 반영 후 scp + reload.

## 7. 위험

| 위험 | 완화 |
|---|---|
| smartstore 만료 누락 (만약 미래 smartstore가 refresh 필요해진 경우) | smartstore는 SELF type client_credentials라 refresh 없음. 만약 변경되면 migration 재롤백 가능 |
| 이슈 1 migration이 cron.unschedule 실패 (이름 없음) | unschedule이 NOTICE만 발생, 에러 X. 안전 |
| 이슈 2 keyword upsert가 일시 fetch error에 너무 민감 | ad_units는 manual 잡이라 사용자가 재시도. 무한 retry보다 명시적 fail이 운영 가시성 ↑ |

## 8. Plan 7a 이후

- 광고 분석 뷰 (별도 Plan)
- Plan 5b (팔레오 카페24 컷오버, 1~2주 안정 후)
