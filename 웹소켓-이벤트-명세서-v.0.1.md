MVP 이벤트 명세
WebSocket Event Spec v1

1. 이벤트 제거 (소켓 초기화 user:info)
2. match:found를 보내기 전에 match:enqueue에 대한 응답 이벤트를 보내줘야 한다.
3. Payload 변수명을 lower_snake_case에서 camelCase로 변경하자.


2) 매칭 (Matchmaking)

match:enqueue (C→S, ack)

매칭 큐 참가 요청
payload

req: {}
res: { "ok": true; "sessionId": string; } | { "ok": false; "error": string; }

match:dequeue (C→ S, ack)
매칭 큐 이탈 요청
payload

req: { sessionId: string; }
res: { ok: true; } | { ok: false; error: string; }

match:found (S→C)

매칭 성사. 클라이언트는 matchId 기준으로 매치 시작
payload

{
  "opponent": { "nickname": string, "tier": string, "expPoint": number };
}


3) 게임 진행 (라운드)

round:ready (S→C)
각 라운드를 시작하기 전 카운트 다운
payload

{
  "durationSec": number,
  "roundIndex": number,
  "totalRounds": number,
}

round:start (S→C)
각 라운드 시작 (문제 출제 및 정답 제출 기능 제공)
payload

{
  "durationSec": number,
  "question": {
    "category": string[], // string[0]: 대주제 string[1]: 소주제
    "difficulty": string,
    "type": string, // multiple, short, essay
    "content": { question: string; option: string[] } | { question: string; }
  }
}

round:end (S→C)
라운드 종료 (자신과 상대방이 제출한 정답 확인 및 모범 답안 확인)
payload

{
  "durationSec": number,
  "results": {
    "my": { "submitted": string, "delta": number, "total": number, "correct": boolean },
    "opponent": { "submitted": string, "delta": number, "total": number, "correct": boolean }
  },
  "solution": {
    "bestAnswer": string,
    "explanation": string,
  }
}

round:tick (S→C)
시간 불일치를 보정하기 위해 서버가 주기적으로 시간 틱을 푸시
payload

{
  "remainedSec": number,
}

submit:answer (C→S, ack)

정답 제출(객관식/서술형 공통)
payload

req: { "answer": string }
res: { "ok": true } | { "ok": false; "error": string }

opponent:submitted (S→C)

상대 제출 여부 표시(UI에 “상대 제출 완료” 같은 표시에 사용)
payload

{}

match:end (S→C)

게임 종료
payload

{
  "isWin": boolean,
  "finalScores": { "my": number, "opponent": number},
}


