## 배경

`ClovaClientService.callClova()`의 `fetch` 호출에 타임아웃과 재시도가 없었다.

- **타임아웃 없음**: Clova API가 응답하지 않으면 요청이 무한 대기. 게임 라운드 채점이 영구 블로킹됨.
- **재시도 없음**: 네트워크 순간 오류나 Clova 서버 일시 장애(5xx)에 즉시 실패. 채점 결과가 `createDefaultGradeResult`(오답 0점)로 대체됨.

## 적용 내용

### 구조 변경

`callClova`를 재시도 루프로 감싸고, 실제 HTTP 호출은 `fetchOnce`로 분리했다.

```
callClova()          ← 재시도 루프 (최대 MAX_RETRIES회)
  └─ fetchOnce()     ← 단일 HTTP 호출 (타임아웃 포함)
```

### 타임아웃

`AbortController`를 사용해 `TIMEOUT_MS(10초)` 초과 시 요청을 중단한다.

```typescript
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), this.TIMEOUT_MS);

const response = await fetch(url, { signal: controller.signal, ... });

clearTimeout(timeoutId); // finally 블록에서 항상 정리
```

타임아웃이 발생하면 `DOMException(AbortError)`이 던져진다. 이는 `HttpException`이 아니므로 재시도 대상이 된다.

### 재시도

```typescript
for (let attempt = 0; attempt <= MAX_RETRIES; attempt++) {
  try {
    return await this.fetchOnce(dto);
  } catch (error) {
    if (error instanceof HttpException) throw error; // 재시도 불필요
    // 네트워크 오류, 타임아웃, 5xx → 재시도
  }
}
```

**재시도하는 경우:**
- 네트워크 오류 (`TypeError: fetch failed`)
- 타임아웃 (`DOMException: AbortError`)
- Clova 서버 오류 (`5xx` → `throw new Error(...)`)
- Clova 레이트 리밋 (`429` → 코드에서 정의한 `RateLimitError`로 throw, `Retry-After` 헤더의 값을 우선 적용)

**재시도하지 않는 경우:**
- `4xx` 응답 (단, **`429`는 위와 같이 재시도**)
- 빈 응답 콘텐츠 — 동일하게 빈 응답이 반복될 가능성 높음

> 💡 `RateLimitError`는 일반 백오프(500ms→1,000ms) 대신 `Retry-After` 헤더를 ms로 환산해 사용합니다. 단, `TIMEOUT_MS(=10s)`로 클램프되어 비정상적으로 큰 지연을 만들지 않도록 보호됩니다 (`parseRetryAfterMs`).

### 설정값

| 상수 | 값 | 이유 |
|---|---|---|
| `TIMEOUT_MS` | 10,000ms | Clova HCX-007 기준 일반 채점 요청은 2~5초, 최악 8~9초. 10초면 정상 응답은 모두 수용하되 hang은 차단함 |
| `MAX_RETRIES` | 2 | 최대 3회 시도. 게임 라운드(30~60초) 내에 채점이 끝나야 하므로 무한 재시도 불가 |
| `RETRY_BASE_DELAY_MS` | 500ms | 지수 백오프(500ms → 1,000ms). 서버 부하를 분산하면서 불필요한 지연 최소화 |

**최악 시나리오 소요 시간:**
```
attempt 1: 10s (timeout)
delay:       0.5s
attempt 2: 10s (timeout)
delay:       1s
attempt 3: 10s (timeout)
총:        31.5s
```

라운드 종료 후 채점이 진행되므로 31.5초는 허용 가능한 범위다. 단, 이 시간 동안 게임 결과 화면이 지연된다.

## 트레이드오프

### 재시도 vs 빠른 실패

재시도는 일시 오류를 자동 복구하지만, 최악의 경우 채점 지연이 30초를 넘을 수 있다. 게임 특성상 플레이어가 결과를 기다리는 시간이 길어지는 UX 문제가 있다. 대안으로 빠른 실패(0회 재시도) 후 기본 채점 결과로 즉시 처리하는 방법이 있으나, AI 채점 자체가 무력화되는 빈도가 높아진다.

현재 판단: **서비스 안정성(재시도) 우선**. Clova API의 실제 장애 빈도가 높다면 재시도 횟수를 줄이거나 타임아웃을 단축하는 것을 재검토한다.

### 회로 차단기(Circuit Breaker) 미도입

Clova API가 장시간 장애 중이라면, 재시도마다 타임아웃을 기다리는 비용이 누적된다. 이를 막으려면 Circuit Breaker 패턴(실패율이 임계값을 넘으면 즉시 거부)이 필요하다. 현재는 요청 빈도가 낮고(채점은 라운드당 1회) 구현 복잡도가 높아 도입하지 않았다. 요청량이 늘거나 장애가 반복된다면 `nestjs-circuitbreaker` 등의 도입을 검토한다.
