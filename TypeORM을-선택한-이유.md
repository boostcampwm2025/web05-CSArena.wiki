# TypeORM 선택 이유

## 1. 개요

본 프로젝트는 NestJS 기반의 백엔드 서버를 구축하며, ORM(Object-Relational Mapping)으로 **TypeORM**을 선택했습니다. 이는 팀의 경험과 기술 스택, 그리고 프로젝트 요구사항을 종합적으로 고려한 결정입니다.

## 2. 팀 상황 및 기술 스택

### 2.1 팀원 배경

프로젝트 팀원 대부분이 **이전 프로젝트에서 TypeORM을 사용한 경험**이 있었습니다.

- **학습 곡선 최소화**: 새로운 ORM을 학습하는 시간을 절약하고 개발 생산성 극대화
- **베스트 프랙티스 공유**: 팀원들의 TypeORM 사용 노하우를 프로젝트에 바로 적용
- **문제 해결 능력**: TypeORM의 일반적인 이슈와 해결 방법에 대한 선험적 지식 보유
- **코드 리뷰 효율성**: 익숙한 도구를 사용하여 더 깊이 있는 코드 리뷰 가능

### 2.2 기술 스택 통일

**NestJS + TypeScript + TypeORM** 조합의 시너지:

```typescript
// NestJS에서 TypeORM 통합
@Module({
  imports: [
    TypeOrmModule.forRootAsync({
      useFactory: (configService: ConfigService) => ({
        type: 'postgres',
        host: configService.get('DB_HOST'),
        // ... 설정
      }),
      inject: [ConfigService],
    }),
  ],
})
export class AppModule {}
```

- **공식 지원**: NestJS가 공식적으로 TypeORM을 지원하며 `@nestjs/typeorm` 패키지 제공
- **타입 안전성**: TypeScript의 강력한 타입 시스템을 DB 레벨까지 확장
- **데코레이터 기반**: NestJS의 데코레이터 스타일과 일관된 코드 작성 가능

## 3. TypeORM의 기능적 장점

### 3.1 TypeScript 네이티브 지원

TypeORM은 **TypeScript로 작성된** ORM으로, TypeScript의 모든 기능을 완벽히 활용합니다.

#### 타입 안전성

```typescript
@Entity('questions')
export class Question {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @Column({
    type: 'enum',
    enum: ['multiple', 'short', 'essay'],
    name: 'question_type',
  })
  questionType: 'multiple' | 'short' | 'essay' | null;

  @Column({ type: 'jsonb', nullable: false })
  content: string | object;

  @Column({ type: 'text', name: 'correct_answer' })
  correctAnswer: string;
}
```

**장점**:
- 컴파일 타임에 타입 오류 감지
- IDE의 자동완성 및 타입 힌트 지원
- 리팩토링 시 안전성 보장
- 런타임 오류 최소화

#### 타입 추론

```typescript
// 타입이 자동으로 추론됨
const question = await this.questionRepository.findOne({
  where: { id: 1 },
});

// question의 타입: Question | null
if (question) {
  // TypeScript가 question의 모든 프로퍼티를 알고 있음
  console.log(question.questionType); // 'multiple' | 'short' | 'essay' | null
}
```

### 3.2 데코레이터 기반 Entity 정의

직관적이고 선언적인 엔티티 정의:

```typescript
@Entity('users')
export class User {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @Column({ type: 'varchar', nullable: false })
  nickname: string;

  @Column({
    type: 'enum',
    enum: ['google', 'kakao', 'naver', 'github'],
    name: 'oauth_provider',
  })
  oauthProvider: 'google' | 'kakao' | 'naver' | 'github' | null;

  @OneToOne(() => UserStatistics, (statistics) => statistics.user)
  statistics: UserStatistics;

  @OneToMany(() => UserTierHistory, (history) => history.user)
  tierHistories: UserTierHistory[];
}
```

**장점**:
- **가독성**: 테이블 구조가 한눈에 파악됨
- **유지보수성**: 컬럼 추가/수정이 명확하고 안전함
- **문서화**: 코드 자체가 스키마 문서 역할
- **일관성**: NestJS의 다른 데코레이터들과 통일된 스타일

### 3.3 강력한 Query Builder

