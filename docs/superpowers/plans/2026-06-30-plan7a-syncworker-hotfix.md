# Plan 7a — sync-worker 운영 안정화 핫픽스 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans. Steps use checkbox (`- [ ]`).

**Goal:** (1) pg_cron `enqueue_token_refresh` 채널 필터 = cafe24 only (2) syncAdUnits keyword upsert 실패 시 retryable=false.

**Architecture:** 신규 migration 014 + 가상서버 adapters.js 한 줄 변경. SDD 안 함 — 직접 실행 (각 작업 5분).

**Spec:** `docs/superpowers/specs/2026-06-30-plan7a-syncworker-hotfix-design.md`

## Global Constraints

- SaaS 레포: `C:\Users\Jangkwon\Desktop\order-manager-saas`
- 가상서버 sync-worker: `/root/sync-worker/` (Plan 4~7에서 이미 deploy)
- 자동 테스트 무 — 운영자 수동 검증
- syncAdStats (cron 자동 잡)의 retryable은 변경 없음

---

### Task 1: 신규 migration 014 작성 + 커밋

**Files:**
- Create: `C:\Users\Jangkwon\Desktop\order-manager-saas\supabase\migrations\014_token_refresh_cafe24_only.sql`

**Interfaces:**
- Produces: 새 migration이 운영 SQL Editor에서 실행되면 `enqueue_token_refresh` cron이 cafe24 only로 변경됨

- [ ] **Step 1: 마이그레이션 디렉토리 마지막 번호 확인**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas\supabase\migrations
Get-ChildItem -Name | Sort-Object | Select-Object -Last 3
```

기대: `011_pg_cron_jobs.sql` 또는 그 이후. 012가 새로 추가될 다음 번호.

- [ ] **Step 2: 신규 migration 파일 작성**

`C:\Users\Jangkwon\Desktop\order-manager-saas\supabase\migrations\014_token_refresh_cafe24_only.sql` 신규 생성:

```sql
-- Plan 7a: smartstore는 client_credentials grant라 token_refresh 불필요
-- enqueue_token_refresh를 cafe24 전용으로 좁힘 (이전 011은 cafe24/smartstore 둘 다)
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

- [ ] **Step 3: 커밋 + push**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
git add supabase/migrations/014_token_refresh_cafe24_only.sql
git commit -m "fix(cron): enqueue_token_refresh를 cafe24 전용으로 좁힘 (smartstore는 refresh 불필요)"
git push
```

---

### Task 2: 가상서버 adapters.js syncAdUnits retryable=false 변경

**Files:**
- Modify: `C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker\lib\adapters.js`

**Interfaces:**
- Consumes: 기존 naverAdAdapter.syncAdUnits 구조 (Plan 7 Task 4)
- Produces: keyword upsert 실패 시 즉시 final fail (retry 없음)

- [ ] **Step 1: 변경 부분 찾기**

`server/sync-worker/lib/adapters.js`에서 다음 패턴을 grep:

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker
Select-String -Path lib/adapters.js -Pattern "ad_units \(keyword\) upsert 실패"
```

기대: 2 hit (syncAdStats + syncAdUnits 둘 다 같은 메시지). syncAdUnits 안의 hit만 변경.

- [ ] **Step 2: 변경**

syncAdUnits 안의 keyword 분기 (syncAdStats 다음에 있음). 정확한 위치는 `// syncAdUnits — Task 4에서 추가` 다음 영역, 또는 `async syncAdUnits(creds, ctx) {` 블록 안의 keyword upsert 실패 분기.

기존:
```javascript
      if (kwErr) {
        return { ok: false, error: `ad_units (keyword) upsert 실패: ${kwErr.message}`, retryable: true }
      }
```

변경 (syncAdUnits 안의 분기만):
```javascript
      if (kwErr) {
        return { ok: false, error: `ad_units (keyword) upsert 실패: ${kwErr.message}`, retryable: false }
      }
```

> syncAdStats 안의 동일 패턴은 변경 X (cron 자동 잡이라 retry 의미 있음). 두 메서드 내 위치를 정확히 구분.

