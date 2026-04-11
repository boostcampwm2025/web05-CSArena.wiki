# DB 성능 Baseline 측정 보고서

## 1. 개요

### 목적

부하테스트를 통해 현재 DB 쿼리 성능의 Baseline을 측정하고,
인덱스 도입 전후의 성능 차이를 정량적으로 비교하기 위한 기초 데이터를 확보한다.

### 테스트 환경

| 항목 | 스펙 |
|------|------|
| OS | macOS (Darwin, Apple Silicon) |
| Backend | NestJS 10, TypeScript, Port 4000 |
| DB | PostgreSQL 18.1 (Docker), Port 5433 |
| 모니터링 | Prometheus 9090, Grafana 3001, postgres-exporter v0.15.0 |
| 부하테스트 도구 | k6 v1.6.1 |
| 테스트 유저 | 100명 (더미 유저 분산, VU별 다른 토큰) |
| AI 채점 | Mock (GRADING_MODE=mock, 300ms 지연) |
| 인덱스 | PK/FK 자동 인덱스만 존재 (커스텀 인덱스 없음) |

### 더미데이터 규모

| 테이블 | 건수 |
|--------|------|
| round_answers | 5,000,204 |
| rounds | 2,500,101 |
| user_problem_banks | 1,000,044 |
| matches | 500,037 |
| user_tier_hisotries | 500,002 |
| users | 100,015 |
| user_statistics | 100,014 |
| category_questions | 8,521 |
| questions | 5,000 |
| categories | 54 |
| tiers | 5 |
| **총합** | **~9,714,000건** |

---

## 2. 성능 목표 (SLO)

| 지표 | 기준 | 측정 방법 |
|------|------|----------|
| API 응답시간 p95 | < 200ms | k6 `http_req_duration` |
| API 응답시간 p99 | < 500ms | k6 `http_req_duration` |
| 처리량 (RPS) | > 100 req/s | k6 `http_reqs` |
| 에러율 | < 1% | k6 `http_req_failed` |
| 슬로우 쿼리 평균 | < 50ms | pg_stat_statements `mean_exec_time` |

---

## 3. 테스트 시나리오

실제 유저 사용 패턴을 반영한 읽기 위주 시나리오:

| 시나리오 | 비중 | 엔드포인트 | DB 부하 특성 |
|----------|------|-----------|-------------|
| 리더보드 조회 | 30% | `GET /api/leaderboard?type=multi,single` | ORDER BY + JOIN (10만건) |
| 문제은행 조회 | 25% | `GET /api/problem-bank` | 필터링 + 페이지네이션 (100만건) |
| 유저 프로필 | 20% | `GET /api/users/me` | 다중 JOIN |
| 매치 히스토리 | 15% | `GET /api/users/me/match-history` | OR 조건 검색 (50만건) |
| 티어 히스토리 | 10% | `GET /api/users/me/tier-history` | user_id 필터링 (50만건) |

### k6 부하 프로필

```
VUs(동시 사용자)
 50 ┤                  ┌──────────────┐
    │         ┌────────┘              └────────┐
 30 ┤    ┌────┘                                └────┐
    │   ┌┘                                          └┐
 10 ┤  ┌┘                                            └┐
    │ ┌┘                                              └┐
  0 ┼─┘                                                └──
    0s    30s    1m30s   2m30s   3m30s   4m
         Warm-up  Normal  Peak   Sustain  Down
```

- **Warm-up** (30s): 0 → 10 VUs
- **Normal** (1m): 10 → 30 VUs
- **Peak** (1m): 30 → 50 VUs
- **Sustain** (1m): 50 VUs 유지
- **Ramp-down** (30s): 50 → 0 VUs

---

## 4. Baseline 측정 결과

### 4-1. 전체 요약

| 지표 | 결과 | 목표 | 판정 |
|------|------|------|------|
| **http_req_duration p95** | **3,760ms** | < 200ms | **FAIL** |
| **처리량 (RPS)** | **23 req/s** | > 100 req/s | **FAIL** |
| **에러율** | **0.00%** | < 1% | **PASS** |
| **총 요청 수** | 5,476 | - | - |
| **총 테스트 시간** | 4분 | - | - |

