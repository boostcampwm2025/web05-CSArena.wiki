# 📌 컴포넌트 구조도
## 1️⃣ 전체 컴포넌트 구조도
<img alt="image" src="https://github.com/user-attachments/assets/47133066-2936-425e-9520-f805685614b3" />

```
[UserProvider]
└─ [SceneProvider]
   └─ [App]
      ├─ scene = 'home'
      │  └─ [Home]
      ├─ scene = 'match'
      │  └─ [MatchProvider]
      │     └─ [Match]
      ├─ scene = 'single-play'
      │  └─ [SinglePlayProvider]
      │     └─ [SinglePlay]
      ├─ scene = 'problem-bank'
      │  └─ [ProblemBank]
      ├─ scene = 'my-page'
      │  └─ [MyPage]
      └─ scene = 'leaderboard'
         └─ [Leaderboard]
```

## 2️⃣ 매치 관련 컴포넌트 구조도

<img alt="image" src="https://github.com/user-attachments/assets/10d84cee-f839-48c8-aff7-1ed015f3952e" />

```
[MatchProvider]
└─ [Match]
   └─ [RoundProvider]
      ├─ matchState = 'matching'
      │  └─ [Matching]
      ├─ matchState = 'in-game'
      │  └─ [InGame]
      │     ├─ [TopBar]
      │     ├─ roundState = 'preparing'
      │     │  └─ [Preparing]
      │     ├─ roundState = 'playing'
      │     │  └─ [Playing]
      │     └─ roundState = 'round-result'
      │        └─ [RoundResult]
      └─ matchState = 'match-end'
         └─ [MatchResult]
```

## 3️⃣ 셀프 학습 관련 컴포넌트 구조도

<img width="683" height="526" alt="image" src="https://github.com/user-attachments/assets/ea01391c-b951-405f-ab5c-28b224982e04" />

```
[SinglePlayProvider]
└─ [SinglePlay]
   ├─ [TopBar]
   ├─ phase = 'preparing'
   │  └─ [Preparing]
   ├─ phase = 'playing'
   │  └─ [Playing]
   └─ phase = 'result'
      └─ [RoundResult]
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
앱 전역에서 현재 화면(scene)을 단일 상태로 관리, `App`이 해당 값을 기준으로 6개의 최상위 화면을 분기 렌더링, 하위 컴포넌트에서도 동일한 방식으로 화면 전환을 트리거.

### Scope
- Mounted at: `main.tsx` (`UserProvider` 아래, `App` 위)
- Consumers: `useScene()`을 호출하는 모든 하위 컴포넌트 (화면 전환 버튼/로직이 있는 컴포넌트들)

### States
- `scene: 'home' | 'match' | 'single-play' | 'problem-bank' | 'my-page' | 'leaderboard'`: 현재 앱이 보여줘야 할 최상위 화면

## 3️⃣ MatchProvider
`scene='match'` 구간에서 매칭 진행 상태를 관리하고, 소켓 이벤트(`match:found`)를 수신해 상대 정보와 게임 진입 상태 전환을 하위 UI에 전달.

### Scope
- Mounted at: `App.tsx`의 `case: 'match'` 분기 내부
- Consumers: `useMatch()`를 호출하는 `Match` 하위 컴포넌트들 (현재 매칭 상태 및 매칭된 상대 정보가 필요한 컴포넌트들)

### States
- `matchState: 'matching' | 'in-game' | 'match-end'`: 현재 매칭 중인지, 게임 진행 중인지, 매치 종료 상태인지
- `opponentInfo: { nickname: string; profileImage: string | null; tier: string; tierPoint: number; expPoint: number; } | null`: 매칭된 상대 플레이어의 정보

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
현재 라운드 문제 데이터 제공 (소켓 이벤트 `round:start` payload 그대로 사용)
- `question: { category: string[]; difficulty: 'Easy' | 'Medium' | 'Hard'; point: number; content: { type: 'multiple'; question: string; option: string[]; } | { type: 'short'; question: string; } | { type: 'essay'; question: string; }; } | null`: 현재 라운드에서 제공될 문제 데이터

#### 4) RoundScoreCtx (`useRoundScore`)
라운드 종료 후 자신과 상대방의 결과/정답/해설 표시
- `myAnswer: string, myDelta: number, myTotal: number, myIsCorrect: boolean`: 자신의 라운드 결과(제출한 정답, 얻은 점수, 지금까지 얻은 총 점수, 정답 여부)
- `opponentAnswer: string, opponentDelta: number, opponentTotal: number, opponentIsCorrect: boolean`: 상대방의 라운드 결과
- `bestAnswer: string, explanation: string`: 이번 라운드의 모범 답안 및 해설

## 5️⃣ SinglePlayProvider
`scene='single-play'` 구간에서 카테고리 선택(`preparing`), 문제 풀이(`playing`), 채점 결과(`result`)를 HTTP 요청/응답 기반으로 갱신하고 하위 UI가 필요한 속성만 사용하도록 Context를 분리하여 제공.

### Scope
- Mounted at: `App.tsx`의 `case: 'single-play'` 분기 내부
- Consumers: `useRound()`를 호출하는 `SinglePlay` 하위 컴포넌트들 (사용자가 선택한 카테고리, 출제된 문제 및 체점 결과 등의 셀프 학습과 관련된 정보가 필요한 컴포넌트들)

### States
SinglePlayProvider는 4개의 Context로 상태를 분리하여 제공.

#### 1) CategoryCtx (`useCategory`)
사용자가 셀프 학습 모드를 사용할 때 어떤 카테고리의 문제들이 출제될 지 선택한 값.
- `selectedCategoryIds: number[]`: 사용자가 선택한 카테고리의 아이디를 배열로 저장. 서버로 아이디를 전송할 때는 쉼표(`,`)를 구분자로 사용.

#### 2) PhaseCtx(`usePhase`)
셀프 학습 모드의 카테고리 선택 -> 문제 풀이 -> 채점 결과 화면 분기를 위한 값.
- `phase: 'preparing' | 'playing' | 'result'`: 셀프 학습 모드 플로우 (카테고리 선택: `preparing`, 문제 풀이: `playing`, 채점 결과: `result`)

#### 3) QuestionCtx (`useQuestion`)
셀프 학습 모드에서 출제된 문제 데이터 제공
- `curQuestion: Question | null`: 현재 라운드에서 제공될 문제 데이터

#### 4) MatchCtx (`useMatchId`)
사용자가 카테고리 선택 후 셀프 학습 모드를 시작할 때부터 뒤로 가기 버튼을 통해 종료할 때까지의 출제된 문제를 하나의 매치로 묶기 위한 데이터
- `matchId: number | null`: 매치 아이디. 해당 매치 아이디로 출제됬던 문제 데이터를 조회할 때 사용.

<br />
<br />

<details>
  <summary><b>v.1.0 변경사항</b></summary>
  <ul>
    <li>셀프 학습 모드, 문제은행, 마이페이지, 리더보드 씬 추가</li>
    <li>컴퍼넌트 전체 구조 이미지를 추가된 씬을 포함한 이미지로 수정</li>
    <li>FE 컴포넌트의 전체 트리 구조에 추가된 씬 구조 추가</li>
    <li>SinglePlayProvider에 대한 설명 추가</li>
  </ul>  
</details>

<details>
  <summary><b>v.0.0 변경사항</b></summary>
  <ul>
    <li>FE 컴포넌트의 전체 구조 이미지 및 트리 구조 추가</li>
    <li>각 Context Provider(UserProvider, SceneProvider, MatchProvider, RoundProvider)가 관리하는 상태에 대한 설명 추가</li>
  </ul>
</details>