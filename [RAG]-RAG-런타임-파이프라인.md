## RAG 시스템: 문제 생성 및 평가 (Runtime Pipeline)

![이미지](https://github.com/user-attachments/assets/afa54be3-d7b0-4e69-aa9f-967446b22281)

### 1단계: 문제 생성 스케줄러

실시간 생성 시 발생하는 높은 Latency(10~20초)를 해결하기 위해 **배치(Batch) 방식**의 스케줄러를 설계했습니다. 사용자가 적은 시간대에 문제 은행을 자동으로 채우는 방식을 지향합니다.

### 2단계: 카테고리 조회 및 선정

DB에 적재된 카테고리 중 출제 빈도가 낮거나 최신화가 필요한 주제를 우선적으로 선정합니다. 이는 시스템이 특정 주제에 편중되지 않고 고른 지식 범위를 커버하도록 돕습니다.

### 3단계: HyDE 기반 의미론적 영문 쿼리 생성

사용자의 단순 키워드를 검색 쿼리로 바로 사용하지 않습니다.

- **HyDE 적용**: `packages/rag/hyde_generator.py`가 카테고리(`category.name` + `category.path`)를 입력으로 받아, 검색 대상 문서와 유사한 어조의 **의미론적 영문 가상 답변(HyDE)** 을 생성합니다. 이 가상 문서를 임베딩해 검색 쿼리로 사용합니다.
- **확장 가능성**: 향후 "관련 개념/대조군" 추출(예: TCP↔UDP)을 추가할 수 있도록 카테고리 메타데이터는 보존되어 있지만, 현재 운영 파이프라인은 HyDE 단일 쿼리만 사용합니다.

### 4단계: Vector + Reranker 2-stage 검색

- **방식**: 1차 `cosine similarity` Top-K(`retrieve_similar_chunks`) → 2차 **Clova Reranker**로 cited 청크만 유지(`retrieve_chunks_with_reranker`).
- **의도**: 임베딩 단계에서 후보군을 넓게 잡고, Reranker가 실제로 인용한(`cited_doc_ids`) 청크만 다음 단계로 넘겨 정밀도를 확보합니다.
- **Hybrid 검색 함수(`retrieve_hybrid_chunks`, vector_weight=0.7)는 코드에 존재하지만 현재 메인 파이프라인에서는 사용되지 않습니다.**

### 5단계: LLM 기반 문제 생성

검색된 청크들을 컨텍스트로 활용하여 문제를 생성합니다.

- **페르소나**: "한국 IT 기업의 까다로운 면접관"
- **규칙**: 비교 문제 필수 포함, 실무 상황 제시, JSON Schema를 통한 구조화된 응답 강제. 각 문제를 생성할 때 사용된 청크의 ID를 매핑하여 근거를 명확히 합니다.

### 6단계: RAGAS 검증

생성된 문제의 품질을 수치화하여 검증합니다 (`packages/rag/evaluator.py`).

1. **Faithfulness** (생성된 문제·정답이 컨텍스트에 충실한지) — 임계값 `≥ 0.9`
2. **Answer Relevancy** (질문과 정답이 의미적으로 일치하는지) — 임계값 `≥ 0.7`
- 두 임계값을 모두 통과한 문제만 합격(`passed`)으로 분류됩니다.
- DB에 저장 시 `quality_score`는 `faithfulness * 0.7 + answer_relevancy * 0.3` 가중 평균을 사용합니다 (`question_saver.py`).
- 별도의 "LLM as Judge" 단계는 현재 파이프라인에 포함되지 않습니다.

### 7단계: DB 적재

최종 합격한 문제는 `questions` 테이블에 저장됩니다. 인용된 청크 ID들과 quality_score, 모델명도 함께 기록되어 출처 추적이 가능합니다.

> 📌 향후 계획: 추천을 위해 문제 자체를 임베딩 컬럼으로 저장하는 방식은 검토 단계이며, 현재 `Question` 엔티티에는 별도의 임베딩 컬럼이 없습니다.
