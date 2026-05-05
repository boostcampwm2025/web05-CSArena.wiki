# WebSocket 도입 근거 문서

## 1. 배경 (Background)

본 프로젝트는 CS 지식 배틀 게임으로, 실시간 매칭 및 게임 진행이 핵심 기능입니다. 게임 특성상 다음과 같은 실시간 통신 요구사항이 있습니다:

- **실시간 매칭 시스템**: 사용자 간 매칭 대기 및 성사
- **게임 상태 동기화**: 타이머, 라운드 진행, 게임 Phase 관리
- **양방향 데이터 전송**: 서버→클라이언트(상태 전송), 클라이언트→서버(정답 제출)
- **저지연 통신**: 사용자 경험을 위한 빠른 응답 시간 필요

## 2. 비교 분석

### 2.1 HTTP Polling

**개념**
- 클라이언트가 일정 주기로 서버에 HTTP 요청을 보내 데이터를 조회하는 방식

**장점**
- 구현이 간단하고 직관적
- 기존 HTTP 인프라 활용 가능
- 디버깅이 용이함

**단점**
- **심각한 서버 부하**: 1초당 수십~수백 개의 요청 발생
  - 예: 1000명의 동시 사용자 × 1초당 1회 요청 = 1000 req/s
- **실시간성 부족**: 폴링 주기에 따라 지연 발생 (100ms 주기라도 평균 50ms 지연)
- **네트워크 비용**: 매 요청마다 HTTP 헤더 오버헤드 (평균 500-800 bytes)
- **배터리 소모**: 모바일 환경에서 지속적인 요청으로 배터리 소모 증가

**적용 불가 사유**
```
타이머 동기화 요구사항: 1초 이하의 정밀도 필요
→ 100ms 주기 폴링 시: 10 req/s per user
→ 100명 동시 접속: 1000 req/s
→ 서버 부하 및 비용 급증, MVP 단계에서 비현실적
```

### 2.2 Long Polling

**개념**
- 클라이언트가 서버에 요청을 보내고, 서버는 데이터가 있을 때까지 응답을 지연시키는 방식
- 응답 후 클라이언트가 즉시 새로운 요청을 보냄

**장점**
- 일반 Polling보다 서버 부하 감소
- HTTP 기반으로 방화벽/프록시 통과 용이

**단점**
- **연결 관리 복잡성**: 타임아웃, 재연결 로직 필요
- **양방향 통신 한계**: 클라이언트→서버 메시지 전송 시 별도 요청 필요
- **서버 리소스 점유**: 대기 중인 요청이 서버 연결을 점유함
- **순차적 메시지 처리**: 서버→클라이언트 메시지를 순차적으로만 받을 수 있음

**적용 불가 사유**
```
게임 중 빈번한 양방향 통신 필요
→ 정답 제출(client→server)과 상태 업데이트(server→client)가 동시 발생
→ Long Polling으로는 두 방향의 실시간 통신 구현 복잡
→ 타이머 동기화와 사용자 액션을 동시에 처리하기 어려움
```

### 2.3 Server-Sent Events (SSE)

**개념**
- HTTP를 통해 서버에서 클라이언트로 단방향 실시간 데이터 스트리밍
- EventSource API 사용

**장점**
- HTTP 기반으로 구현 간단
- 자동 재연결 기능 내장
- 텍스트 기반으로 디버깅 용이
- 방화벽/프록시 친화적

**단점**
- **단방향 통신만 지원**: 서버→클라이언트만 가능
- **클라이언트→서버 통신**: 별도 HTTP POST 요청 필요
- **브라우저 연결 제한**: 브라우저당 최대 6개 연결 제한 (HTTP/1.1)
- **바이너리 데이터 미지원**: 텍스트 기반으로만 전송 가능

**적용 불가 사유**
```
CS 배틀 게임 특성상 양방향 통신 필수:
1. 서버→클라이언트: 타이머, 상대 점수, 게임 상태
2. 클라이언트→서버: 정답 제출, 라운드 준비 확인

SSE는 1번만 지원하므로, 2번은 별도 HTTP 요청 필요
→ 게임 중 정답 제출마다 새로운 HTTP 연결 생성
→ 지연 증가 및 복잡성 증가로 사용자 경험 저하
```

### 2.4 WebSocket ✅ (선택)

**개념**
- TCP 기반의 전이중(Full-Duplex) 양방향 통신 프로토콜
- HTTP 핸드셰이크 후 WebSocket 프로토콜로 업그레이드

**장점**
- **양방향 통신**: 서버↔클라이언트 동시 메시지 전송 가능
- **저지연**: 핸드셰이크 후 헤더 오버헤드 최소화 (2-14 bytes)
- **실시간성**: 이벤트 기반으로 즉시 메시지 전송
- **연결 지속**: 한 번의 연결로 지속적인 통신
- **바이너리 지원**: 텍스트와 바이너리 데이터 모두 전송 가능

