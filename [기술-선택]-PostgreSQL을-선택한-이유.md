# PostgreSQL 선택 이유

## 1. 개요

본 프로젝트는 퀴즈 대결 기반 학습 플랫폼으로, 사용자 간 실시간 퀴즈 대결, 문제 관리, 티어 시스템, 오답 노트 등의 기능을 제공합니다. 데이터베이스로 **PostgreSQL 18.1**을 선택했으며, 이는 프로젝트의 요구사항과 PostgreSQL의 강력한 기능들이 잘 부합하기 때문입니다.

## 2. 프로젝트 요구사항 분석

### 2.1 핵심 도메인

- **Quiz**: 문제 생성, 관리 및 카테고리 분류
- **Match**: 1:1 퀴즈 대결 및 라운드 관리
- **User**: 사용자 인증 (OAuth), 프로필, 통계
- **Tier**: 티어 시스템 및 히스토리 추적
- **Problem Bank**: 오답 노트 기능

### 2.2 데이터 특성

1. **복잡한 데이터 구조**: 문제(Question)의 경우 객관식/단답형/서술형에 따라 다른 형태의 데이터 저장 필요
2. **계층적 데이터**: 카테고리는 계층 구조 (예: `DB > SQL > JOIN`)
3. **관계형 데이터**: 사용자-매치-라운드-문제 간 복잡한 관계
4. **열거형 데이터**: 문제 타입, 매치 타입, OAuth 제공자 등
5. **대용량 ID**: 향후 확장성을 고려한 bigint 사용

## 3. PostgreSQL 선택 이유

### 3.1 JSONB 타입 지원

#### 문제점
객관식 문제는 다음과 같은 복잡한 구조를 가집니다:
```json
{
  "question": "SELECT 문에서 중복을 제거하는 키워드는?",
  "options": {
    "A": "DISTINCT",
    "B": "UNIQUE",
    "C": "DIFFERENT",
    "D": "REMOVE"
  }
}
```

단답형과 서술형은 단순 문자열입니다:
```
"서브쿼리란?"
```

이렇게 타입별로 다른 데이터 구조를 저장해야 하는데, 전통적인 RDBMS에서는:
- **옵션 1**: 각 타입별로 별도 테이블 생성 → 조인 증가, 복잡도 상승
- **옵션 2**: 모든 필드를 별도 컬럼으로 → NULL 값 많아짐, 스키마 유연성 부족

#### 해결책: JSONB
PostgreSQL의 **JSONB** 타입을 활용하여 유연하게 데이터를 저장:

```typescript
@Entity('questions')
export class Question {
  @Column({ type: 'jsonb', nullable: false })
  content: string | object;
}
```

**JSONB의 장점**:
1. **유연성**: 객관식은 객체, 단답형/서술형은 문자열로 저장 가능
2. **인덱싱**: GIN 인덱스를 통한 빠른 검색 가능
3. **검증**: 애플리케이션 레벨에서 타입 가드를 통한 타입 안전성 확보
4. **바이너리 저장**: JSON 대비 저장 공간 효율적이고 쿼리 성능 우수

**실제 사용 예시**:
```sql
-- 객관식 문제
INSERT INTO questions (content, question_type) VALUES
  ('{"question": "HTTP와 HTTPS의 차이는?", "options": {"A": "보안", "B": "속도", "C": "포트", "D": "프로토콜"}}', 'multiple');

-- 단답형 문제
INSERT INTO questions (content, question_type) VALUES
  ('서브쿼리란?', 'short');
```

### 3.2 네이티브 ENUM 타입

프로젝트에서 여러 열거형 데이터를 사용합니다:
- 문제 타입: `multiple`, `short`, `essay`
- 매치 타입: `multi`, `single`
- OAuth 제공자: `google`, `kakao`, `naver`, `github`

PostgreSQL의 네이티브 ENUM 타입 사용:

```typescript
@Column({
  type: 'enum',
  enum: ['multiple', 'short', 'essay'],
  name: 'question_type',
})
questionType: 'multiple' | 'short' | 'essay' | null;
```

**ENUM의 장점**:
1. **타입 안전성**: DB 레벨에서 유효하지 않은 값 입력 방지
2. **저장 공간 효율**: 문자열 대비 작은 저장 공간 (내부적으로 정수로 저장)
3. **명확한 의도**: 스키마만 봐도 허용되는 값 파악 가능
4. **인덱스 효율**: VARCHAR 대비 인덱스 크기 작고 성능 우수

