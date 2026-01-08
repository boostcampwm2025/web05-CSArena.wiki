# 📌 컴포넌트 구조도

<img alt="image" src="https://github.com/user-attachments/assets/11ae26bb-8428-4e39-8f14-082cfeebe901" />

```
[UseProvider]
└─ [SceneProvider]
   └─ [App]
      ├─ scene = 'home'
      │  └─ [Home]
      └─ scene = 'match'
         └─ [MatchProvider]
            └─ [Match]
               ├─ matchState = 'matching'
               │  └─ [Matching]
               └─ matchState = 'inGame'
                  └─ [RoundProvider]
                     └─ [InGame]
                        ├─ [TopBar] (always)
                        └─ (roundState)
                           ├─ 'preparing'    -> [Preparing]
                           ├─ 'playing'      -> [Playing]
                           └─ 'round-result' -> [RoundResult]
```

# 📝 Context Provider가 관리하는 상태
## 1️⃣ UserProvider
앱 전역에서 현재 사용자 데이터를 한 곳에서 관리하고, 필요한 컴포넌트들이 `useUser()`로 동일한 데이터를 읽고 갱신할 수 있음.

### Scope
- Mounted at: `main.tsx` (App 최상단)
- Consumers: `useUser()`를 호출하는 모든 하위 컴포넌트 (Home/Match/InGame 등 전역)

### States
- `userData: { userId: string; nickname: string; tier: string; expPoint: number; } | null`: 현재 로그인된 사용자 정보

## 2️⃣ SceneProvider
앱 전역에서 현재 화면(scene)을 단일 상태로 관리, `App`이 해당 값을 기준으로 `Home` / `Match`를 분기 렌더링, 하위 컴포넌트에서도 동일한 방식으로 화면 전환을 트리거.

### Scope
- Mounted at: `main.tsx` (`UserProvider` 아래, `App` 위)
- Consumers: `useScene()`을 호출하는 모든 하위 컴포넌트 (화면 전환 버튼/로직이 있는 컴포넌트들)

### States
- `scene: 'home' | 'match'`: 현재 앱이 보여줘야 할 최상위 화면

## 3️⃣ MatchProvider
`scene='match'` 구간에서 매칭 진행 상태를 관리하고, 소켓 이벤트(`match:found`)를 수신해 상대 정보와 게임 진입 상태 전환을 하위 UI에 전달.

### Scope
- Mounted at: `App.tsx`의 `case: 'match'` 분기 내부
- Consumers: `useMatch()`를 호출하는 `Match` 하위 컴포넌트들 (현재 매칭 상태 및 매칭된 상대 정보가 필요한 컴포넌트들)

### States
- `matchState: 'matching' | 'inGame'`: 현재 매칭 중인지, 매칭 완료 후 게임 중인지에 대한 상태
- `opponentInfo: { nickname: string; tier: string; expPoint: number; } | null`: 매칭된 상대 플레이어의 정보

## 4️⃣ RoundProvider
`matchState='inGame'` 구간에서 라운드 진행(phase), 타이머(tick), 문제(question), 라운드 결과(score/solution)를 소켓 이벤트 기반으로 갱신하고, 하위 UI가 필요한 속성만 사용하도록 Context를 분리하여 제공.

### Scope
- Mounted at: `Match.tsx`의 `matchState === 'inGame'` 분기 내부
- Consumers: `InGame` 및 하위 컴포넌트들 (현재 매치 상태가 필요한 모든 컴포넌트들)
  - `TopBar / Preparing / Playing / RoundResult`가 각각 필요한 훅(`useRoundPhase`, `useRoundTick`, `useQuestion`, `useRoundScore`)를 가져다 사용

### States
RoundProvider는 4개의 Context로 상태를 분리하여 제공.

#### 1) RoundPhaseCtx (`useRoundPhase`)
각 라운드 화면 분기 및 진행 표시용 (라운드 단계 + 라운드 인덱스)
- `roundState: 'preparing' | 'playing' | 'round-result'`: 현재 라운드 상태
- `roundIndex: number`: 현재 진행 중인 라운드의 인덱스
- `totalRounds: number`: 이번 매치에서 진행될 총 라운드 수

#### 2) RoundTickCtx (`useRoundTick`)
각 라운드의 진행 상황(준비 중, 문제 풀이 중, 라운드 결과 확인 중)에서 사용될 타이머 표시
- `remainedSec: number`: 남은 시간(sec)

#### 3) QuestionCtx (`useQuestion`)
현재 라운드 문제 데이터 제공
- `question: { topic: string; difficulty: string; type: string; content: string } | null`: 현재 라운드에서 제공될 문제 데이터

#### 4) RoundScoreCtx (`useRoundScore`)
라운드 종료 후 자신과 상대방의 결과/정답/해설 표시
- `myAnswer: string, myDelta: number, myTotal: number, myIsCorrect: boolean`: 자신의 라운드 결과(제출한 정답, 얻은 점수, 지금까지 얻은 총 점수, 정답 여부)
- `opponentAnswer: string, opponentDelta: number, opponentTotal: number, opponentIsCorrect: boolean`: 상대방의 라운드 결과
- `bestAnswer: string, explanation: string`: 이번 라운드의 모범 답안 및 해설

<br />
<br />

<details>
  <summary><b>v.0.0 변경사항</b></summary>
  <div>
    <ul>
      <li>FE 컴포넌트의 전체 구조 이미지 및 트리 구조 추가</li>
      <li>각 Context Provider(UserProvider, SceneProvider, MatchProvider, RoundProvider)가 관리하는 상태에 대한 설명 추가</li>
    </ul>
  </div>
</details>