### 4-2. 엔드포인트별 응답시간

| 엔드포인트 | avg | med | p90 | p95 | max | 판정 |
|-----------|-----|-----|-----|-----|-----|------|
| **매치 히스토리** | 3,270ms | 3,140ms | 4,970ms | **5,840ms** | 8,100ms | **FAIL** |
| **리더보드** | 1,420ms | 1,330ms | 2,770ms | **3,450ms** | 5,400ms | **FAIL** |
| **문제은행** | 1,130ms | 1,030ms | 2,080ms | **2,670ms** | 5,420ms | **FAIL** |
| **프로필** | 960ms | 904ms | 1,740ms | **2,200ms** | 4,770ms | **FAIL** |
| **티어 히스토리** | 484ms | 418ms | 937ms | **1,130ms** | 3,680ms | **FAIL** |

### 4-3. 응답시간 분포 시각화

```
p95 응답시간 (ms)
 ──────────────────────────────────────────────────────────────
 매치 히스토리  ████████████████████████████████████████████████████████████  5,840ms
 리더보드      ██████████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░  3,450ms
 문제은행      ██████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  2,670ms
 프로필        █████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  2,200ms
 티어 히스토리  ███████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  1,130ms
               ──────────────────────────────────────────────────────────────
               0     500   1000   1500   2000   2500   3000   4000   5000  6000
                     ▲ 목표: 200ms
```

### 4-4. Seq Scan vs Index Scan 비율

| 테이블 | Seq Scan | Index Scan | Seq Scan % |
|--------|----------|------------|-----------|
| **category_questions** | 17,852 | 0 | **100%** |
| **user_tier_hisotries** | 8,812 | 0 | **100%** |
| **round_answers** | 5,231 | 0 | **100%** |
| **user_problem_banks** | 40,740 | 10,816 | **79%** |
| **tiers** | 92,820 | 29,946 | **76%** |
| **user_statistics** | 63,479 | 29,379 | **68%** |
| matches | 5,231 | 91,384 | 5.4% |
| users | 14,555 | 9,407,473 | 0.2% |

---

## 5. Slow Queries Top 10

`pg_stat_statements`로 수집한 쿼리별 실행 통계 (부하테스트 4분 동안):

### 요약 테이블

| 순위 | avg(ms) | 호출수 | 누적시간(초) | 쿼리 설명 | 병목 원인 |
|------|---------|--------|-------------|----------|----------|
| 1 | **1,098** | 535 | 587 | 매치 히스토리 (relations 로딩) | `matches` 50만건 OR 조건 + 13개 테이블 JOIN |
| 2 | **1,068** | 535 | 572 | 매치 히스토리 (DISTINCT) | `matches` 50만건 OR 조건 Seq Scan |
| 3 | **132** | 848 | 112 | 문제은행 목록 (필터) | `user_problem_banks` 100만건 Seq Scan |
| 4 | **127** | 848 | 108 | 문제은행 COUNT (필터) | `user_problem_banks` 100만건 Seq Scan |
| 5 | **121** | 716 | 87 | 문제은행 통계 집계 | `user_problem_banks` SUM(CASE) Seq Scan |
| 6 | **120** | 848 | 101 | 문제은행 COUNT (필터 없음) | `user_problem_banks` 100만건 Seq Scan |
| 7 | **120** | 848 | 101 | 문제은행 목록 (필터 없음) | `user_problem_banks` 100만건 Seq Scan |
| 8 | **112** | 1,031 | 116 | 멀티 리더보드 Top 100 | `user_statistics` 10만건 Seq Scan + Sort |
| 9 | **74** | 1,031 | 76 | 싱글 리더보드 Top 100 | `user_statistics` 10만건 Seq Scan + Sort |
| 10 | **64** | 2,874 | 185 | 티어 히스토리 | `user_tier_hisotries` 50만건 Seq Scan |