**Query Builder의 장점**
1. **타입 안전성**: 컬럼명 오타 방지
2. **재사용성**: 쿼리 로직을 함수로 분리 가능
3. **조건부 쿼리**: 동적으로 WHERE 절 추가 가능
4. **성능 최적화**: 필요한 컬럼만 SELECT 가능
5. **Raw SQL 혼용**: 복잡한 부분은 Raw SQL 사용 가능

```typescript
// 조건부 쿼리 예시
const queryBuilder = this.questionRepository.createQueryBuilder('q');

if (category) {
  queryBuilder.andWhere('q.categoryId = :categoryId', { categoryId: category });
}

if (difficulty) {
  queryBuilder.andWhere('q.difficulty = :difficulty', { difficulty });
}

const questions = await queryBuilder.getMany();
```

### 3.4 트랜잭션 지원

```typescript
@Transaction()
async createMatchWithRounds(
  @TransactionManager() manager: EntityManager,
  matchData: CreateMatchDto,
): Promise<Match> {
  const match = await manager.save(Match, matchData);
  const rounds = await manager.save(Round, matchData.rounds);
  return match;
}
```

### 3.5 Repository 패턴

클린 아키텍처 구현:

```typescript
@Injectable()
export class QuizService {
  constructor(
    @InjectRepository(Question)
    private readonly questionRepository: Repository<Question>,
  ) {}

  async generateQuestion(): Promise<Question[]> {
    // Repository 메서드 활용
    const questions = await this.questionRepository.find({
      where: { isActive: true },
      order: { usageCount: 'ASC' },
      take: 5,
    });

    return questions;
  }
}
```

**커스텀 Repository**:
```typescript
@EntityRepository(Question)
export class QuestionRepository extends Repository<Question> {
  async findActiveQuestions(): Promise<Question[]> {
    return this.find({ where: { isActive: true } });
  }

  async findByDifficultyRange(
    min: number,
    max: number,
  ): Promise<Question[]> {
    return this.createQueryBuilder('q')
      .where('q.difficulty BETWEEN :min AND :max', { min, max })
      .getMany();
  }
}
```

**장점**:
- **관심사 분리**: 비즈니스 로직과 DB 액세스 분리
- **테스트 용이성**: Repository를 Mock으로 대체 가능
- **재사용성**: 공통 쿼리를 Repository 메서드로 추상화

### 3.6 PostgreSQL 특화 기능 지원

TypeORM은 PostgreSQL의 고급 기능을 완벽히 지원합니다.

#### JSONB
```typescript
@Column({ type: 'jsonb' })
content: object;

// 쿼리에서 JSONB 연산자 사용
const questions = await this.questionRepository
  .createQueryBuilder('q')
  .where("q.content->>'question' ILIKE :search", { search: '%HTTP%' })
  .getMany();
```

#### ENUM
```typescript
@Column({
  type: 'enum',
  enum: ['multiple', 'short', 'essay'],
})
questionType: 'multiple' | 'short' | 'essay';
```

#### Array
```typescript
@Column({ type: 'text', array: true })
tags: string[];
```

#### 커스텀 타입
```typescript
@Column({ type: 'vector', length: 1536 })
embedding: number[];  // pgvector 지원
```

## 4. 다른 ORM과의 비교

### 4.1 vs Prisma

| 특성 | TypeORM | Prisma |
|------|---------|--------|
| 타입 생성 | 데코레이터 기반 | 스키마 파일 기반 |
| 학습 곡선 | 보통 (팀 경험 있음) | 쉬움 |
| 관계 매핑 | 명시적, 양방향 가능 | 자동, 단방향만 |
| Raw SQL | QueryBuilder + Raw 혼용 | 제한적 |
| NestJS 통합 | 공식 지원 | 서드파티 필요 |
| PostgreSQL 특화 | 완벽 지원 | 제한적 |

**TypeORM 선택 이유**:
- 팀원들이 이미 익숙함
- 복잡한 관계 매핑에 유리
- PostgreSQL의 모든 기능 활용 가능
- NestJS 공식 지원

### 4.2 vs Sequelize

