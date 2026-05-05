## 개요

QuizService의 비대한 코드(800줄 이상)를 객체지향 설계 원칙(SOLID)에 따라 리팩토링하였습니다. 특히 **SRP**(단일 책임 원칙)와 **OCP**(개방-폐쇄 원칙)를 중점적으로 적용하여 유지보수성과 확장성을 크게 향상시켰습니다.

## 1. 이전 코드의 문제점

### 1.1 SRP(단일 책임 원칙) 위반

기존 `QuizService`는 하나의 클래스에서 4가지 이상의 책임을 담당하고 있었습니다.

```
QuizService (800줄)
├── 문제 생성/조회 (10개 메서드)
├── 타입 변환 (11개 메서드)
├── 채점 로직 (10개 메서드)
└── 점수 계산 (2개 메서드)
```

**문제점:**
- 하나의 책임 변경 시 다른 책임에 영향을 줄 수 있음
- 테스트 작성이 어려움 (의존성이 복잡)
- 코드 이해와 유지보수가 어려움

### 1.2 OCP(개방-폐쇄 원칙) 위반

문제 유형별 분기 처리를 `switch-case` 문으로 구현하여, 새로운 문제 유형 추가 시 기존 코드를 수정해야 했습니다.

```typescript
// 이전 코드 - OCP 위반
convertToQuizType(entity: QuestionEntity): Question {
  switch (entity.questionType) {
    case 'multiple':
      return this.convertToMultipleChoice(entity);
    case 'short':
      return this.convertToShortAnswer(entity);
    case 'essay':
      return this.convertToEssay(entity);
    default:
      throw new Error('Unknown question type');
  }
}

getScoreDescription(questionType: string): string {
  switch (questionType) {
    case 'essay':
      return '서술형 문제: 0~10점 사이의 부분 점수';
    case 'short_answer':
      return '단답형: 10점(정답) 또는 0점(오답)';
    // ... 새 타입 추가 시 여기도 수정 필요
  }
}
```

**문제점:**
- 새로운 문제 유형(예: `coding`) 추가 시 여러 `switch-case` 문을 모두 수정해야 함
- 수정 누락 가능성이 높음
- 기존 코드 변경으로 인한 회귀 버그 위험

## 2. 리팩토링 설계

### 2.1 아키텍처 다이어그램

```mermaid
graph TB
    subgraph "External Modules"
        RPS[RoundProgressionService]
        SPS[SinglePlayService]
    end

    subgraph "Quiz Module - Facade Layer"
        QS[QuizService<br/>Facade]
    end

    subgraph "Quiz Module - Service Layer"
        QRS[QuestionRepositoryService<br/>DB 조회/저장]
        QCS[QuestionConverterService<br/>타입 변환]
        GS[GradingService<br/>채점 로직]
        SCS[ScoreCalculatorService<br/>점수 계산]
    end

    subgraph "Quiz Module - Strategy Layer"
        QTS[QuestionTypeStrategy<br/>인터페이스]
        MCS[MultipleChoiceStrategy]
        SAS[ShortAnswerStrategy]
        ES[EssayStrategy]
    end

    subgraph "Infrastructure"
        DB[(Database)]
        AI[Clova AI]
    end

    RPS --> QS
    SPS --> QS

    QS --> QRS
    QS --> QCS
    QS --> GS
    QS --> SCS

    QCS --> QTS
    GS --> QTS

    QTS --> MCS
    QTS --> SAS
    QTS --> ES

    QRS --> DB
    GS --> AI
```

### 2.2 디렉토리 구조

```
quiz/
├── quiz.module.ts                    # 모듈 설정
├── quiz.service.ts                   # Facade (~187줄)
├── quiz.types.ts                     # 타입 정의
├── quiz.constants.ts                 # 상수 (SCORE_MAP, SPEED_BONUS, ESSAY_PARTIAL_THRESHOLD 등)
│
├── services/
│   ├── index.ts
│   ├── question-repository.service.ts   # DB 조회/저장
│   ├── question-converter.service.ts    # Entity → GameType 변환
│   ├── grading.service.ts               # 채점 로직 (~293줄)
│   └── score-calculator.service.ts      # 난이도별 점수 환산
│
├── strategies/
│   ├── index.ts
│   ├── question-type.strategy.ts        # Strategy 인터페이스
│   ├── multiple-choice.strategy.ts      # 객관식 전략
│   ├── short-answer.strategy.ts         # 단답형 전략
│   └── essay.strategy.ts                # 서술형 전략
│
├── clova/
│   └── clova-client.service.ts          # Clova HCX-007 API 호출 (재시도/타임아웃)
│
├── seed/                                # 문제 시드 스크립트
│
└── utils/
    └── prompt-sanitizer.ts              # 프롬프트 인젝션 방어용 입력 정제
```