> 4분 테스트 동안 **Slow Queries Top 10의 DB 누적 처리 시간: ~2,045초**

### 전체 쿼리 상세

#### #1. 매치 히스토리 (relations 로딩) — avg 1,098ms

```sql
SELECT "Match"."id", "Match"."player1_id", "Match"."player2_id",
       "Match"."winner_id", "Match"."match_type", "Match"."created_at",
       -- ... 13개 테이블 LEFT JOIN (rounds, round_answers, questions,
       --     category_questions, categories, user_problem_banks 등)
FROM "matches" "Match"
LEFT JOIN "users" "player1" ON "player1"."id" = "Match"."player1_id"
LEFT JOIN "users" "player2" ON "player2"."id" = "Match"."player2_id"
LEFT JOIN "rounds" ON "rounds"."match_id" = "Match"."id"
-- ... (총 13개 JOIN)
WHERE "Match"."player1_id" = $1 OR "Match"."player2_id" = $2
ORDER BY "Match"."created_at" DESC
LIMIT 10
```

**병목**: `matches` 50만건 OR 조건 Seq Scan + 13개 테이블 LEFT JOIN으로 대량 데이터 로딩

#### #2. 멀티 리더보드 Top 100 — avg 112ms (기존 #1)

```sql
SELECT "u"."nickname" AS nickname,
       "u"."user_profile" AS "userProfile",
       "us"."tier_point" AS "tierPoint",
       "us"."win_count" AS "winCount",
       "us"."lose_count" AS "loseCount",
       "t"."name" AS tier
FROM "user_statistics" "us"
INNER JOIN "users" "u" ON "u"."id" = "us"."user_id"
INNER JOIN "tiers" "t"
  ON "t"."min_points" <= "us"."tier_point"
  AND ("t"."max_points" >= "us"."tier_point" OR "t"."max_points" IS NULL)
ORDER BY "us"."tier_point" DESC,
  CASE WHEN "us"."win_count" + "us"."lose_count" > 0
    THEN "us"."win_count" * 1.0 / ("us"."win_count" + "us"."lose_count")
    ELSE 0 END DESC,
  "us"."win_count" + "us"."lose_count" DESC
LIMIT 100
```

**병목**: `user_statistics` 10만건 Seq Scan → 메모리 Sort → 상위 100건 추출

#### #3. 문제은행 목록 (필터) — avg 132ms (기존 #4)

```sql
SELECT DISTINCT "Match"."id", "Match"."created_at"
FROM "matches" "Match"
LEFT JOIN "users" "player1" ON "player1"."id" = "Match"."player1_id"
LEFT JOIN "users" "player2" ON "player2"."id" = "Match"."player2_id"
LEFT JOIN "rounds" ON "rounds"."match_id" = "Match"."id"
LEFT JOIN "round_answers" ON "round_answers"."round_id" = "rounds"."id"
LEFT JOIN "questions" ON "questions"."id" = "rounds"."question_id"
LEFT JOIN "category_questions" ON "category_questions"."question_id" = "questions"."id"
LEFT JOIN "categories" ON "categories"."id" = "category_questions"."category_id"
LEFT JOIN "categories" "parent" ON "parent"."id" = "categories"."parent_id"
LEFT JOIN "user_problem_banks" ON "user_problem_banks"."match_id" = "Match"."id"
LEFT JOIN "questions" "pb_q" ON "pb_q"."id" = "user_problem_banks"."question_id"
LEFT JOIN "category_questions" "pb_cq" ON "pb_cq"."question_id" = "pb_q"."id"
LEFT JOIN "categories" "pb_c" ON "pb_c"."id" = "pb_cq"."category_id"
LEFT JOIN "categories" "pb_parent" ON "pb_parent"."id" = "pb_c"."parent_id"
WHERE "Match"."player1_id" = $1 OR "Match"."player2_id" = $2
ORDER BY "Match"."created_at" DESC
LIMIT 10
```

**병목**: `matches` 50만건 OR 조건 Seq Scan + 13개 테이블 LEFT JOIN

