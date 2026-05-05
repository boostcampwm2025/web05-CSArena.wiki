# 📌 1:1 매칭 기능

<img alt="image" src="https://github.com/user-attachments/assets/92d4e647-a4d9-4c05-8d4b-c569aaf560ba" />

사용자가 QUICK START 버튼을 클릭 시 FE는 웹소켓을 연결하고, 서버에 매칭 대기열 등록 요청을 보냄. BE는 유저를 Matching Queue에 삽입하고 등록 완료(ack) 응답. 이후 FE에서 매칭 대기 화면을 유지하다가 BE가 상대를 찾는 순간 `match:found` 이벤트를 전달하고 FE는 게임 화면으로 전환.

## ✅ 참여 주체
- FE(React): 버튼 클릭, 소켓 연결, 매칭 요청 전송, 화면 전환 및 대기 UI 표시
- BE(Nest.js): 소켓 연결 수락, 유저를 큐에 등록, 매칭 성사 시 이벤트 송신

## ✅ 시퀀스 플로우
### 1️⃣ 사용자 액션
- 사용자가 Home 화면에서 QUICK START 버튼 클릭
- Match 화면으로 전환 및 매칭 대기 UI(로딩/카운트/취소 버튼 등) 렌더링

### 2️⃣ 소켓 생성 및 연결
- FE가 웹소켓 인스턴스를 생성하고 `socket.connect()` 호출
- 연결이 성립되면 BE -> FE로 `connect` 이벤트 발생
- BE는 `auth.token`으로 전달된 JWT를 검증한 뒤, 검증 통과 시 FE로 `connect:completed` 이벤트를 명시적으로 전송 (검증 실패 시 `error` + 즉시 disconnect)

### 3️⃣ 매칭 대기열 등록 요청
- FE는 `connect:completed` 수신 후 `socket.emit('match:enqueue')`로 매칭 대기열 삽입 요청 전송
- 이 요청에는 유저 식별 정보, 매칭 옵션 등이 포함될 수 있음

### 4️⃣ 서버의 큐 삽입 및 ack 응답
- BE는 요청을 검증한 뒤, 유저 데이터를 Matching Queue에 삽입
- 큐 삽입이 성공하면 FE로 `match:enqueue ack` 응답
- FE는 ack를 받은 순간 서버에 정상 등록됨을 확정
- 이후 BE로부터 `match:found` 이벤트가 올 때까지 대기 상태 유지

### 5️⃣ 매칭 성사 이벤트 수신
- BE가 큐에서 상대를 찾아 매칭을 확정하면, FE로 `match:found` 이벤트 전송
- FE는 `match:found`를 수신하면 InGame 컴포넌트를 렌더링하고 게임 라운드 플로우 시작

<br />

# 📌 매치 및 라운드 진행 기능

<img alt="image" src="https://github.com/user-attachments/assets/0e678c3f-0ac5-4456-ace3-3934c9a64fed" />

매칭이 완료되면 BE가 라운드 단위로 게임을 진행. 각 라운드는 준비(Preparing) -> 진행(Playing) -> 결과(RoundResult) 순서로 구성되며, 이 흐름을 totalRounds 만큼 반복. 라운드가 모두 끝나면 BE가 `match:end` 이벤트를 양쪽 클라이언트에 전송해 매치 종료.

## ✅ 참여 주체
- User 1 / User 2 (클라이언트): 화면 렌더링, 답안 제출, 상대 제출 상태 표시
- BE (서버): 라운드 상태 전파, 제출 ack 처리, 상대 제출 이벤트 전송, 라운드/매치 종료 이벤트 전송

## ✅ 시퀀스 플로우
BE는 `roundIndex`를 증가시키며 라운드를 순차 진행. (loop: `roundIndex <= totalRounds`) 각 라운드는 아래 3단계로 구성.

### 1️⃣ 라운드 준비 단계 (Preparing)
1. 라운드 준비 시작
- BE -> User1/User2: `round:ready`
2. 클라이언트 화면 전환
- 각 클라이언트는 `round:ready` 수신 즉시 Preparing 컴포넌트 렌더링
- 다음 라운드 안내/카운트다운/문제 준비 같은 연출용으로 사용

### 2️⃣ 라운드 진행 단계 (Playing)
1. 라운드 시작
- BE -> User1/User2: `round:start`
2. 클라이언트 게임 진행 UI 표시
- 각 클라이언트는 `round:start` 수신 즉시 Playing 컴포넌트를 렌더링
- 문제 표시 + 타이머 진행 + 입력 UI 활성화

### 3️⃣ 답안 제출 단계 (라운드 진행 중)
1. 답안 제출
- User1 → BE: `socket.emit('submit:answer')`
- BE → User1: `submit:answer ack`
2. 상대에게 제출 사실 공유
- BE → User2: `opponent:submitted`
3. 상대가 답안을 제출하는 플로우도 동일
- User2 → BE: `socket.emit('submit:answer')`
- BE → User2: `submit:answer ack`
- BE → User1: `opponent:submitted`

### 4️⃣ 라운드 종료 및 결과 단계 (RoundResult)
1. 라운드 종료
- BE -> User1/User2: `round:end`
2. 결과 화면 렌더링
- 각 클라이언트는 `round:end` 수신 즉시 RoundResult 컴포넌트를 렌더링
- 두 플레이어의 정답 여부, 점수 변화, 누적 점수 등을 표시

### 5️⃣ 매치 종료
1. 모든 라운드 종료 후 매치 종료
- BE -> User1/User2: `match:end`
2. 클라이언트 종료 처리
- 각 클라이언트에 결과 화면을 렌더링
- 이후 로비로 복귀하거나 재매치 진행
- 로비로 복귀할 경우 소켓 정리/상태 초기화와 같은 후처리를 수행

<br />
<br />

<details>
  <summary><b>v.0.0 변경사항</b></summary>
  <div>
    <ul>
      <li>1:1 매칭 기능 시퀀스 플로우 차트 추가</li>
      <li>1:1 매칭 기능 시퀀스 플로우 차트에 대한 설명 추가</li>
      <li>매치 및 라운드 진행 기능 시퀀스 플로우 차트 추가</li>
      <li>매치 및 라운드 진행 기능 시퀀스 플로우 차트에 대한 설명 추가</li>
    </ul>
  </div>
</details>