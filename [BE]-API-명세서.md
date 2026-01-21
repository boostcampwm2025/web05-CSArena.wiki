# 문제은행 API 명세

**Base URL**: `http://localhost:4000/api`

## 인증

모든 문제은행 API는 JWT 인증 필수

```
Authorization: Bearer <ACCESS_TOKEN>
```

---

## 1. 문제 목록 조회

```
GET /problem-bank
```

### Query Parameters

| 파라미터 | 타입 | 기본값 | 설명 |
|---------|------|--------|------|
| `categoryIds` | `number[]` | - | 카테고리 ID (대분류 전달 시 하위 소분류 자동 포함) |
| `difficulty` | `string` | - | `easy`, `medium`, `hard` |
| `result` | `string` | - | `correct`, `incorrect`, `partial` |
| `isBookmarked` | `boolean` | - | `true`, `false` |
| `search` | `string` | - | 문제 내용 검색 (JSONB 지원) |
| `page` | `number` | `1` | 페이지 번호 (>= 1) |
| `limit` | `number` | `10` | 페이지 크기 (>= 1) |

### 응답 (200 OK)

```typescript
{
  items: ProblemBankItem[];
  totalPages: number;
  currentPage: number;
}
```

**ProblemBankItem**

```typescript
{
  id: number;                                        // 문제은행 ID
  questionId: number;                                // 원본 문제 ID
  questionContent: string;                           // 문제 내용
  categories: string[];                              // ["대분류", "소분류"]
  difficulty: "easy" | "medium" | "hard";           // 난이도
  answerStatus: "correct" | "incorrect" | "partial"; // 정답 상태
  isBookmarked: boolean;                            // 북마크 여부
  userAnswer: string;                               // 사용자 답변
  correctAnswer: string;                            // 정답
  aiFeedback: string;                               // AI 피드백
  solvedAt: string;                                 // ISO 8601 날짜
}
```

### 예시

```bash
GET /problem-bank?categoryIds=1&difficulty=easy&page=1&limit=10
GET /problem-bank?result=correct&isBookmarked=true
GET /problem-bank?search=binary
```

---

## 2. 통계 조회

```
GET /problem-bank/statistics
```

### 응답 (200 OK)

```typescript
{
  totalSolved: number;      // 총 문제 수
  correctCount: number;     // 정답 수
  incorrectCount: number;   // 오답 수
  partialCount: number;     // 부분 정답 수
  correctRate: number;      // 정답률 (소수점 1자리)
}
```

---

## 3. 북마크 업데이트

```
PATCH /problem-bank/:id/bookmark
```

### Request Body

```json
{
  "isBookmarked": true
}
```

### 응답

- **200 OK**: 성공 (응답 본문 없음)
- **404 Not Found**: 문제 없음 또는 권한 없음

---

## 4. 카테고리 목록 조회

```
GET /quiz/categories
```

**인증 불필요**

### 응답 (200 OK)

```typescript
Array<{
  id: number;
  name: string;
  parentId: number | null;
  parent: Category | null;
}>
```

---

## 난이도 매핑

| DB 값 | API 응답 |
|-------|---------|
| 1-2   | `easy` |
| 3     | `medium` |
| 4-5   | `hard` |
| null  | `medium` |

---

## 에러 응답

**400 Bad Request**
```json
{
  "statusCode": 400,
  "message": ["validation error messages"],
  "error": "Bad Request"
}
```

**401 Unauthorized**
```json
{
  "statusCode": 401,
  "message": "Unauthorized"
}
```

**404 Not Found**
```json
{
  "statusCode": 404,
  "message": "Problem bank entry not found"
}
```

# 싱글플레이 API 명세

## 1. 카테고리 목록 조회
```
  GET api/singleplay/categories
```
  게임에 사용 가능한 대분류 카테고리 목록을 조회합니다.

```
  Request

  GET /api/singleplay/categories
  Authorization: Bearer {token}

  Response

  {
    "categories": [
      {
        "id": 1,
        "name": "DB"
      },
      {
        "id": 2,
        "name": "네트워크"
      }
    ]
  }
```

  Status Codes

  - 200 OK: 성공
  - 401 Unauthorized: 인증 실패
  - 500 Internal Server Error: 서버 오류

  ---
 ## 2. 문제 요청 (게임 시작)
```
  GET api/singleplay/questions
```

  선택한 카테고리의 문제 10개를 조회하고 게임을 시작합니다.

```
  Request

  GET /api/singleplay/questions?categoryId=1,2
  Authorization: Bearer {token}
```
  Query Parameters

  | Parameter  | Type     | Required | Description         |
  |------------|----------|----------|---------------------|
  | categoryId | number[] | ✅        | 카테고리 ID 배열 (쉼표로 구분) |

  Request Examples

  ## 단일 카테고리