#### #4. 문제은행 COUNT (필터) — avg 127ms (기존 #3)

```sql
SELECT COUNT(DISTINCT("pb"."id")) AS "cnt"
FROM "user_problem_banks" "pb"
LEFT JOIN "questions" "q" ON "q"."id" = "pb"."question_id"
LEFT JOIN "category_questions" "cq" ON "cq"."question_id" = "q"."id"
LEFT JOIN "categories" "c" ON "c"."id" = "cq"."category_id"
LEFT JOIN "categories" "parent" ON "parent"."id" = "c"."parent_id"
WHERE "pb"."user_id" = $1
  AND "pb"."answer_status" = $2
```

**병목**: `user_problem_banks` 100만건 Seq Scan (user_id + answer_status 필터)

#### #5. 문제은행 통계 집계 — avg 121ms (기존 #7)

```sql
SELECT DISTINCT "pb"."id", "pb".*, "q".*, "cq".*, "c".*, "parent".*
FROM "user_problem_banks" "pb"
LEFT JOIN "questions" "q" ON "q"."id" = "pb"."question_id"
LEFT JOIN "category_questions" "cq" ON "cq"."question_id" = "q"."id"
LEFT JOIN "categories" "c" ON "c"."id" = "cq"."category_id"
LEFT JOIN "categories" "parent" ON "parent"."id" = "c"."parent_id"
WHERE "pb"."user_id" = $1
  AND "pb"."answer_status" = $2
ORDER BY "pb"."id" DESC
LIMIT $3 OFFSET $4
```

**병목**: `user_problem_banks` 100만건 Seq Scan → 필터 후 정렬

#### #6. 문제은행 목록 (필터 없음) — avg 120ms (기존 #5)

```sql
SELECT DISTINCT "pb"."id", "pb".*, "q".*, "cq".*, "c".*, "parent".*
FROM "user_problem_banks" "pb"
LEFT JOIN "questions" "q" ON "q"."id" = "pb"."question_id"
LEFT JOIN "category_questions" "cq" ON "cq"."question_id" = "q"."id"
LEFT JOIN "categories" "c" ON "c"."id" = "cq"."category_id"
LEFT JOIN "categories" "parent" ON "parent"."id" = "c"."parent_id"
WHERE "pb"."user_id" = $1
ORDER BY "pb"."id" DESC
LIMIT $2 OFFSET $3
```

**병목**: `user_problem_banks` 100만건 Seq Scan (user_id만 필터)

#### #7. 문제은행 COUNT (필터 없음) — avg 120ms (기존 #6)

```sql
SELECT COUNT(DISTINCT("pb"."id")) AS "cnt"
FROM "user_problem_banks" "pb"
LEFT JOIN "questions" "q" ON "q"."id" = "pb"."question_id"
LEFT JOIN "category_questions" "cq" ON "cq"."question_id" = "q"."id"
LEFT JOIN "categories" "c" ON "c"."id" = "cq"."category_id"
LEFT JOIN "categories" "parent" ON "parent"."id" = "c"."parent_id"
WHERE "pb"."user_id" = $1
```

**병목**: #5와 동일, COUNT 집계 추가

#### #8. 싱글 리더보드 Top 100 — avg 74ms (기존 #8)

```sql
SELECT COUNT(*) AS "totalSolved",
  SUM(CASE WHEN "upb"."answer_status" = 'correct' THEN 1 ELSE 0 END) AS "correctCount",
  SUM(CASE WHEN "upb"."answer_status" = 'incorrect' THEN 1 ELSE 0 END) AS "incorrectCount",
  SUM(CASE WHEN "upb"."answer_status" = 'partial' THEN 1 ELSE 0 END) AS "partialCount"
FROM "user_problem_banks" "upb"
WHERE "upb"."user_id" = $1
```

**병목**: `user_problem_banks` 100만건 Seq Scan (user_id 필터 후 집계)

#### #9. 티어 히스토리 — avg 64ms (기존 #9)

