## 배경

Redis 어댑터와 GameCommandBus(Pub/Sub) 도입으로 Socket.IO 이벤트와 게임 커맨드가 다중 인스턴스에서 라우팅되도록 개선됐다. 그러나 두 가지 핵심 컴포넌트가 여전히 단일 노드에 묶여 있었다.

**`RoundTimer` (setTimeout/setInterval 기반)**
- 페이즈 전환(`ready → question`, `question → grading`, `review → 다음 라운드`)을 담당하는 타이머가 프로세스 메모리에만 존재
- 게임을 시작한 노드가 크래시하면 타이머가 사라져 게임이 현재 페이즈에서 영구 정지
- 두 플레이어는 재접속해도 상태를 벗어나지 못함

**`MatchPersistenceService` (in-process 재시도)**
- 매치 결과 DB 저장이 실패하면 최대 5회 지수 백오프로 재시도하는 구조
- 재시도 도중 노드가 재시작되면 상태가 사라져 데이터 유실
- 실제로 코드에 `데이터 유실 가능성 있음` 주석이 남아 있던 상태

## 적용 내용

### 패키지

```
bullmq ^5.76.0
@nestjs/bullmq ^11.0.4
```

### 큐 구성

| 큐 | 용도 |
|---|---|
| `round-timer` | 페이즈 타임아웃 delayed job |
| `match-persistence` | 매치 결과 저장 재시도 |

`BullModule.forRootAsync`로 기존 Redis 연결(`REDIS_HOST`, `REDIS_PORT`)을 재사용한다.

---

### RoundTimer: BullMQ delayed job으로 전환

**이전 구조:**

```typescript
// 콜백 클로저를 setTimeout으로 실행
this.roundTimer.startReadyCountdown(roomId, duration, () => {
  void this.phaseQuestion(roomId);
});
```

**변경 후:**

```typescript
// BullMQ delayed job 스케줄링 (jobId로 중복 방지)
await this.roundTimer.startReadyCountdown(roomId, duration);

// BullMQ job이 만료되면 워커에서 처리
// RoundTimerWorker.process() → roundProgression.handleTimerExpired(roomId, phase)
```

결정론적 jobId(`phase:ready:{roomId}`, `phase:question:{roomId}`, `phase:review:{roomId}`)를 사용한다. 동일 roomId가 재스케줄되면 기존 job을 먼저 제거하고 추가해 중복 실행을 막는다.

**워커 처리 흐름:**

```
BullMQ job 만료
       ↓
RoundTimerWorker.process()
       ↓
로컬에 게임 세션 있음? ──Yes──▶ handleTimerExpired(roomId, phase) 직접 실행
       │No
       ▼
commandBus.forward({ type: 'phase_timeout', roomId, userId: '', payload: { phase } })
       ↓
모든 인스턴스 수신 → 세션 보유 인스턴스만 처리
```

세션이 없는 워커에서 job이 실행되더라도 GameCommandBus가 올바른 인스턴스로 라우팅하므로 어느 노드에서 타이머가 만료되든 게임이 정상 진행된다.

**tick interval은 유지:**  
`startTickInterval`(클라이언트 UI 카운트다운)은 in-process setInterval을 그대로 유지한다. 틱은 게임 진행 로직에 영향을 주지 않아 노드 크래시 시 틱이 멈춰도 BullMQ가 페이즈 전환을 보장하므로 게임 자체는 정상 종료된다.

**job 취소:**  
두 플레이어가 타임아웃 전에 모두 제출하면 `clearQuestionTimer(roomId)` 호출 시 BullMQ의 delayed 상태인 job을 제거한다. job이 이미 실행됐다면 제거 요청은 무시된다(멱등).

---

### MatchPersistenceService: BullMQ persistent queue로 전환

**이전 구조:**

```typescript
for (let attempt = 1; attempt <= MAX_RETRIES; attempt++) {
  try {
    await this.connection.transaction(...); // DB 저장
    return eloChanges;
  } catch {
    await delay(backoff); // in-process 대기
  }
}
// 모두 실패 → "데이터 유실 가능성 있음" 로그
```

**변경 후:**

```typescript
// 1차 시도 (동기 경로) → ELO 변화량 즉시 반환 가능
try {
  return await this.executeTransaction(snapshot, finalResult);
} catch (error) {
  // 재시도 불가 오류(NonRetryableError, HttpException)는 즉시 종료
  // 그 외 → BullMQ에 등록
  await this.enqueueRetry(snapshot, finalResult);
  return null;
}
```

1차 시도가 성공하면 ELO 변화량을 즉시 `match:end` 이벤트에 포함해 전송하는 기존 동작을 유지한다. 1차 실패 시에는 `tierPointChange: 0`으로 이벤트를 발송하고, 재시도는 백그라운드에서 계속된다.

**SessionSnapshot 직렬화:**

게임 세션(`GameSession`)은 in-memory 객체이므로 노드 재시작 후에는 사라진다. 재시도 job에는 세션 데이터를 직렬화한 `SessionSnapshot`을 payload로 담아 Redis에 저장한다.

```typescript
// GameSession.rounds: Map<number, RoundData>  →  직렬화 불가
// SessionSnapshot.rounds: SerializedRoundData[]  →  JSON 직렬화 가능
private createSnapshot(session: GameSession): SessionSnapshot {
  return {
    ...
    rounds: Array.from(session.rounds.values()).map((round) => ({
      roundNumber: round.roundNumber,
      questionId: round.questionId,
      questionType: round.question?.questionType ?? null, // entity 대신 필요한 필드만
      submissions: round.submissions,
      result: round.result,
    })),
  };
}
```

