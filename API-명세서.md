# 문제은행 API 명세

Base URL: `http://localhost:4000/api`

---

## 1. 문제 목록 조회

```
GET /problem-bank
```

### Query Parameters
| 파라미터 | 타입 | 설명 | 예시 |
|---------|------|------|------|
| categoryIds | number[] | 카테고리 필터 | `1` 또는 `1&categoryIds=2` |
| difficulty | string | 난이도 (`easy`, `medium`, `hard`) | `easy` |
| result | string | 결과 (`correct`, `incorrect`, `partial`) | `correct` |
| isBookmarked | boolean | 북마크 필터 | `true` |
| search | string | 검색 키워드 | `binary` |
| page | number | 페이지 번호 (기본: 1) | `2` |
| limit | number | 페이지 크기 (기본: 10) | `20` |

### 응답 예시
```json
{
  "items": [
    {
      "id": 1,
      "questionId": 5,
      "questionContent": "이진 트리의 최대 깊이를 구하세요.",
      "categories": ["Tree", "Binary Tree"],
      "difficulty": "easy",
      "answerStatus": "correct",
      "isBookmarked": true,
      "userAnswer": "재귀를 사용한 DFS",
      "correctAnswer": "depth = max(left, right) + 1",
      "aiFeedback": "정확한 접근입니다.",
      "solvedAt": "2025-01-19T10:30:00.000Z"
    }
  ],
  "statistics": {
    "totalSolved": 15,
    "correctCount": 8,
    "incorrectCount": 6,
    "partialCount": 1,
    "correctRate": 53.3
  },
  "totalPages": 2,
  "currentPage": 1
}
```

---

## 2. 통계 조회

```
GET /problem-bank/statistics
```

### 응답 예시
```json
{
  "totalSolved": 15,
  "correctCount": 8,
  "incorrectCount": 6,
  "partialCount": 1,
  "correctRate": 53.3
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
- 성공: 200 OK (응답 본문 없음)
- 실패: 404 Not Found

---

## 4. 카테고리 목록 조회

```
GET /quiz/categories
```

### 응답 예시
```json
[
  {
    "id": 1,
    "name": "Database",
    "parentId": null,
    "parent": null
  },
  {
    "id": 2,
    "name": "Indexing",
    "parentId": 1,
    "parent": { "id": 1, "name": "Database", "parentId": null }
  }
]
```

---

## 난이도 매핑

| DB 값 | 반환 값 |
|-------|---------|
| 1, 2 | easy |
| 3 | medium |
| 4, 5 | hard |

---

## 인증

**개발 환경**: `NODE_ENV=development` 시 User ID 1 자동 사용
**프로덕션**: `req.user.id` 사용