**대안 비교**:
- MySQL ENUM: 값 순서에 의존적, 변경 시 제약사항 많음
- VARCHAR + CHECK 제약: 저장 공간 비효율, 성능 낮음
- PostgreSQL ENUM: 유연한 변경 지원, 타입 안전성, 성능 우수

### 3.3 계층형 데이터 처리 (Self-Referencing)

카테고리는 계층 구조를 가집니다:
```
DB
├── SQL
│   ├── JOIN
│   ├── 서브쿼리
│   └── 집계함수
└── NoSQL
    ├── MongoDB
    └── Redis
```

Self-referencing 외래키로 구현:

```typescript
@Entity('categories')
export class Category {
  @PrimaryGeneratedColumn('increment', { type: 'bigint' })
  id: number;

  @Column({ type: 'bigint', nullable: true, name: 'parent_id' })
  parentId: number | null;

  @ManyToOne(() => Category, (category) => category.children)
  @JoinColumn({ name: 'parent_id' })
  parent: Category | null;

  @OneToMany(() => Category, (category) => category.parent)
  children: Category[];
}
```

**PostgreSQL의 계층 쿼리 지원**:
1. **재귀 CTE (Common Table Expression)**: 전체 계층 조회 가능
```sql
WITH RECURSIVE category_tree AS (
  SELECT id, name, parent_id, 1 AS depth
  FROM categories
  WHERE parent_id IS NULL

  UNION ALL

  SELECT c.id, c.name, c.parent_id, ct.depth + 1
  FROM categories c
  INNER JOIN category_tree ct ON c.parent_id = ct.id
)
SELECT * FROM category_tree;
```

2. **무한 루프 방지**: CYCLE 절을 통한 순환 참조 탐지
3. **성능**: 인덱스를 통한 효율적인 부모-자식 관계 탐색

### 3.4 고급 인덱싱 기능

프로젝트의 주요 쿼리 패턴:
1. 문제 조회: 난이도, 타입, 사용 빈도, 품질 점수 기반
2. 매치 조회: 사용자별, 기간별 통계
3. 카테고리 검색: 계층 구조 탐색

PostgreSQL 인덱스 활용:

```typescript
// 복합 인덱스 예시
@Index(['difficulty', 'questionType', 'usageCount', 'qualityScore'])

// 부분 인덱스 예시
@Index('idx_active_questions', { where: 'is_active = true' })

// GIN 인덱스 (JSONB용)
CREATE INDEX idx_question_content_gin ON questions USING GIN (content);
```

**PostgreSQL 인덱스의 장점**:
1. **GIN/GiST 인덱스**: JSONB, 배열, 전문 검색에 최적화
2. **부분 인덱스**: 조건을 만족하는 행만 인덱싱하여 공간 절약
3. **표현식 인덱스**: 함수 결과에 대한 인덱스 생성 가능
4. **BRIN 인덱스**: 시계열 데이터에 효율적

### 3.5 트랜잭션과 동시성 제어

퀴즈 대결 시나리오:
1. 두 사용자가 동시에 같은 문제에 답변 제출
2. 라운드 결과 계산 및 점수 업데이트
3. 티어 변경 및 히스토리 기록

PostgreSQL의 **MVCC (Multi-Version Concurrency Control)**:
- **비차단 읽기**: SELECT 시 락을 걸지 않아 동시성 향상
- **행 수준 락**: 필요한 행만 잠금
- **트랜잭션 격리 수준**: Read Committed, Repeatable Read, Serializable 지원

```typescript
// TypeORM 트랜잭션 예시
await this.dataSource.transaction(async (manager) => {
  // 1. 라운드 답변 저장
  await manager.save(RoundAnswer, answers);

  // 2. 사용자 통계 업데이트
  await manager.increment(UserStatistics, { userId }, 'totalMatches', 1);

  // 3. 티어 변경 시 히스토리 기록
  if (tierChanged) {
    await manager.save(UserTierHistory, tierHistory);
  }
});
```

### 3.6 확장성과 성능

#### Bigint 지원
향후 대용량 데이터를 고려하여 모든 ID를 bigint로 설계:

```typescript
@PrimaryGeneratedColumn('increment', { type: 'bigint' })
id: number;
```

