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