**단점**
- HTTP보다 구현 복잡도 높음
- 연결 상태 관리 필요 (재연결, 하트비트)
- 일부 프록시/방화벽에서 차단 가능성

**적용 가능 근거**
```
1. NestJS + Socket.IO 조합으로 구현 난이도 완화
   - @nestjs/websockets, @nestjs/platform-socket.io 패키지 활용
   - 데코레이터 기반 간결한 구현: @WebSocketGateway, @SubscribeMessage

2. Socket.IO의 추가 기능 활용
   - 자동 재연결 (Auto-reconnection)
   - 룸(Room) 기반 그룹 통신 (매칭된 플레이어 간 통신)
   - 브로드캐스팅 지원
   - Fallback 지원 (WebSocket 불가 시 Long Polling으로 자동 전환)
```

## 3. 기술 비교표

| 항목 | HTTP Polling | Long Polling | SSE | WebSocket |
|------|-------------|--------------|-----|-----------|
| **실시간성** | ❌ 낮음 (주기 의존) | ⚠️ 보통 | ✅ 높음 | ✅ 매우 높음 |
| **양방향 통신** | ⚠️ 별도 요청 필요 | ⚠️ 별도 요청 필요 | ❌ 불가 | ✅ 완전 지원 |
| **서버 부하** | ❌ 매우 높음 | ⚠️ 보통 | ✅ 낮음 | ✅ 매우 낮음 |
| **네트워크 효율** | ❌ 낮음 | ⚠️ 보통 | ✅ 높음 | ✅ 매우 높음 |
| **구현 복잡도** | ✅ 낮음 | ⚠️ 보통 | ✅ 낮음 | ⚠️ 보통 (Socket.IO 사용 시 ✅) |
| **타이머 동기화** | ❌ 불가 | ❌ 어려움 | ⚠️ 가능 (클라이언트 보정) | ✅ 용이 |
| **게임 상태 관리** | ❌ 어려움 | ❌ 어려움 | ⚠️ 가능 | ✅ 용이 |
| **확장성** | ❌ 나쁨 | ⚠️ 보통 | ✅ 좋음 | ✅ 매우 좋음 |
| **브라우저 지원** | ✅ 완벽 | ✅ 완벽 | ✅ 완벽 (IE 제외) | ✅ 완벽 |

## 4. WebSocket 선택 근거

### 4.1 양방향 통신의 필수성

CS 지식 배틀 특성상 다음과 같은 양방향 통신이 필수적입니다:

**서버 → 클라이언트**
- 매칭 완료 알림 (`match:found`)
- 타이머 업데이트 (실시간 동기화)
- 게임 Phase 변경 (대기, 문제, 답변, 결과)
- 상대방 점수 업데이트
- 라운드 진행 상태

**클라이언트 → 서버**
- 매칭 요청 (`match:enqueue`)
- 매칭 취소 (`match:dequeue`)
- 정답 제출
- 라운드 준비 확인
- 연결 상태 유지 (heartbeat)

SSE는 단방향이므로 클라이언트→서버 메시지마다 별도 HTTP 요청이 필요하며, 이는 지연을 증가시키고 사용자 경험을 저하시킵니다.

### 4.2 타이머 실시간 동기화 용이성

게임의 핵심 기능인 타이머 동기화는 다음을 요구합니다:

- **정밀도**: 1초 이하의 정확한 타이머 동기화
- **일관성**: 모든 플레이어에게 동일한 시간 표시
- **저지연**: 서버 시간과 클라이언트 시간의 차이 최소화

WebSocket은 양방향 저지연 통신으로 서버 타이머를 클라이언트에 실시간으로 전송할 수 있으며, 필요 시 클라이언트의 시간 보정 요청도 즉시 처리할 수 있습니다.

```typescript
// 구현 예시 (matchmaking.gateway.ts:79-101)
setImmediate(() => {
  this.server.in([player1Session.socketId, player2Session.socketId])
    .socketsJoin(match.roomId);

  this.server.to(player1Session.socketId).emit('match:found', {
    opponent: player2Session.userInfo,
  });

  this.matchService.startGame(
    match.roomId,
    match.player1, player1Session.socketId, player1Session.userInfo,
    match.player2, player2Session.socketId, player2Session.userInfo,
    this.server,
  );
});
```

### 4.3 기술 부채 방지

MVP 단계에서 Polling이나 SSE로 시작할 경우:

1. **초기 구현**: Polling 또는 SSE로 빠르게 구현
2. **성능 이슈 발견**: 서버 부하, 지연, 양방향 통신 문제
3. **리팩토링 필요**: WebSocket으로 전면 재작성
   - API 스펙 변경
   - 클라이언트/서버 코드 전체 수정
   - 상태 관리 로직 재설계
   - 추가 테스트 및 디버깅