BullMQ 워커(`MatchPersistenceWorker`)는 payload의 스냅샷으로 트랜잭션을 실행하므로 원본 세션이 없어도 재시도가 가능하다.

**BullMQ job 옵션:**

```typescript
{
  jobId: `save-match:${snapshot.roomId}`, // deterministic jobId로 중복 큐잉 방지
  attempts: 5,
  backoff: { type: 'exponential', delay: 1000 }, // 1s → 2s → 4s → 8s → 16s
  removeOnComplete: true,
  removeOnFail: false,  // 최종 실패 job은 Redis에 보존 (수동 확인 가능)
}
```

---

### Match 저장 DB 멱등성 (INSERT ON CONFLICT DO NOTHING)

**배경:**

BullMQ는 at-least-once 전달을 보장한다. 즉, 워커가 `executeTransaction()`으로 DB 커밋을 완료한 뒤 BullMQ에 완료 신호(ACK)를 보내기 전에 프로세스가 재시작되면, 해당 job을 다시 처리하게 된다. 이 경우 `insertMatch()`가 중복 실행되어 ELO가 두 번 계산된다.

`jobId: save-match:{roomId}` 설정으로 동일 roomId에 대한 중복 job 큐잉은 막을 수 있지만, **이미 처리 중(active)인 job의 재처리**는 jobId로 막을 수 없다.

**해결:**

`Match` 테이블에 `room_id VARCHAR(100) UNIQUE` 컬럼을 추가하고, `insertMatch()`에 `INSERT ... ON CONFLICT DO NOTHING`을 적용했다.

```sql
-- 스키마 변경 (nullable: 싱글플레이·시드는 roomId 없음)
ALTER TABLE matches ADD COLUMN room_id VARCHAR(100) UNIQUE;
```

**`roomId`를 nullable로 설계한 이유:**

`room_id`는 멀티플레이 BullMQ 재시도 경로의 멱등성 키다. 싱글플레이(`single-play.service.ts`)와 시드(`problem-bank-seed.service.ts`)는 재시도 큐를 사용하지 않으므로 `room_id`가 불필요하다. `NOT NULL`로 선언하면 이 두 경로에서 DB 제약 위반이 발생한다.

PostgreSQL의 UNIQUE 제약은 NULL 값을 다수 허용하므로(`NULL ≠ NULL`), nullable로 설정해도 멀티플레이 매치 간 중복 방지 동작에 영향이 없다.

```typescript
// insertMatch() 변경 후
const result = await manager
  .createQueryBuilder()
  .insert()
  .into(Match)
  .values({ roomId: snapshot.roomId, ... })
  .orIgnore()                // ON CONFLICT DO NOTHING
  .returning('id')
  .execute();

const generated = result.generatedMaps[0];

if (!generated) {
  return null; // 이미 저장된 매치 → 이하 INSERT 전체 skip
}
```

**처리 흐름:**

```
BullMQ 워커 재처리
       ↓
insertMatch() 실행
       ↓
generatedMaps 비어있음? ──Yes──▶ null 반환 → Round/ELO 계산 skip (멱등)
       │No
       ▼
정상 삽입 → Round, RoundAnswer, ELO 계산 진행
```

`executeTransaction()`이 `matchId === null`을 받으면 경고 로그 후 즉시 반환한다. ELO 재계산이 없으므로 중복 레이팅 변동이 발생하지 않는다.

## 트레이드오프

### 틱 연속성 미보장

노드 크래시 시 `round:tick` 이벤트가 일시 중단된다. 클라이언트 타이머 UI가 멈추지만, BullMQ 페이즈 전환 job이 만료되면 게임은 정상 진행되고 다음 페이즈의 틱이 재개된다. UX 저하가 있으나 게임 결과에는 영향 없다.

틱 연속성까지 보장하려면 BullMQ repeatable job을 사용하거나 `endAt` 타임스탬프를 Redis에 저장해 재접속 시 복원해야 한다. 현재는 구현 복잡도 대비 효과가 낮다고 판단해 보류했다.

### 1차 실패 시 ELO 표시 누락

1차 DB 저장이 실패하면 `tierPointChange: 0`으로 `match:end`가 전달된다. 재시도가 성공해도 클라이언트에 ELO 변화량을 사후 통보하는 메커니즘이 없어 플레이어가 변경된 ELO를 프로필 페이지를 새로 열기 전까지 확인하지 못한다.

1차 DB 저장 실패 자체가 비정상 상황이고 빈도가 낮다고 가정해 현재 트레이드오프를 수용했다. DB 장애 빈도가 높다면 WebSocket 재알림 이벤트를 추가하는 방향을 검토한다.

### GameSessionManager는 여전히 in-memory

BullMQ 워커가 세션을 찾지 못하면 GameCommandBus를 통해 포워딩하는 구조다. 세션 보유 인스턴스가 크래시한 경우에는 포워딩도 실패한다(3초 timeout 후 warn 로그). 이 경우 게임이 복구되지 않는다.

근본적인 해결은 `GameSessionManager`를 Redis로 이관하는 것이다. 현재는 세션 전체를 Redis에 직렬화·역직렬화하는 비용과 동시 수정 문제를 고려해 별도 작업으로 분리했다.
