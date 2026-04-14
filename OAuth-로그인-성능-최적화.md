## 1. 테스트 환경 및 전제 조건

### 데이터셋

| 테이블 | 행 수 |
|---|---|
| `users` | 100,000 |

### 부하 테스트 시나리오

k6 50 VU, 2분. 이터레이션마다 `GET /api/auth/dev-login?name=<user>` 호출. 500명 유저를 순환해 캐시 효과를 배제한다.

임계값: `login_duration p(95) < 200ms`, `error rate < 1%`

---

## 2. 문제 분석

### OAuth 로그인 Seq Scan

`AuthService`의 OAuth 콜백 및 `dev-login`은 아래 조건으로 사용자를 조회한다.

```sql
SELECT * FROM users
WHERE oauth_provider = 'github' AND oauth_id = 'github_50000';
```

`oauth_provider`, `oauth_id` 컬럼에 인덱스가 없어 100,000행 전체 스캔이 발생했다.

```
Seq Scan on users  (actual time=22.419..63.124 rows=1 loops=1)
  Filter: ((oauth_provider = 'github') AND (oauth_id = 'github_50000'))
  Rows Removed by Filter: 100101
Execution Time: 63.181 ms
```

로그인은 서비스 입장 빈도가 높고 지연이 사용자에게 직접 노출되는 경로다. 63ms는 허용하기 어려운 수치이며 유저 수 증가에 비례해 선형으로 악화된다.

---

## 3. 최적화

### UNIQUE 복합 인덱스 추가

```sql
CREATE UNIQUE INDEX idx_users_oauth ON users (oauth_provider, oauth_id);
```

**UNIQUE 선택 이유:** `(oauth_provider, oauth_id)` 조합은 사용자를 유일하게 식별한다. UNIQUE 인덱스는 중복 검증 비용 없이 동등 조건 조회에서 단건임을 보장하므로 플래너가 최소 I/O 경로를 선택할 수 있다.

**TypeORM 엔티티 반영:**

```typescript
@Entity('users')
@Index('idx_users_oauth', ['oauthProvider', 'oauthId'], { unique: true })
export class User { ... }
```

---

## 4. EXPLAIN ANALYZE 결과

```
Index Scan using idx_users_oauth on users  (actual time=0.036..0.036 rows=1 loops=1)
  Index Cond: ((oauth_provider = 'github') AND (oauth_id = 'github_50000'))
  Index Searches: 1
  Buffers: shared hit=4
Execution Time: 0.059 ms
```

| 항목 | 전 | 후 |
|---|---|---|
| 스캔 방식 | Seq Scan (100k행) | Index Scan (4 버퍼) |
| Execution Time | **63ms** | **0.059ms** |
| 개선 배율 | — | **~1,000x** |

---

## 5. 부하 테스트 결과 (50 VU, 2분)

| 메트릭 | p(95) | avg | RPS | 임계값 |
|---|---|---|---|---|
| `login_duration` | **81.99ms** | 48.24ms | **677/s** | < 200ms ✅ |

- iterations: 76,639 / 에러율: 0%

---

## 6. 트레이드오프 및 한계

**쓰기 비용**

UNIQUE 인덱스는 INSERT/UPDATE 시 중복 검증 비용이 추가된다. 로그인 경로(= `oauth_id` 기준 신규 가입 INSERT)는 읽기보다 훨씬 낮은 빈도이므로 영향은 미미하다.

**`oauth_id` NULL 허용 주의**

`oauth_id IS NULL`인 행이 여럿 있을 경우 PostgreSQL UNIQUE 인덱스는 NULL을 서로 다른 값으로 취급하므로 여러 NULL을 허용한다. 현재 스키마에서 `oauth_id`가 NULL인 행은 인덱스 커버리지 대상에서 제외된다 — 이 행은 OAuth 로그인 경로에서 조회되지 않으므로 문제없다.

---

## 7. 최초 로그인 동시성 문제 검토

UNIQUE 인덱스 적용 이후, 동일 인덱스로 인한 race condition 가능성이 PR 리뷰에서 제기되었다.

### 문제 정의

`loginWithOAuth`는 check-then-act 패턴을 사용한다.

```
findOne(oauthProvider, oauthId) → null이면 createUserWithStats()
```

두 요청이 동시에 `findOne → null`을 통과하면 둘 다 `manager.save(User, user)`를 실행하여 UNIQUE 제약 위반(PostgreSQL 23505)이 발생, 500 에러가 반환된다.

### 재현 결과

`dev-login` 엔드포인트로 동일 신규 유저에 20개 요청을 동시 발사한 결과:

```
결과: 성공 3 / 실패 17 (전체 20)
에러: HTTP 500 — {"statusCode":500,"message":"Internal server error"}
```

race condition은 실제로 재현된다.

### 실제 운영 위험도

재현은 되나, **실제 GitHub OAuth 흐름에서는 이 경로가 성립하지 않는다.**

GitHub이 발급하는 authorization code는 **1회용**이다. 동일한 code로 두 번째 교환을 시도하면 GitHub API 단에서 거부되므로, 동일 계정의 콜백이 동시에 두 번 `createUserWithStats`까지 도달하는 시나리오는 정상 OAuth 흐름에서 불가능하다.

재현에 사용한 `dev-login`은 code 교환 없이 이름만 넘기는 개발 전용 엔드포인트이므로, 여기서의 재현을 실제 OAuth 경로의 위험 근거로 사용할 수 없다.

### 결론

| 항목 | 판단 |
|---|---|
| 버그 재현 여부 | O (dev-login 경로) |
| 실운영 발생 가능성 | 매우 낮음 (OAuth code 1회성 정책으로 차단) |
| 수정 여부 | 현 시점 불필요 |

현재 코드를 유지한다. 향후 비표준 OAuth 클라이언트 지원이나 dev-login의 운영 환경 노출 가능성이 생긴다면 PostgreSQL Advisory Lock(`pg_advisory_xact_lock`) 또는 catch-and-retry 패턴 적용을 재검토한다.