**초기 투자 vs 기술 부채 비교**
- WebSocket 초기 구현: +2-3일 투자
- 추후 리팩토링 비용: 5-7일 + 버그 수정 + 테스트

**결론**: MVP 단계에서 WebSocket을 선택하여 추후 리팩토링 비용을 사전 방지

### 4.4 구현 용이성 (NestJS + Socket.IO)

NestJS는 WebSocket을 일급 시민(First-class Citizen)으로 지원합니다:

**프레임워크 지원**
```typescript
// 패키지 (package.json:25-27, 31)
"@nestjs/websockets": "^10.4.20"
"@nestjs/platform-socket.io": "^10.4.20"
"socket.io": "^4.8.1"
```

**간결한 구현**
```typescript
// matchmaking.gateway.ts
@WebSocketGateway({ namespace: '/ws', cors: true })
export class MatchmakingGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server: Server;

  // 연결 처리 (matchmaking.gateway.ts:25-39)
  handleConnection(client: Socket): void {
    // 자동으로 호출됨
  }

  // 메시지 처리 (matchmaking.gateway.ts:41-109)
  @SubscribeMessage('match:enqueue')
  handleMatchEnqueue(@ConnectedSocket() client: Socket) {
    // 데코레이터 기반 간결한 구현
  }

  // 연결 해제 처리 (matchmaking.gateway.ts:136-147)
  handleDisconnect(client: Socket): void {
    // 자동 정리
  }
}
```

**Socket.IO의 추가 이점**
- **Room 기능**: 매칭된 플레이어를 그룹화하여 효율적으로 메시지 전송
- **Namespace**: 매칭/게임 로직을 네임스페이스로 분리 (`/ws`)
- **자동 재연결**: 네트워크 끊김 시 자동 재연결 시도
- **브라우저 호환성**: WebSocket 미지원 환경에서 자동 Fallback

### 4.5 확장성 고려

향후 기능 확장 시 WebSocket 기반 아키텍처의 이점:

**현재 구현**
- 1:1 매칭 시스템
- 실시간 게임 진행

**확장 가능 시나리오**
- 팀전 모드 (2:2, 3:3)
- 관전 모드 (실시간 게임 관전)
- 채팅 기능 (게임 내 채팅)
- 리더보드 실시간 업데이트
- 알림 시스템 (친구 초대, 게임 시작 알림)

모든 시나리오에서 WebSocket은 추가 인프라 없이 기능 확장이 가능합니다.

## 5. 위험 요소 및 완화 방안

### 5.1 연결 끊김 처리

**위험**: 네트워크 불안정으로 연결 끊김

**완화 방안**
- Socket.IO 자동 재연결 기능 활용
- 클라이언트 측 재연결 로직 구현
- 서버 측 세션 복원 메커니즘 (matchmaking-session-manager.ts)

### 5.2 확장성 (동시 접속자 증가)

**위험**: 대규모 트래픽 시 단일 서버 한계

**완화 방안** (추후 고려)
- Redis Adapter를 통한 수평 확장
- Load Balancer의 Sticky Session 설정
- 서버리스 WebSocket (AWS API Gateway, Socket.IO on Redis)

### 5.3 디버깅 복잡도

**위험**: HTTP보다 디버깅 어려움

**완화 방안**
- Socket.IO Admin UI 활용
- 상세한 로깅 (연결, 메시지, 에러)
- 개발 환경에서 메시지 덤프 기능

## 6. 결론

**WebSocket 선택 이유 요약**

1. ✅ **양방향 통신 필수**: CS 배틀 게임 특성상 서버↔클라이언트 양방향 실시간 통신 필수
2. ✅ **타이머 동기화 용이**: 저지연, 고정밀도 타이머 동기화 가능
3. ✅ **기술 부채 방지**: MVP 단계에서 WebSocket 도입으로 추후 리팩토링 비용 절감
4. ✅ **구현 용이성**: NestJS + Socket.IO 조합으로 구현 난이도 완화
5. ✅ **성능 우수**: Polling 대비 10배 이상 효율적인 대역폭 사용
6. ✅ **확장성**: 추후 기능 확장 시 아키텍처 변경 없이 기능 추가 가능

**대안 기술 대비 우위**
- HTTP Polling: 서버 부하와 실시간성 부족으로 부적합
- Long Polling: 양방향 통신 복잡도와 순차 처리 한계로 부적합
- SSE: 단방향 통신으로 클라이언트→서버 메시지 전송 시 별도 요청 필요, 게임 특성상 부적합

**최종 판단**: WebSocket은 CS 지식 배틀 게임의 요구사항을 가장 잘 충족하며, 구현 복잡도 대비 성능 및 확장성 이점이 명확하므로 최적의 선택입니다.
