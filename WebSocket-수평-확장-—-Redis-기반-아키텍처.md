 
> CSArena 실시간 1:1 퀴즈 대전 서버의 수평 확장(Scale-Out). 매칭 큐·WebSocket 이벤트 전달·크로스 인스턴스 커맨드 라우팅을 Redis로 외부화.
 
## 목차
 
- [한 줄 요약](#한-줄-요약)
- [배경](#배경)
- [최종 아키텍처](#최종-아키텍처)
- [3가지 핵심 작업](#3가지-핵심-작업)
  - [1. 매칭 큐 Redis 이관 — RedisMatchQueue](#1-매칭-큐-redis-이관--redismatchqueue)
  - [2. WebSocket 이벤트 전달 — Socket.IO Redis Adapter](#2-websocket-이벤트-전달--socketio-redis-adapter)
  - [3. 크로스 인스턴스 커맨드 — GameCommandBus](#3-크로스-인스턴스-커맨드--gamecommandbus)
- [결과](#결과)
- [주요 트레이드오프](#주요-트레이드오프)
- [관련 문서](#관련-문서)
- [후속 과제](#후속-과제)
---
 
## 한 줄 요약
 
sticky session 없이 nginx 라운드로빈으로 트래픽을 분산하면서도, **Redis(매칭 큐) + Socket.IO Redis Adapter(이벤트 브로드캐스트) + GameCommandBus(Pub/Sub RPC)** 세 겹으로 인스턴스 간 상태를 조율한다.

> 📍 본 문서의 nginx 구성(`docker-compose-multi.yml` + `nginx-multi.conf`)은 로컬 다중 인스턴스 검증용이며, 운영 환경에서는 AWS ALB가 같은 역할을 한다.
 
---
 
## 배경
 
### 문제
 
단일 Node.js 프로세스로 운영되던 Socket.IO 서버는 동시접속 증가 시 수직 확장 한계에 부딪힌다. 수평 확장을 시도하자 3가지 문제가 동시에 터졌다.
 
**문제 1. 매칭 풀 분할**
 
```
backend-1의 큐: [PlayerA]
backend-2의 큐: [PlayerB]
→ 서로의 존재 모름, 매칭 불가
```
 
**문제 2. 이벤트 전달 불가**
 
```
backend-1: server.to(socketB.id).emit('match:found')
→ socketB는 backend-2에 있어 아무 일도 안 일어남
```
 
**문제 3. 커맨드 라우팅 부재**
 
```
Player2가 submit:answer 전송 → backend-2에 도착
게임 세션은 backend-1에 있는데 backend-2는 세션이 없어 실패 응답
```
 
### 제약
 
- **sticky session 도입 불가** — 부하 불균형, 인스턴스 종료 시 연결 손실의 anti-pattern
- **게임 세션 자체는 Redis로 옮기지 않음** — 라운드당 수십~100회의 세션 I/O 발생 → 네트워크 왕복이 실시간 UX 지연으로 직접 치환됨 (의도적 설계)
---
 
## 최종 아키텍처
 
```
            [Client]
               ↓
     [nginx — 라운드로빈, sticky ✗]
               ↓ ↑
    ┌──────────┴─┴──────────┐
    ↓                       ↓
[backend-1]            [backend-2]  ... (수평 확장 가능)
    ↓ ↑                    ↓ ↑
    └────── Redis ─────────┘
             │
             ├── matchmaking:queue (Sorted Set + Lua)        ← 매칭 큐
             ├── mm:* (String/JSON)                          ← 매칭 세션 매핑
             ├── socket.io# (Pub/Sub)                        ← WebSocket 이벤트
             ├── game:commands, game:responses:* (Pub/Sub)   ← CommandBus
             └── match:lock:* (String, SETNX)                ← 매치 소유권
 
    인메모리 (인스턴스 로컬 — 의도적):
    ├── GameSession (진행 중 게임 상태)
    └── RoundTimer
```
 
---
 
## 3가지 핵심 작업
 
### 1. 매칭 큐 Redis 이관 — RedisMatchQueue
 
#### 왜
 
- 각 인스턴스의 로컬 Array에 있던 큐를 Redis Sorted Set 하나로 통합
- 모든 인스턴스가 동일한 큐를 봐야 매칭 풀 분할 문제 해소
#### 무엇
 
| 키 | 타입 | 용도 |
|---|---|---|
| `matchmaking:queue` | Sorted Set | `score=ELO`, `member=userId` |
| `matchmaking:player:{userId}` | String | `queuedAt` 타임스탬프 (TTL 300s) |
 
#### 어떻게 — Lua 스크립트로 원자적 매칭
 
"범위 탐색 + 후보 선택 + 큐 제거"를 **단일 Redis 왕복 + Lua 원자 실행**으로 처리. 이렇게 하지 않으면 두 인스턴스가 동시에 같은 플레이어를 매칭시켜 중복 처리되는 race가 발생한다.
 
```lua
-- addAndMatchScript (요약)
-- 1. 중복 체크 (메타데이터 확인까지 — stale 방지)
-- 2. 허용 ELO 범위 내 후보 ZRANGEBYSCORE
-- 3. 대기 시간 기반 허용 범위 확장 (<10s ±100, <30s ±200, 이후 ±500)
-- 4. 가장 근접 ELO 선택
-- 5. 성사 시 ZREM + DEL, 실패 시 ZADD
```
 
#### 검증
 
- 100회 parallel race 스트레스 → 중복 매칭 **0건**
- `scripts/benchmarks/websocket-multi-instance/smoke-test-redis-queue.mjs`에 13 케이스
#### 대안 비교
 
| 대안 | 탈락 사유 |
|---|---|
| MULTI/EXEC 트랜잭션 | 후보 읽기~제거 사이 race, WATCH 재시도 루프 복잡 |
| Redlock (분산 락) | 락 오버헤드, 병렬성 상실 |
| PostgreSQL Advisory Lock | DB 왕복 레이턴시, 매칭 부하가 트랜잭션 로그에 실림 |
| 앱 레벨 락 (단일 인스턴스 강제) | 수평 확장 포기 |
 
---
 
### 2. WebSocket 이벤트 전달 — Socket.IO Redis Adapter
 
#### 왜
 
`server.to(socketId).emit(...)`은 동일 Node 프로세스 내 소켓에만 도달. 다른 인스턴스에 접속한 상대에게 `match:found`·`round:ready`·`opponent:submitted` 등이 전달 안 됨.
 
#### 무엇
 
`@socket.io/redis-adapter`를 NestJS의 `useWebSocketAdapter`로 주입. 내부적으로 Redis Pub/Sub 채널(`socket.io#/ws#...`)을 생성해 emit을 모든 인스턴스에 전파.
 
```typescript
// main.ts
const redisIoAdapter = new RedisIoAdapter(app, redisHost, redisPort);
await redisIoAdapter.connectToRedis();
app.useWebSocketAdapter(redisIoAdapter);
```
 
#### 어떻게 — node-redis v4 사용 (⚠️ 주의)
 
> **ioredis로는 동작하지 않는다.** subscribe API 차이로 adapter 채널이 Redis에 생성되지 않음.
 
```
초기 구현: ioredis로 시도
  → adapter 채널 생성 안 됨
  → PUBSUB CHANNELS '*'로 확인 시 socket.io# 채널 부재
  → node-redis v4로 교체 후 정상 동작
```
 
이 경험 때문에 **애플리케이션 로직은 ioredis, Adapter는 node-redis v4**를 병행하는 이중 클라이언트 구조 채택.
 
#### 효과
 
- emit마다 Pub/Sub 1 hop 추가 (~1-6ms 실측)
- 기존 `server.to().emit()` API 변경 없이 수평 확장
- 진정한 stateless 레이어 → 인스턴스 추가/제거 자유
---
 
### 3. 크로스 인스턴스 커맨드 — GameCommandBus
 
#### 왜 (Adapter만으로 부족한 이유)
 
Adapter는 "이벤트를 **어디로 보낼지**"만 해결한다. 하지만 `submit:answer` 같은 커맨드는 **게임 세션 상태 조회가 필요한 로컬 로직**이다.
 
```
Player2 → backend-2 (WebSocket 접속)
  "submit:answer" 도착
  → backend-2의 게임 세션 조회 → 없음 (세션은 backend-1에 있음)
  → 처리 불가
```
 
게임 세션을 Redis로 옮기는 대안은 레이턴시 이유로 기각(08 문서). 대신 **커맨드 자체를 Redis Pub/Sub로 원격 인스턴스에 전달하는 Request/Reply RPC**를 구현.
 
#### 무엇 — Pub/Sub 기반 correlationId RPC
 
```
┌──────────────┐                               ┌──────────────┐
│  backend-2   │                               │  backend-1   │
│ (no session) │                               │ (has session)│
└──────┬───────┘                               └───────┬──────┘
       │ 1. submit:answer 수신                         │
       │ 2. 로컬 세션 없음                             │
       │ 3. publish game:commands                      │
       │    { correlationId, payload,                  │
       │      sourceInstance: "backend-2" }            │
       ├──────► Redis Pub/Sub ────────────────────────►│
       │                                               │ 4. sourceInstance ≠ self → 처리
       │                                               │ 5. publish
       │                                               │    game:responses:backend-2
       │◄────── Redis Pub/Sub ─────────────────────────┤
       │ 6. correlationId로 pending Promise resolve    │
       │ 7. 클라이언트에 응답                          │
```
 
#### 핵심 메커니즘
 
| 메커니즘 | 역할 |
|---|---|
| `correlationId` (UUID) | 병렬 요청들의 응답 정확 매칭 |
| Timeout (3s 기본) | 응답 없을 시 클라이언트 무한 대기 방지 |
| `sourceInstance` 검사 | 모든 인스턴스가 `game:commands` 구독하므로 self-loop 방지 |
| `INSTANCE_ID` 환경변수 | 인스턴스 식별자 (docker-compose에서 주입) |
 
#### 검증
 
- smoke test 8/8 pass, 크로스 인스턴스 RTT **~6ms** 실측
- `smoke-test-command-bus.mjs` — 병렬 5 correlationId 충돌 없음, self-loop 방지, timeout 동작
#### 관측성 — Prometheus 메트릭
 
- `game_command_forwards_total` (Counter) — 포워딩 횟수 (비율 높으면 sticky 검토 신호)
- `game_command_forward_latency_seconds` (Histogram) — Pub/Sub RTT 지연
---
 
## 결과
 
### 검증 지표
 
| 항목 | 결과 |
|---|---|
| 단위 테스트 | 210/210 pass (async 전환 회귀 없음) |
| RedisMatchQueue Lua 원자성 | 13/13 pass (100회 race 스트레스 0실패) |
| GameCommandBus Pub/Sub RPC | 8/8 pass (RTT ~6ms) |
| E2E (2 backend + nginx) | 크로스 인스턴스 매칭·이벤트 전달 모두 성사 |
### 부하 한계 (k6 측정)

  기능 검증을 넘어 실제 부하에서 어디까지 견디는지 측정. 환경 3종 × 룸 수 4단계 = 12회.

  | 환경 | ELU 한계 도달 룸 수 | 1차 병목 |
  |---|---|---|
  | 호스트 무제한 (M3 Pro 18GB) | 200 (ELU 0.96) | 이벤트 루프 |
  | cpus:1 mem:1g 제약 | 100 (ELU 0.88) | 이벤트 루프 |
  | cpus:2 mem:2g 제약 | 500 (ELU 1.00) | 이벤트 루프 |

  핵심 발견:
  - **cpus:1 → cpus:2 두 배 자원에서 한계 룸 수가 5배 이동** (superlinear). Node 단일 스레드 통념과 반대로, 두 번째 코어가 V8 GC + libuv worker pool을 분리 수용해 메인 이벤트
  루프가 사용자 코드에 집중 가능해진 효과로 해석.
  - **Redis는 12회 측정 전체에서 client_count 21 / 메모리 < 5 MiB로 일관**. 매칭 큐 + Adapter Pub/Sub + CommandBus 합산 부하가 Redis 헤드룸 매우 큼 → 본 아키텍처의 Redis 외부화
   결정이 사후 검증.
  - **submit_ack p95는 모든 부하 구간에서 14ms 이하** — 답안 제출 같은 *단발* 처리는 부하 무관, 글로벌 틱(룸 수 비례 작업)이 1차 병목임을 분리 검증.

 
### 인프라
 
- `docker-compose-multi.yml` — redis + postgres + backend-1(:4001) + backend-2(:4002) + nginx(:80)
- `nginx-multi.conf` — 라운드로빈, WebSocket upgrade 헤더, `read_timeout 3600s`
- `docker-compose-multi.override.yml` — dev 스택과 포트 충돌 회피 (5433/6380/8080)
---
 
## 주요 트레이드오프
 
| 항목 | 이점 (+) | 비용 (−) |
|---|---|---|
| Redis 상태 외부화 | 다중 인스턴스 공유, 재시작에도 상태 유지 | Redis 단일 장애점 (SPOF) → Sentinel/Cluster HA는 후속 과제 |
| sticky session 포기 | 부하 균형, 인스턴스 추가/제거 자유 | Adapter + CommandBus 구조 복잡도 증가 |
| 게임 세션 인메모리 유지 | 라운드당 수십 I/O의 레이턴시 영향 제거 | 인스턴스 크래시 시 해당 게임 중단, TTL 기반 자체 정리 필요 |
| node-redis + ioredis 병행 | 용도별 최적 라이브러리 | 커넥션 수 증가 (인스턴스당 3개), 번들 크기 |
 
---

  ## 후속 과제

  1. **Redis HA** — 현재 단일 Redis는 SPOF. Sentinel(3노드) 또는 Cluster 도입
  2. **O(n²) Lua 큐 스캔 최적화** — 큐 크기 성장 시 Redis 이벤트 루프 점유
  3. ~~**GameSession TTL + idle sweeper** — 인메모리 세션 누수 방어~~ → **완료**
  (PR #280, sweeper + catch 통합 + 메트릭)
  4. **userId 로깅 마스킹** — PII 관점, 전사 로깅 정책 필요
  5. **INSTANCE_ID 자동 할당** — ECS Task Metadata Endpoint(TaskARN, ContainerID) 활용
     (현재 운영 인프라가 ECS Fargate이므로 K8s `POD_NAME` 대신 ECS 메타데이터 사용)
  6. **클라우드 환경 부하 측정** — 본 한계 측정은 로컬 단일 호스트라 macOS
  스케줄러·다른 프로세스 영향 격리 불완전. EC2 등에서 분리 검증 필요
  7. **글로벌 틱 비용 직접 격리** — 12번에서 ELU가 1차 병목으로 추정됐지만,
  `tickRooms.size`만 변화시키며 emit 없이 순회 비용만 측정해 직접 검증