```
  GET /api/singleplay/questions?categoryId=1
```

  ## 복수 카테고리
```
  GET /api/singleplay/questions?categoryId=1,2,3
```

```
  Response

  {
    "questions": [
      {
        "id": 123,
        "questionType": "multiple",
        "content": "{\"question\":\"TCP의 3-way handshake 과정을 올바르게 설명한 
  것은?\",\"options\":{\"A\":\"SYN → ACK → SYN-ACK\",\"B\":\"SYN → SYN-ACK → ACK\",\"C\":\"ACK → 
  SYN → SYN-ACK\",\"D\":\"SYN-ACK → SYN → ACK\"}}",
        "difficulty": 3,
        "category": ["네트워크", "TCP/IP"]
      },
      {
        "id": 124,
        "questionType": "short",
        "content": "HTTP와 HTTPS의 차이점을 설명하세요.",
        "difficulty": 2,
        "category": ["네트워크", "HTTP"]
      },
      {
        "id": 125,
        "questionType": "essay",
        "content": "데이터베이스 정규화의 목적과 각 정규형에 대해 설명하세요.",
        "difficulty": 5,
        "category": ["DB", "정규화"]
      }
    ]
  }
```

  Question Types

  | Type     | Description           |
  |----------|-----------------------|
  | multiple | 객관식 (A, B, C, D 중 선택) |
  | short    | 단답형                   |
  | essay    | 서술형                   |

  Difficulty Levels

  | Level        | Score | Description |
  |--------------|-------|-------------|
  | 1-2 (Easy)   | 10점   | 쉬움          |
  | 3-4 (Medium) | 20점   | 보통          |
  | 5 (Hard)     | 30점   | 어려움         |

  Status Codes

  - 200 OK: 성공
  - 400 Bad Request: 잘못된 요청 (categoryId 누락 등)
  - 401 Unauthorized: 인증 실패
  - 404 Not Found: 존재하지 않는 카테고리
  - 500 Internal Server Error: 서버 오류

```
  Error Response

  {
    "statusCode": 404,
    "message": "존재하지 않는 카테고리가 있습니다: 999",
    "error": "Not Found"
  }
```

  ---
 ## 3. 답안 제출
```
  POST api/singleplay/submit
```

  문제에 대한 답안을 제출하고 채점 결과를 받습니다.

```
  Request

  POST /api/singleplay/submit
  Authorization: Bearer {token}
  Content-Type: application/json

  {
    "questionId": 123,
    "answer": "B"
  }
```

  Request Body

  | Field      | Type   | Required | Description |
  |------------|--------|----------|-------------|
  | questionId | number | ✅        | 문제 ID       |
  | answer     | string | ✅        | 답안          |

  Answer Format

  - 객관식: "A", "B", "C", "D" 중 하나
  - 단답형/서술형: 문자열

```
  Response

  {
    "grade": {
      "answer": "B",
      "isCorrect": true,
      "score": 10,
      "feedback": "정답입니다!"
    },
    "totalScore": 120
  }
```

  Response Fields

  | Field           | Type    | Description     |
  |-----------------|---------|-----------------|
  | grade.answer    | string  | 제출한 답안          |
  | grade.isCorrect | boolean | 정답 여부           |
  | grade.score     | number  | AI 채점 점수 (0-10) |
  | grade.feedback  | string  | 피드백 메시지         |
  | totalScore      | number  | 현재까지 총점         |

  Scoring Rules

  최종 점수 = (AI 점수 / 10) × 난이도별 만점

  - Easy (난이도 1-2): (score / 10) × 10
  - Medium (난이도 3-4): (score / 10) × 20
  - Hard (난이도 5): (score / 10) × 30

  Status Codes

  - 200 OK: 성공
  - 400 Bad Request: 잘못된 요청
    - 발급받지 않은 문제 ID
    - 이미 답변한 문제
    - 이미 완료된 게임
  - 401 Unauthorized: 인증 실패
  - 404 Not Found: 게임 세션 없음 또는 존재하지 않는 문제
  - 500 Internal Server Error: 채점 오류

```
  Error Responses

  // 발급받지 않은 문제
  {
    "statusCode": 400,
    "message": "요청하지 않은 문제입니다.",
    "error": "Bad Request"
  }

  // 중복 제출
  {
    "statusCode": 400,
    "message": "이미 답변한 문제입니다.",
    "error": "Bad Request"
  }

  // 완료된 게임
  {
    "statusCode": 400,
    "message": "이미 완료된 게임입니다.",
    "error": "Bad Request"
  }

  // 세션 없음
  {
    "statusCode": 404,
    "message": "게임 세션을 찾을 수 없습니다",
    "error": "Not Found"
  }
```

  ---
 ## 4. 게임 종료

