  ## 📋 목차
  - [개요](#개요)
  - [채점 흐름도](#채점-흐름도)
  - [문제 유형별 채점](#문제-유형별-채점)
  - [점수 계산 공식](#점수-계산-공식)
  - [스피드 보너스](#스피드-보너스)
  - [난이도별 점수표](#난이도별-점수표)
  - [예시](#예시)

  ---

  ## 개요

  본 시스템은 **AI 기반 부분 점수**와 **난이도별 가중치**를 결합한 채점 알고리즘을 사용합니다.

  ### 핵심 특징
  - ✅ AI가 제공하는 0~10점 범위의 부분 점수 반영
  - ✅ 문제 난이도에 따른 차등 배점 (Easy: 10점, Medium: 20점, Hard: 30점)
  - ✅ 정답자 중 가장 빠른 제출자에게 스피드 보너스 부여
  - ✅ 객관식은 로컬 채점, 주관식/서술형은 AI 채점

  ---

  ## 채점 흐름도

<img width="371" height="942" alt="image" src="https://github.com/user-attachments/assets/cf4d5909-10b9-45ea-9c55-c5c6972bdcd6" />


  ---
  ## 문제 유형별 채점

  1️⃣ 객관식 (Multiple Choice)

  채점 방식: 로컬 정답 비교
  - 처리 위치: GradingService.gradeMultipleChoice() (`packages/backend/src/quiz/services/grading.service.ts`)
  - 진입점: QuizService.gradeQuestion() → GradingService 위임
  - AI 사용 여부: ❌ (문자열 비교만 수행)

  const sanitizedAnswer = answer.trim().toUpperCase();
  const isCorrect = sanitizedAnswer === correctAnswer;
  const score = isCorrect ? 10 : 0;

  | 결과  | AI 점수 | 설명          |
  |-----|-------|-------------|
  | 정답  | 10점   | 완벽한 답변으로 간주 |
  | 오답  | 0점    | 부분 점수 없음    |

  ---
  2️⃣ 주관식 (Short Answer)

  채점 방식: AI 기반 의미론적 평가 → 정답 여부에 따라 0/10점으로 이진 처리
  - 처리 위치: GradingService.gradeSubjectiveQuestion() (`packages/backend/src/quiz/services/grading.service.ts`)
  - AI 사용 여부: ✅ (Clova HCX-007, `ClovaClientService`)

  // AI 프롬프트 예시
  "정답: 'Transmission Control Protocol'
  제출 답안: 'TCP Protocol'
  => AI 평가: 7/10점 (핵심은 맞지만 불완전)"

  > ℹ️ 주관식은 AI가 0~10점을 산출하더라도 `validateScore()`(`grading.service.ts`)에서
  > `isCorrect === true`이면 **10점**, 아니면 **0점**으로 강제 변환됩니다. 부분 점수는 서술형에만 적용됩니다.

  | AI 점수(원본) | 정답 여부 | 최종 환산 | 설명 |
  |--------|------|------|---|
  | 10점 | ✅ | 10점 | 완벽한 답변 |
  | 7-9점 | ✅ | 10점 | 핵심은 맞으나 표현 차이 (정답 인정) |
  | 4-6점 | ❌ | 0점 | 부분 일치 (불인정) |
  | 0-3점 | ❌ | 0점 | 의미 불일치 |

  ---
  3️⃣ 서술형 (Essay)

  채점 방식: AI 기반 종합 평가 (부분 점수 인정)
  - 처리 위치: GradingService.gradeSubjectiveQuestion() (`packages/backend/src/quiz/services/grading.service.ts`)
  - AI 사용 여부: ✅ (Clova HCX-007, `ClovaClientService`)
  - 평가 기준: 정확성, 완성도, 논리성 종합 평가
  - 부분 점수: AI 점수 ≥ `ESSAY_PARTIAL_THRESHOLD(=3)`인 경우만 유지, 그 미만은 0점 처리

  // AI는 다음을 고려하여 0~10점 부여
  // - 핵심 개념 포함 여부
  // - 설명의 논리적 흐름
  // - 구체적 예시 제시 여부

  ---
## 점수 계산 공식

  기본 공식

  최종 점수 = Math.round((AI점수 / 10) × 난이도 만점) + 스피드 보너스

  상세 계산 과정

  1단계: AI 점수 획득
  // QuizService에서 반환
  const aiScore = grade.score; // 0~10점

  2단계: 난이도 확인
  const difficulty = mapDifficulty(question.difficulty);
  // difficulty: 'easy' | 'medium' | 'hard'

  3단계: 난이도별 만점 조회
  const SCORE_MAP = {
    easy: 10,
    medium: 20,
    hard: 30,
  };
  const maxScore = SCORE_MAP[difficulty];

  4단계: 비율 적용 및 반올림
  let score = Math.round((aiScore / 10) * maxScore);

  5단계: 스피드 보너스 적용
  if (isCorrect && isFastestSubmission) {
    score += SPEED_BONUS; // +5점
  }

  ---
  ## 스피드 보너스

  지급 조건

  // 모든 조건을 만족해야 함
  1. grade.isCorrect === true     // 정답자여야 함
  2. fastestCorrectSubmission     // 정답자가 존재함
  3. playerId === fastest.playerId // 정답자 중 가장 빠름

  특징

  - ✅ 부분 점수여도 가능: AI 점수가 7점이어도 정답으로 인정되면 보너스 획득
  - ✅ 정답자 중 유일: 오답자는 아무리 빨라도 보너스 없음
  - ✅ 고정 보너스: 난이도와 무관하게 항상 +5점

```
  코드 구현

  // 정답자 제출 시간 수집
  const correctSubmissions = gradeResults
    .filter((grade) => grade.isCorrect)
    .map((grade) => ({
      playerId: grade.playerId,
      submittedAt: submissions.find((sub) => sub.playerId === grade.playerId).submittedAt,
    }));

  // 가장 빠른 정답자 찾기
  const fastestCorrectSubmission = correctSubmissions.length > 0
    ? correctSubmissions.reduce((fastest, current) =>
        current.submittedAt < fastest.submittedAt ? current : fastest
      )
    : null;

  // 보너스 적용
  if (grade.isCorrect &&
      fastestCorrectSubmission &&
      grade.playerId === fastestCorrectSubmission.playerId) {
    score += SPEED_BONUS; // +5점
  }
```

  ---
  ## 난이도별 점수표

  📊 만점 기준

  | 난이도    | DB 값 | 만점 점수 | 스피드 보너스 포함 최대 점수 |
  |--------|------|-------|------------------|
  | Easy   | 1-2  | 10점   | 15점              |
  | Medium | 3    | 20점   | 25점              |
  | Hard   | 4-5  | 30점   | 35점              |

  📈 AI 점수별 환산표

  Easy (만점 10점)

  | AI 점수 | 기본 점수 | +보너스 | 설명     |
  |-------|-------|------|--------|
  | 10    | 10    | 15   | 완벽한 답변 |
  | 8     | 8     | 13   | 우수한 답변 |
  | 7     | 7     | 12   | 양호한 답변 |
  | 5     | 5     | 10   | 보통 수준  |
  | 3     | 3     | 8    | 미흡한 답변 |
  | 0     | 0     | -    | 오답     |

  Medium (만점 20점)

  | AI 점수 | 기본 점수 | +보너스 | 설명     |
  |-------|-------|------|--------|
  | 10    | 20    | 25   | 완벽한 답변 |
  | 8     | 16    | 21   | 우수한 답변 |
  | 7     | 14    | 19   | 양호한 답변 |
  | 5     | 10    | 15   | 보통 수준  |
  | 3     | 6     | 11   | 미흡한 답변 |
  | 0     | 0     | -    | 오답     |

  Hard (만점 30점)

  | AI 점수 | 기본 점수 | +보너스 | 설명     |
  |-------|-------|------|--------|
  | 10    | 30    | 35   | 완벽한 답변 |
  | 9     | 27    | 32   | 탁월한 답변 |
  | 8     | 24    | 29   | 우수한 답변 |
  | 7     | 21    | 26   | 양호한 답변 |
  | 5     | 15    | 20   | 보통 수준  |
  | 3     | 9     | 14   | 미흡한 답변 |
  | 0     | 0     | -    | 오답     |

  ---
  ## 예시

  예시 1: 객관식 - Medium 난이도

  문제: "HTTP는 무엇의 약자인가?"
  - A) HyperText Transfer Protocol ✅
  - B) HyperText Transmission Protocol
  - C) HighText Transfer Protocol
  - D) HyperText Transport Protocol

  제출 상황:
  - Player 1: "A" 제출 (1000ms) → 정답
  - Player 2: "B" 제출 (2000ms) → 오답

  채점 과정:
  Player 1:
  1. 객관식 로컬 채점 → AI 점수: 10점
  2. 난이도별 환산: (10/10) × 20 = 20점
  3. 스피드 보너스: +5점 (정답자 중 가장 빠름)
  4. 최종 점수: 25점

  Player 2:
  1. 객관식 로컬 채점 → AI 점수: 0점
  2. 난이도별 환산: (0/10) × 20 = 0점
  3. 스피드 보너스: 없음 (오답)
  4. 최종 점수: 0점

  ---
  예시 2: 주관식 - Easy 난이도

  문제: "DNS는 무엇의 약자인가?"
  정답: "Domain Name System"

  제출 상황:
  - Player 1: "Domain Name System" 제출 (1500ms)
  - Player 2: "Domain Name Service" 제출 (1200ms)

  채점 과정 (주관식은 0/10 이진 처리):
  Player 1:
  1. AI 채점 → AI 점수: 10점, isCorrect=true
  2. 환산 점수: 10점 (정답)
  3. 난이도별 환산: (10/10) × 10 = 10점
  4. 스피드 보너스: 없음 (두 번째 제출)
  5. 최종 점수: 10점

  Player 2:
  1. AI 채점 → AI 점수: 9점, 그러나 'Service'는 의미 차이로 isCorrect=false 처리
  2. 환산 점수: 0점 (`validateScore`가 주관식 오답을 0으로 강제)
  3. 난이도별 환산: 0점
  4. 스피드 보너스: 없음 (오답)
  5. 최종 점수: 0점

  결과: 주관식은 AI 점수가 7~9점이라도 isCorrect=false면 0점이 됩니다. 부분 점수는 서술형 전용입니다.

  ---
  예시 3: 서술형 - Hard 난이도

  문제: "TCP의 혼잡 제어(Congestion Control) 알고리즘에 대해 설명하시오."
  정답 키워드: "Slow Start, Congestion Avoidance, Fast Retransmit, Fast Recovery"

  제출 상황:
  - Player 1: "Slow Start와 Congestion Avoidance를 사용하여 네트워크 혼잡을 제어합니다. Slow Start는 초기에 윈도우 크기를 지수적으로 증가시키고, 임계값 도달 후 선형 증가로 전환합니다." (2000ms)
  - Player 2: "혼잡 제어는 네트워크가 혼잡할 때 전송 속도를 줄이는 방법입니다." (1800ms)

  채점 과정:
  Player 1:
  1. AI 채점 → AI 점수: 8점
     (주요 알고리즘 2개 설명, 동작 원리 상세, Fast Retransmit/Recovery 누락)
  2. 난이도별 환산: (8/10) × 30 = 24점
  3. 스피드 보너스: +5점 (정답자 중 가장 빠름)
  4. 최종 점수: 29점

  Player 2:
  1. AI 채점 → AI 점수: 3점
     (개념은 맞지만 구체적 알고리즘 설명 부족)
  2. 난이도별 환산: (3/10) × 30 = 9점
  3. 스피드 보너스: +5점 (정답자 중 가장 빠름)
  4. 최종 점수: 14점

  결과: Player 1이 더 상세한 답변으로 높은 점수 획득

  ---
  예시 4: 오답자는 보너스 없음

  문제: "TCP의 3-way handshake 과정을 설명하시오." (Medium 난이도)

  제출 상황:
  - Player 1: "클라이언트가 서버에 연결 요청을 보냅니다." (1000ms)
  - Player 2: "SYN → SYN-ACK → ACK 순서로 연결을 수립합니다." (2000ms)

  채점 과정:
  Player 1:
  1. AI 채점 → AI 점수: 0점 (핵심 과정 누락, 오답 처리)
  2. 난이도별 환산: (0/10) × 20 = 0점
  3. 스피드 보너스: 없음 (오답자)
  4. 최종 점수: 0점

  Player 2:
  1. AI 채점 → AI 점수: 10점 (완벽한 답변)
  2. 난이도별 환산: (10/10) × 20 = 20점
  3. 스피드 보너스: +5점 (정답자 중 가장 빠름, 유일한 정답자)
  4. 최종 점수: 25점

  결과: 오답자는 아무리 빨라도 보너스 없음

  ---
  🔧 관련 코드

  주요 파일

  - packages/backend/src/game/round-progression.service.ts - 점수 계산 및 SPEED_BONUS 적용 로직
  - packages/backend/src/quiz/services/grading.service.ts - 객관식/주관식/서술형 채점 분기 및 `validateScore`
  - packages/backend/src/quiz/services/score-calculator.service.ts - 난이도별 만점 환산
  - packages/backend/src/quiz/quiz.service.ts - QuizService Facade (GradingService에 위임)
  - packages/backend/src/quiz/quiz.constants.ts - SCORE_MAP, SPEED_BONUS, ESSAY_PARTIAL_THRESHOLD 정의
  - packages/backend/src/quiz/clova/clova-client.service.ts - Clova HCX-007 API 호출 클라이언트

  주요 상수

  // 난이도별 만점
  export const SCORE_MAP: Record<Difficulty, number> = {
    easy: 10,
    medium: 20,
    hard: 30,
  };

  // 스피드 보너스
  export const SPEED_BONUS = 5;
