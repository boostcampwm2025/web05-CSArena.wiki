# 📌 인증/연결

## 1️⃣ `connect:completed` (S→C)
JWT 검증 성공 후 클라이언트에 연결 완료를 알림

### ✅ payload
```
(없음)
```

# 📌 매칭 (Matchmaking)

## 1️⃣ `match:enqueue` (C→S, ack)
매칭 큐 참가 요청

### ✅ req payload
```
{}
```

### ✅ ack res payload
```
{ ok: true; sessionId: string; } | { ok: false; error: string; }
```

## 2️⃣ `match:dequeue` (C→ S, ack)
매칭 큐 이탈 요청

### ✅ req payload
```
{ sessionId: string; }
```

### ✅ ack res payload
```
{ ok: true; } | { ok: false; error: string; }
```

## 3️⃣ `match:found` (S→C)
매칭 성사. 클라이언트는 matchId 기준으로 매치 시작

### ✅ payload
```
{
  opponent: {
    nickname: string;
    profileImage: string | null;
    tier: string;
    tierPoint: number;
    exp_point: number;
  };
}
```

> ⚠️ `UserInfo` 인터페이스 그대로를 페이로드로 보내고 있어 `exp_point` 필드명이 snake_case 입니다 (`packages/backend/src/user/interfaces/user.interface.ts`).

# 📌 게임 진행 (라운드)

## 1️⃣ `round:ready` (S→C)
각 라운드를 시작하기 전 카운트 다운

### ✅ payload
```
{
  durationSec: number;
  roundIndex: number;
  totalRounds: number;
}
```

## 2️⃣ `round:start` (S→C)
각 라운드 시작 (문제 출제 및 정답 제출 기능 제공)

### ✅ payload
```
{
  durationSec: number;
  question: {
    category: string[]; // [0]: 대주제, [1]: 소주제
    difficulty: 'Easy' | 'Medium' | 'Hard';
    point: number;     // 문제 배점 (content와 동위 레벨)
    content:
      | { type: 'multiple'; question: string; option: string[]; }
      | { type: 'short';    question: string; }
      | { type: 'essay';    question: string; };
  };
}
```

## 3️⃣ `round:end` (S→C)
라운드 종료 (자신과 상대방이 제출한 정답 확인 및 모범 답안 확인)

### ✅ payload
```
{
  durationSec: number;
  results: {
    my: { submitted: string, delta: number, total: number, correct: boolean },
    opponent: { submitted: string, delta: number, total: number, correct: boolean }
  };
  solution: {
    bestAnswer: string;
    explanation: string;
  };
}
```

## 4️⃣ `round:tick` (S→C)
시간 불일치를 보정하기 위해 서버가 주기적으로 시간 틱을 푸시

### ✅ payload
```
{
  remainedSec: number;
}
```

## 5️⃣ `submit:answer` (C→S, ack)
정답 제출(객관식/서술형 공통)

### ✅ req payload
```
{ answer: string; }
```

### ✅ ack res payload
```
{ ok: true; opponentSubmitted: boolean } | { ok: false; error: string; }
```

## 6️⃣ `opponent:submitted` (S→C)
상대 제출 여부 표시(UI에 상대 제출 완료 같은 표시에 사용)

### ✅ payload
```
{}
```

# 📌 매치 종료

## 1️⃣ `match:end` (S→C)
게임 종료

### ✅ payload
```
{
  isWin: boolean;
  finalScores: { my: number; opponent: number; };
  tierPointChange: number;  // 매치 종료에 따른 티어 포인트 변동량(±)
}
```

## 2️⃣ `opponent:disconnected` (S→C)
상대 연결 끊김 (자신의 승리로 처리)

### ✅ payload
```
{
  winnerId: string;
  reason: 'disconnect';
}
```

# 📌 인증/인가

## 1️⃣ `error` (S→C)
인증 실패

### ✅ payload
```
{
  message:
      | '인증이 필요합니다.'   // accessToken이 없는 경우
      | '유효하지 않은 토큰입니다.' // accessToken은 있지만 유효하지 않은 경우
}
```

<br />
<br />

<details>
  <summary><b>v.0.3.1 변경사항</b></summary>
  <div>
    <ul>
      <li>상대의 답안 제출 여부를 판단하기 위해 submit:answer 이벤트의 ok응답에 opponentSubmitted: boolean 타입 추가 </li>
    </ul>
  </div>
</details>

<details>
  <summary><b>v.0.3.0 변경사항</b></summary>
  <div>
    <ul>
      <li>인증/인가 관련 이벤트(`error`) 생성</li>
      <li>속성 `message`의 내용을 사용해 에러 내용 구분</li>
    </ul>
  </div>
</details>

<details>
  <summary><b>v.0.2.2 변경사항</b></summary>
  <div>
    <ul>
      <li>라운드 관련 이벤트(`round:ready`, `round:start`, `round:end`)의 payload에 `startedAt` 제거</li>
      <li>`round:start` 이벤트 payload에 각 문제에 대한 배점 속성 `point` 추가</li>
    </ul>
  </div>
</details>

<details>
  <summary><b>v.0.2.1 변경사항</b></summary>
  <div>
    <ul>
      <li>문제 난이도 변수 `difficulty`의 타입을 `string`에서 `'Easy' | 'Medium' | 'Hard'`로 변경</li>
    </ul>
  </div>
</details>

<details>
  <summary><b>v.0.2 변경사항</b></summary>
  <div>
    <ul>
      <li>`round:ready`, `round:start`, `round:end` 이벤트의 payload에 `startedAt` 속성 추가</li>
      <li>`round:start` 이벤트의 payload에 `question` 내 `content` 속성을 문제의 각 타입에 맞는 속성을 갖도록 타입 수정</li>
      <li>Payload 컨벤션 수정: 큰 따음표(") 제거 및 각 속성 구분자를 쉼표(,)에서 세미콜론(;)으로 변경</li>
    </ul>
  </div>
</details>

<details>
  <summary><b>v.0.1 변경사항</b></summary>
  <div>
    <ul>
      <li>소켓 초기화 시 사용하려 했던 `user:info` 이벤트 제거</li>
      <li>Payload 변수명을 camelCase로 통일</li>
      <li>`match:end` 이벤트를 매치 종료 항목으로 이동</li>
    </ul>
  </div>
</details>

<details>
  <summary><b>v.0.0 변경사항</b></summary>
  <div>
    <ul>
      <li>소켓 초기화 시 서버에서 클라이언트로 전송할 이벤트 선언(`user:info`)</li>
      <li>매칭 (Matchmaking) 기능을 위한 이벤트 선언(`match:enqueue`, `match:dequeue`, `match:found`</li>
      <li>게임 진행 (라운드) 기능을 위한 이벤트 선언(`round:ready`, `round:start`, `round:end`, `round:tick`, `submit:answer`, `opponent:submitted`, `match:end`)</li>
    </ul>
  </div>
</details>