```
  POST api/singleplay/end
```

  진행 중인 게임을 명시적으로 종료하고 최종 통계를 받습니다.

```
  Request

  POST /api/singleplay/end
  Authorization: Bearer {token}

  Response

  {
    "message": "게임이 종료되었습니다.",
    "finalStats": {
      "totalQuestions": 10,
      "answeredQuestions": 7,
      "correctAnswers": 5,
      "totalScore": 85
    }
  }
```

  Response Fields

  | Field                        | Type   | Description |
  |------------------------------|--------|-------------|
  | message                      | string | 종료 메시지      |
  | finalStats.totalQuestions    | number | 총 문제 수      |
  | finalStats.answeredQuestions | number | 답변한 문제 수    |
  | finalStats.correctAnswers    | number | 정답 수        |
  | finalStats.totalScore        | number | 최종 점수       |

  Status Codes

  - 200 OK: 성공
  - 401 Unauthorized: 인증 실패
  - 404 Not Found: 게임 세션 없음
  - 500 Internal Server Error: 서버 오류

  Notes

  - 게임 종료 시 세션이 즉시 삭제됩니다
  - 이미 완료된 게임도 종료 가능합니다
  - 모든 문제를 풀면 자동으로 게임이 완료 처리됩니다

  ---

  세션 관리

  자동 정리 (TTL)

  - 진행 중인 게임: 30분 후 자동 삭제
  - 완료된 게임: 5분 후 자동 삭제

  게임 상태

  - playing: 진행 중
  - completed: 완료됨

  ---
  에러 코드 정리

  | Status | Error                 | Description           |
  |--------|-----------------------|-----------------------|
  | 400    | Bad Request           | 잘못된 요청 데이터            |
  | 401    | Unauthorized          | 인증 실패                 |
  | 404    | Not Found             | 리소스 없음 (세션, 문제, 카테고리) |
  | 500    | Internal Server Error | 서버 내부 오류              |

  ---
  ## 사용 예시

  ### 전체 플로우

  1. 카테고리 조회
  curl -X GET "http://localhost:4000/api/singleplay/categories" \
    -H "Authorization: Bearer ${TOKEN}"

  2. 게임 시작 (문제 10개 받기)
  curl -X GET "http://localhost:4000/api/singleplay/questions?categoryId=1,2" \
    -H "Authorization: Bearer ${TOKEN}"

  3. 답안 제출
  curl -X POST "http://localhost:4000/api/singleplay/submit" \
    -H "Authorization: Bearer ${TOKEN}" \
    -H "Content-Type: application/json" \
    -d '{"questionId": 123, "answer": "B"}'

  4. 게임 종료
  curl -X POST "http://localhost:4000/api/singleplay/end" \
    -H "Authorization: Bearer ${TOKEN}"

---

# 마이페이지 API 명세

## 1. 사용자 정보 조회

마이페이지에 필요한 모든 사용자 정보 조회

```
GET /api/users/me
```

**Authentication**: Bearer Token (JWT)

```
Response

{
  "profile": {
    "id": 1,
    "nickname": "username",
    "profileImage": "https://...",
    "email": "user@example.com",
    "oauthProvider": "github",
    "createdAt": "2025-01-15T10:30:00Z"
  },
  "rank": {
    "tier": "gold",
    "tierPoint": 1250,
    "rank": 42
  },
  "level": {
    "level": 42,
    "expPoint": 4200,
    "expForCurrentLevel": 200,
    "expForNextLevel": 100
  },
  "matchStats": {
    "totalMatches": 100,
    "winCount": 60,
    "loseCount": 40,
    "winRate": 60.0
  },
  "problemStats": {
    "totalSolved": 250,
    "correctCount": 180,
    "incorrectCount": 50,
    "partialCount": 20,
    "correctRate": 72.0
  },
  "categoryAnalysis": {
    "strong": [
      { "categoryId": 1, "categoryName": "네트워크", "correctRate": 85.5, "totalCount": 50 }
    ],
    "weak": [
      { "categoryId": 2, "categoryName": "운영체제", "correctRate": 55.0, "totalCount": 30 }
    ],
    "all": [
      { "categoryId": 1, "categoryName": "네트워크", "correctRate": 85.5, "totalCount": 50, "correctCount": 43 },
      { "categoryId": 2, "categoryName": "운영체제", "correctRate": 55.0, "totalCount": 30, "correctCount": 17 }
    ]
  }
}