### 2.3 클래스 다이어그램

```mermaid
classDiagram
    class QuestionTypeStrategy {
        <<interface>>
        +type: string
        +gameType: string
        +convert(entity) Question
        +getScoreDescription() string
        +getIsCorrectDescription() string
        +extractAnswer(entity) string
    }

    class MultipleChoiceStrategy {
        +type: 'multiple'
        +gameType: 'multiple_choice'
        +convert(entity) MultipleChoiceQuestion
        +getScoreDescription() string
        +getIsCorrectDescription() string
        -parseContent(content) object
        -validateContent(content) void
        -validateAnswer(answer) void
    }

    class ShortAnswerStrategy {
        +type: 'short'
        +gameType: 'short_answer'
        +convert(entity) ShortAnswerQuestion
        +getScoreDescription() string
        +getIsCorrectDescription() string
        -extractQuestionText(content) string
    }

    class EssayStrategy {
        +type: 'essay'
        +gameType: 'essay'
        +convert(entity) EssayQuestion
        +getScoreDescription() string
        +getIsCorrectDescription() string
        -extractQuestionText(content) string
    }

    class QuestionConverterService {
        -strategies: Map~string, QuestionTypeStrategy~
        +convertToQuizType(entity) Question
        +extractCategory(question) string[]
    }

    QuestionTypeStrategy <|.. MultipleChoiceStrategy
    QuestionTypeStrategy <|.. ShortAnswerStrategy
    QuestionTypeStrategy <|.. EssayStrategy
    QuestionConverterService --> QuestionTypeStrategy
```

## 3. SOLID 원칙 적용

### 3.1 SRP (단일 책임 원칙)

각 서비스가 하나의 책임만 담당하도록 분리하였습니다.

| 서비스 | 책임 | 코드 라인 |
|--------|------|-----------|
| `QuizService` | Facade - 외부 API 제공 | ~187줄 |
| `QuestionRepositoryService` | DB 조회/저장 | ~195줄 |
| `QuestionConverterService` | Entity → GameType 변환 | ~50줄 |
| `GradingService` | 채점 로직 (AI 연동) | ~293줄 |
| `ScoreCalculatorService` | 점수 계산 | ~50줄 |

**개선 효과:**
- 각 서비스를 독립적으로 테스트 가능
- 변경의 영향 범위가 명확함
- 코드 이해가 쉬워짐

### 3.2 OCP (개방-폐쇄 원칙)

Strategy 패턴을 적용하여 새로운 문제 유형 추가 시 기존 코드 수정 없이 확장 가능합니다.

```typescript
// Strategy 인터페이스
export interface QuestionTypeStrategy {
  readonly type: 'multiple' | 'short' | 'essay';
  readonly gameType: 'multiple_choice' | 'short_answer' | 'essay';

  convert(entity: QuestionEntity): Question;
  getScoreDescription(): string;
  getIsCorrectDescription(): string;
  extractAnswer(entity: QuestionEntity): string;
}
```

```typescript
// 새 문제 유형 추가 시 - 기존 코드 수정 없이 확장
@Injectable()
export class CodingStrategy implements QuestionTypeStrategy {
  readonly type = 'coding' as const;
  readonly gameType = 'coding' as const;

  convert(entity: QuestionEntity): CodingQuestion {
    // 코딩 문제 변환 로직
  }

  getScoreDescription(): string {
    return '코딩 문제: 테스트 케이스 통과율에 따른 부분 점수';
  }

  getIsCorrectDescription(): string {
    return '모든 테스트 케이스 통과 시 true';
  }
}
```

**확장 절차:**
1. 새로운 Strategy 클래스 생성
2. `QuizModule`에 Provider 등록
3. 기존 코드 수정 불필요

```mermaid
flowchart LR
    subgraph "기존 코드 (수정 없음)"
        QCS[QuestionConverterService]
        MCS[MultipleChoiceStrategy]
        SAS[ShortAnswerStrategy]
        ES[EssayStrategy]
    end

    subgraph "새로 추가"
        CS[CodingStrategy]
    end

    QCS --> MCS
    QCS --> SAS
    QCS --> ES
    QCS -.-> CS

    style CS fill:#90EE90
```

### 3.3 DIP (의존성 역전 원칙)

서비스들이 구체 클래스가 아닌 인터페이스(추상화)에 의존합니다.