```sql
SELECT "u"."nickname" AS nickname,
       "u"."user_profile" AS "userProfile",
       "us"."exp_point" AS "expPoint",
       "us"."solved_count" AS "solvedCount",
       "us"."correct_count" AS "correctCount"
FROM "user_statistics" "us"
INNER JOIN "users" "u" ON "u"."id" = "us"."user_id"
ORDER BY "us"."exp_point" DESC,
  CASE WHEN "us"."solved_count" > 0
    THEN "us"."correct_count" * 1.0 / "us"."solved_count"
    ELSE 0 END DESC,
  "us"."solved_count" DESC
LIMIT 100
```

**병목**: #1과 동일 패턴, `exp_point` 기준 Seq Scan + Sort

#### #9. 티어 히스토리 — avg 64ms (기존 #9)

```sql
SELECT "UserTierHistory"."id", "UserTierHistory"."tier_point",
       "UserTierHistory"."updated_at", "UserTierHistory"."tier_id",
       "UserTierHistory"."user_id", "UserTierHistory"."match_id",
       "UserTierHistory"."tier_change",
       "tier"."id", "tier"."name", "tier"."min_points",
       "tier"."max_points", "tier"."icon_url"
FROM "user_tier_hisotries" "UserTierHistory"
LEFT JOIN "tiers" "tier" ON "tier"."id" = "UserTierHistory"."tier_id"
WHERE "UserTierHistory"."user_id" = $1
ORDER BY "UserTierHistory"."updated_at" DESC
```

**병목**: `user_tier_hisotries` 50만건 Seq Scan (user_id 필터)

---

## 6. EXPLAIN ANALYZE 상세 (주요 쿼리)

### 6-1. 리더보드 (avg 112ms)

```
Execution Time: 91.463 ms

Limit (rows=100)
  → Gather Merge
    → Sort (top-N heapsort, Memory: 38kB)
      → Nested Loop (rows=50,007)
        → Hash Join (rows=50,007)
          → Parallel Seq Scan on users (rows=50,007)       ← 풀스캔
          → Hash
            → Seq Scan on user_statistics (rows=100,014)    ← 풀스캔
        → Materialize
          → Seq Scan on tiers (rows=5)

Buffers: shared hit=3,074
```

**핵심**: `tier_point DESC` 정렬을 위해 **10만건을 메모리에 올려 정렬** 후 100건을 추출한다.
유저 분산 환경에서는 DB 캐시 미스가 증가하여 실제 부하테스트 시 avg 112ms까지 상승한다.

### 6-2. 문제은행 필터링 (avg 132ms)

```
Execution Time: 76.737 ms

Limit (rows=7)
  → Sort (quicksort, Memory: 25kB)
    → Gather
      → Parallel Seq Scan on user_problem_banks (rows=2)
        Filter: (user_id = $1 AND answer_status = 'incorrect')
        Rows Removed by Filter: 333,346                     ← 100만건 중 33만건 버림

Buffers: shared hit=13,512 read=780
```

**핵심**: 100만건을 풀스캔하면서 `user_id`와 `answer_status` 조건으로 필터링. **결과는 단 7건인데 33만건을 읽고 버렸다.**

---

## 7. 공통 병목 원인: 인덱스 부재

모든 Slow Query의 공통 원인은 **커스텀 인덱스 부재로 인한 Sequential Scan**이다.

```
[리더보드]
  → Seq Scan on user_statistics (100,014 rows) + Sort
  → 인덱스 없이 전체 테이블을 읽고 메모리에서 정렬

[문제은행]
  → Parallel Seq Scan on user_problem_banks (1,000,044 rows)
  → user_id + answer_status 조건임에도 풀스캔, 33만건 필터 폐기

[매치 히스토리]
  → Parallel Seq Scan on matches (500,037 rows)
  → player1_id OR player2_id 조건 + 13개 테이블 JOIN 풀스캔

[티어 히스토리]
  → Parallel Seq Scan on user_tier_hisotries (500,002 rows)
  → user_id 조건임에도 50만건 풀스캔
```