| 특성 | TypeORM | Sequelize |
|------|---------|-----------|
| 언어 | TypeScript 네이티브 | JavaScript 기반 |
| 타입 안전성 | 완벽 | 별도 타입 정의 필요 |
| 데코레이터 | ✅ 지원 | ❌ 미지원 |
| Active Record | ✅ 지원 | ❌ 미지원 |
| PostgreSQL 지원 | 완벽 | 기본적 |

**TypeORM 선택 이유**:
- TypeScript 프로젝트에 최적화
- 더 현대적인 API
- 데코레이터 기반의 직관적 코드

### 4.3 vs Knex.js

| 특성 | TypeORM | Knex.js |
|------|---------|---------|
| 수준 | ORM | Query Builder |
| 엔티티 매핑 | 자동 | 수동 |
| 타입 안전성 | 완벽 | 제한적 |
| 학습 곡선 | 보통 | 낮음 |
| 생산성 | 높음 | 중간 |

**TypeORM 선택 이유**:
- 엔티티 자동 매핑으로 생산성 향상
- 타입 안전성 보장
- 보일러플레이트 코드 감소

## 5. 개발 경험 (DX, Developer Experience)

### 5.1 IDE 지원

- **자동완성**: 엔티티 프로퍼티, Repository 메서드
- **타입 힌트**: 파라미터 타입, 반환 타입
- **리팩토링**: 안전한 이름 변경, 이동
- **에러 감지**: 컴파일 타임에 오타 및 타입 오류 발견

### 5.2 디버깅

```typescript
// 개발 환경에서 쿼리 로그 자동 출력
TypeOrmModule.forRootAsync({
  useFactory: (configService: ConfigService) => ({
    // ...
    logging: configService.get('NODE_ENV') === 'development',
  }),
});

// 출력 예시:
// query: SELECT * FROM "questions" WHERE "is_active" = $1 -- PARAMETERS: [true]
```

### 5.3 에러 메시지

명확한 에러 메시지로 빠른 문제 해결:
```
EntityNotFoundError: Could not find any entity of type "Question" matching: 123
QueryFailedError: duplicate key value violates unique constraint "users_email_key"
```

## 6. 장단점 종합

### 장점

1. **팀 경험**: 대부분의 팀원이 이미 TypeORM 사용 경험 보유
2. **타입 안전성**: TypeScript 네이티브로 완벽한 타입 추론
3. **NestJS 통합**: 공식 지원으로 매끄러운 통합
4. **PostgreSQL 지원**: JSONB, ENUM 등 고급 기능 완벽 지원
5. **Query Builder**: 타입 안전한 복잡한 쿼리 작성
6. **Repository 패턴**: 클린 아키텍처 구현에 유리

### 단점 및 대응

1. **학습 곡선**:
   - **문제**: 초보자에게는 복잡할 수 있음
   - **대응**: 팀원 대부분이 경험 보유로 문제 없음

2. **성능**:
   - **문제**: 매우 복잡한 쿼리에서 Raw SQL 대비 느릴 수 있음
   - **대응**: Query Builder에서 Raw SQL 혼용 가능

3. **Migration 충돌**:
   - **문제**: 여러 개발자가 동시에 Migration 생성 시 충돌 가능
   - **대응**: PR 단위로 Migration 관리, 코드 리뷰 철저

## 7. 결론

### 팀 관점
1. **경험 활용**: 팀원 대부분이 TypeORM 사용 경험 보유
2. **생산성**: 학습 시간 절약, 즉시 개발 착수 가능
3. **협업 효율**: 익숙한 도구로 원활한 커뮤니케이션

### 기술 관점
1. **타입 안전성**: TypeScript의 강력한 타입 시스템 활용
2. **NestJS 통합**: 공식 지원으로 매끄러운 통합
3. **PostgreSQL**: JSONB, ENUM 등 고급 기능 완벽 지원
4. **관계 매핑**: 복잡한 비즈니스 로직을 직관적으로 표현
5. **유지보수성**: 데코레이터 기반의 명확한 코드

### 프로젝트 적합성
- 퀴즈 대결 플랫폼의 복잡한 도메인 모델을 효과적으로 구현
- PostgreSQL의 강력한 기능을 최대한 활용
- 팀의 개발 속도와 코드 품질을 동시에 향상