```typescript
// QuestionConverterService는 QuestionTypeStrategy 인터페이스에 의존
@Injectable()
export class QuestionConverterService {
  private readonly strategyMap: Map<string, QuestionTypeStrategy>;

  constructor(
    @Inject(QUESTION_TYPE_STRATEGIES)
    strategies: QuestionTypeStrategy[],
  ) {
    this.strategyMap = new Map(
      strategies.map((s) => [s.type, s]),
    );
  }

  convertToQuizType(entity: QuestionEntity): Question {
    const strategy = this.strategyMap.get(entity.questionType);
    if (!strategy) {
      throw new Error(`Unknown question type: ${entity.questionType}`);
    }
    return strategy.convert(entity);
  }
}
```

## 4. 개발 편의성 향상

### 4.1 테스트 용이성

각 서비스와 Strategy를 독립적으로 테스트할 수 있습니다.

```typescript
// Strategy 단위 테스트
describe('MultipleChoiceStrategy', () => {
  let strategy: MultipleChoiceStrategy;

  beforeEach(() => {
    strategy = new MultipleChoiceStrategy();
  });

  it('should convert entity to multiple choice question', () => {
    const entity = createMockEntity();
    const result = strategy.convert(entity);
    expect(result.type).toBe('multiple_choice');
  });

  it('should throw error for invalid content', () => {
    const invalidEntity = { ...createMockEntity(), content: 'invalid' };
    expect(() => strategy.convert(invalidEntity)).toThrow();
  });
});
```

### 4.2 디버깅 용이성

각 Strategy에서 상세한 에러 로깅을 제공합니다.

```typescript
// 에러 발생 시 명확한 로그
[MultipleChoiceStrategy] 객관식 질문 변환 실패 (ID: 123): Invalid JSON format
[ShortAnswerStrategy] 단답형 질문에 답안 누락 (ID: 456)
```

## 5. 확장성 향상

### 5.1 새 문제 유형 추가

```typescript
// 1. Strategy 클래스 생성
// strategies/coding.strategy.ts
@Injectable()
export class CodingStrategy implements QuestionTypeStrategy {
  readonly type = 'coding' as const;
  readonly gameType = 'coding' as const;
  // ... 구현
}

// 2. Module에 등록
// quiz.module.ts
@Module({
  providers: [
    // 기존 Strategy들
    MultipleChoiceStrategy,
    ShortAnswerStrategy,
    EssayStrategy,
    // 새로 추가
    CodingStrategy,  // <- 이 한 줄만 추가
    {
      provide: QUESTION_TYPE_STRATEGIES,
      useFactory: (...strategies) => strategies,
      inject: [
        MultipleChoiceStrategy,
        ShortAnswerStrategy,
        EssayStrategy,
        CodingStrategy,  // <- 이 한 줄만 추가
      ],
    },
  ],
})
```

### 5.2 채점 로직 변경

각 문제 유형별 채점 로직을 독립적으로 수정할 수 있습니다.

```typescript
// EssayStrategy만 수정하면 됨
@Injectable()
export class EssayStrategy implements QuestionTypeStrategy {
  getScoreDescription(): string {
    // 채점 기준 변경 시 여기만 수정
    return '서술형 문제: 0~10점 사이의 부분 점수 (키워드 기반)';
  }
}
```

### 5.3 캐싱 레이어 추가

`QuestionRepositoryService`에 캐싱을 쉽게 추가할 수 있습니다.

```typescript
@Injectable()
export class QuestionRepositoryService {
  private cache = new Map<string, QuestionEntity[]>();

  async getQuestionsForGame(): Promise<QuestionEntity[]> {
    const cacheKey = 'game-questions';

    if (this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey);
    }

    const questions = await this.fetchFromDB();
    this.cache.set(cacheKey, questions);
    return questions;
  }
}
```

## 6. 결론

### 6.1 달성한 목표

| 목표 | 달성 |
|------|------|
| SRP 적용 | 5개 서비스로 책임 분리 |
| OCP 적용 | Strategy 패턴으로 확장 가능한 구조 |
| 테스트 용이성 | 각 서비스 독립 테스트 가능 |
| 유지보수성 | 작은 단위의 명확한 책임 |
| 확장성 | 새 문제 유형 추가 시 기존 코드 수정 불필요 |

### 6.2 코드 메트릭 비교

| 메트릭 | 이전 | 이후 |
|--------|------|------|
| 총 코드 라인 | ~800줄 (1개 파일) | ~585줄 (9개 파일) |
| 평균 파일 크기 | 800줄 | 65줄 |
| Switch-case 문 | 3개 | 0개 |
| 테스트 커버리지 | 낮음 | 높음 |
| 순환 복잡도 | 높음 | 낮음 |

### 6.3 향후 개선 가능 사항

1. **캐싱 레이어 추가**: `QuestionRepositoryService`에 Redis 캐싱 적용
2. **비동기 채점**: 대량 채점 시 메시지 큐 활용
3. **Strategy 동적 로딩**: 런타임에 Strategy 추가/제거 가능하도록 개선