- [ ] **Step 3: 로컬 syntax check**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker
node --check lib/adapters.js
```

기대: 출력 없음.

- [ ] **Step 4: 커밋 + push**

```powershell
cd C:\Users\Jangkwon\Desktop\order-manager-saas
git add server/sync-worker/lib/adapters.js
git commit -m "fix(sync-worker): syncAdUnits keyword upsert 실패 시 retryable=false (manual 잡 retry loop 차단)"
git push
```

---

### Task 3: migration 014 실행 + 가상서버 deploy (사용자)

**Files:** 외부 작업

**Interfaces:**
- Produces: 운영 환경에 이슈 1 + 이슈 2 fix 반영

- [ ] **Step 1: Supabase SQL Editor에서 migration 014 실행**

Supabase SQL Editor에서 `C:\Users\Jangkwon\Desktop\order-manager-saas\supabase\migrations\014_token_refresh_cafe24_only.sql` 내용 그대로 붙여넣고 실행.

기대: "Success. No rows returned" 2회 (unschedule + schedule).

- [ ] **Step 2: cron 정의 확인**

같은 SQL Editor에서:

```sql
SELECT jobname, schedule, command
FROM cron.job
WHERE jobname = 'enqueue_token_refresh';
```

기대: command에 `bc.channel = 'cafe24'`만 있고 'smartstore' 없음.

- [ ] **Step 3: 가상서버 adapters.js scp**

로컬 PowerShell:

```powershell
scp C:\Users\Jangkwon\Desktop\order-manager-saas\server\sync-worker\lib\adapters.js root@203.245.41.105:/root/sync-worker/lib/adapters.js
```

- [ ] **Step 4: 가상서버 pm2 reload**

가상서버 SSH:

```bash
pm2 reload sync-worker
sleep 5
pm2 logs sync-worker --lines 10 --nostream
```

기대: `sync-worker starting` 로그 + 에러 없음.

이 task는 외부 작업이라 커밋 없음.

---

### Task 4: 검증 (사용자)

**Files:** 외부 작업

**Interfaces:**
- Produces: 양 이슈 fix 동작 확인

- [ ] **Step 1: smartstore token_refresh 잡 더 이상 enqueue 안 함 (5분 대기)**

5분 대기 후 SQL Editor:

```sql
SELECT count(*), channel, status
FROM sync_jobs
WHERE job_type = 'token_refresh'
  AND created_at > now() - interval '5 minutes'
GROUP BY channel, status;
```

기대: smartstore 행 0, cafe24 행만 (만약 cafe24 자격증명 있고 expires_at IS NULL 또는 만료 임박).

- [ ] **Step 2: 옛 잔여 smartstore token_refresh pending 정리 (선택)**

```sql
DELETE FROM sync_jobs
WHERE channel = 'smartstore' AND job_type = 'token_refresh' AND status = 'pending';
```

- [ ] **Step 3: syncAdUnits retryable=false 검증 (manual ad_units 잡)**

```sql
INSERT INTO sync_jobs (brand_id, credential_id, channel, job_type, scheduled_at)
SELECT brand_id, id, channel, 'ad_units', now()
FROM brand_credentials
WHERE channel = 'naver_ad' AND status = 'active' LIMIT 1;
```

20~30분 후 결과 확인:

```sql
SELECT status, retry_count, error_message, result_summary
FROM sync_jobs
WHERE channel = 'naver_ad' AND job_type = 'ad_units'
ORDER BY created_at DESC LIMIT 3;
```

기대 (정상 완료 시): status='completed', result_summary 있음.
기대 (실패 시): status='failed', retry_count=1 (재시도 안 함).

이 task는 외부 작업이라 커밋 없음.

---

## Plan 7a 완료 기준

- [ ] migration 014 (014_token_refresh_cafe24_only.sql) 신규 작성 + 커밋
- [ ] adapters.js syncAdUnits keyword upsert retryable=false + 커밋
- [ ] Supabase SQL Editor에서 014 실행 + cron 정의 cafe24 only 확인
- [ ] 가상서버 scp + pm2 reload + 정상 로그
- [ ] 5분 후 smartstore token_refresh 잡 0개 확인
- [ ] manual ad_units 잡 결과 정상 또는 retry 없이 fail