- **범위**: -9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807
- **충분한 용량**: 수십억 개 이상의 레코드 지원

#### 파티셔닝 지원 (향후 확장)
PostgreSQL 10+의 선언적 파티셔닝:
- 매치 데이터를 날짜별로 파티션
- 오래된 데이터는 아카이브
- 쿼리 성능 향상

#### 병렬 쿼리
- 대용량 테이블 스캔 시 자동 병렬 처리
- 집계 쿼리 성능 향상

### 3.7 생태계와 호환성

**TypeORM 완벽 지원**:
- PostgreSQL 특화 기능을 TypeORM에서 모두 활용 가능
- Decorator 기반의 직관적인 엔티티 정의
- Migration 자동 생성

**Node.js 생태계**:
- `pg` 드라이버: 안정적이고 성능 우수
- NestJS와의 완벽한 통합

**Docker 지원**:
```yaml
postgres:
  image: postgres:18.1
  environment:
    POSTGRES_DB: boostcamp
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: postgres
```

## 4. 다른 DB와의 비교

### 4.1 vs MySQL

| 특성 | PostgreSQL | MySQL |
|------|-----------|-------|
| JSONB | ✅ 완벽 지원 (인덱싱, 연산자) | ⚠️ JSON만 지원 (문자열 저장) |
| ENUM | ✅ 네이티브, 유연한 변경 | ⚠️ 순서 의존적, 변경 제약 |
| 계층 쿼리 | ✅ 재귀 CTE 네이티브 지원 | ❌ 별도 확장 필요 |
| 표준 준수 | ✅ SQL 표준 엄격히 준수 | ⚠️ 비표준 확장 많음 |

### 4.2 vs MongoDB

| 특성 | PostgreSQL | MongoDB |
|------|-----------|----------|
| 스키마 | ✅ 명확한 스키마, 타입 안전성 | ❌ 스키마리스, 런타임 오류 가능 |
| 관계 | ✅ 외래키, 조인 최적화 | ⚠️ 애플리케이션 레벨 처리 |
| 트랜잭션 | ✅ 완벽한 ACID | ⚠️ 제한적 (4.0+에서 개선) |
| 복잡한 쿼리 | ✅ SQL의 강력한 표현력 | ⚠️ Aggregation Pipeline 학습 곡선 |
| 데이터 일관성 | ✅ 제약조건으로 보장 | ❌ 애플리케이션에서 보장 필요 |

- 본 프로젝트는 관계형 데이터가 핵심 (사용자-매치-라운드-문제)
- 데이터 일관성과 무결성이 중요
- 복잡한 집계 쿼리 필요 (통계, 랭킹)
- JSONB로 유연성도 확보 가능

## 5. 향후 확장 가능성

### 5.1 전문 검색 (Full-Text Search)
PostgreSQL의 tsvector 타입 활용 가능:
```sql
-- 문제 내용 전문 검색
ALTER TABLE questions ADD COLUMN content_search tsvector;
CREATE INDEX idx_content_search ON questions USING GIN(content_search);

UPDATE questions
SET content_search = to_tsvector('korean', content::text);
```

### 5.2 벡터 검색 (pgvector)
유사 문제 추천을 위한 벡터 유사도 검색:
```sql
CREATE EXTENSION vector;

ALTER TABLE questions ADD COLUMN embedding vector(1536);
CREATE INDEX ON questions USING ivfflat (embedding vector_cosine_ops);

-- 유사 문제 검색
SELECT * FROM questions
ORDER BY embedding <=> '[...]'::vector
LIMIT 5;
```

### 5.3 파티셔닝
대용량 매치 데이터 관리:
```sql
CREATE TABLE matches (
  id bigint,
  created_at timestamp,
  ...
) PARTITION BY RANGE (created_at);

CREATE TABLE matches_2024_01 PARTITION OF matches
  FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

## 6. 결론

PostgreSQL을 선택한 이유는 다음과 같습니다.

1. **JSONB**: 유연한 데이터 구조 저장 (객관식 문제의 복잡한 구조)
2. **ENUM**: 타입 안전한 열거형 데이터 관리
3. **계층 쿼리**: 카테고리 계층 구조의 효율적 처리
4. **트랜잭션**: 안정적인 동시성 제어
5. **표준 준수**: SQL 표준에 충실하여 이식성 높음
6. **생태계**: TypeORM, NestJS와의 완벽한 호환