---

## 8. 개선 방안: 인덱스 도입

### 도입 예정 인덱스

| 우선순위 | 인덱스 | 대상 쿼리 | 예상 효과 |
|----------|--------|----------|----------|
| P0 | `user_statistics(tier_point DESC)` | 리더보드 (multi) | Seq Scan + Sort → Index Scan |
| P0 | `user_statistics(exp_point DESC)` | 리더보드 (single) | Seq Scan + Sort → Index Scan |
| P0 | `user_problem_banks(user_id, answer_status)` | 문제은행 전체 | 100만건 풀스캔 제거 |
| P0 | `matches(player1_id, created_at DESC)` | 매치 히스토리 | 50만건 풀스캔 제거 |
| P0 | `matches(player2_id, created_at DESC)` | 매치 히스토리 | 50만건 풀스캔 제거 |
| P1 | `user_tier_hisotries(user_id, updated_at DESC)` | 티어 히스토리 | 50만건 풀스캔 제거 |
| P1 | `users(oauth_provider, oauth_id)` | OAuth 로그인 | 매 요청 인증 최적화 |
| P1 | `user_statistics(user_id)` | 프로필 JOIN | FK Join 최적화 |
| P2 | `questions(is_active, difficulty, question_type)` | 게임 문제 선택 | 조건 검색 최적화 |
| P2 | `category_questions(category_id, question_id)` | 카테고리별 조회 | JOIN 최적화 |

---

## 9. 다음 단계

1. 인덱스 적용 후 동일 부하테스트 재실행
2. Baseline vs 인덱스 적용 후 비교 리포트 작성 (`02-index-improvement-report.md`)
3. TypeORM 엔티티에 `@Index()` 데코레이터로 인덱스 코드화
4. Grafana 대시보드 Before/After 스크린샷 첨부

---

## 부록: 테스트 재현 방법

```bash
# 1. 인프라 실행
DB_PORT=5433 docker compose up -d postgres prometheus grafana postgres-exporter

# 2. 더미데이터 삽입 (최초 1회)
docker exec -i web05-postgres psql -U postgres -d boostcamp < scripts/seed-dummy-data.sql

# 3. 백엔드 실행 (Mock 채점)
GRADING_MODE=mock DB_HOST=127.0.0.1 DB_PORT=5433 NODE_ENV=development \
  DB_USERNAME=postgres DB_PASSWORD=postgres DB_DATABASE=boostcamp \
  JWT_SECRET=local-dev-jwt-secret-key-min-32-chars \
  JWT_REFRESH_SECRET=local-dev-refresh-secret-key-min-32-chars \
  PROMETHEUS_ALLOWED_CIDRS=127.0.0.1/32,192.168.65.0/24,172.17.0.0/16 \
  pnpm --filter @web05-boostcamp/backend start:dev

# 4. 통계 리셋 (측정 전)
docker exec web05-postgres psql -U postgres -d boostcamp \
  -c "SELECT pg_stat_statements_reset();"

# 5. 부하테스트 실행
k6 run scripts/load-test.js

# 6. 느린 쿼리 확인
docker exec web05-postgres psql -U postgres -d boostcamp -c "
  SELECT round(mean_exec_time::numeric, 2) AS avg_ms,
         calls, round(total_exec_time::numeric, 0) AS total_ms,
         left(query, 120) AS query
  FROM pg_stat_statements
  WHERE calls > 5
  ORDER BY mean_exec_time DESC
  LIMIT 10;
"

# 7. Seq Scan 비율 확인
docker exec web05-postgres psql -U postgres -d boostcamp -c "
  SELECT relname, seq_scan, idx_scan,
    CASE WHEN seq_scan + idx_scan > 0
      THEN round(100.0 * seq_scan / (seq_scan + idx_scan), 1)
      ELSE 0 END AS seq_scan_pct
  FROM pg_stat_user_tables
  WHERE seq_scan + idx_scan > 0
  ORDER BY seq_scan DESC;
"
```
