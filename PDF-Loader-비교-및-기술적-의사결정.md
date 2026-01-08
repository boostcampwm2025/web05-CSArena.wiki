# PDF Loader 비교 및 기술적 의사결정 정리

## 배경

교재 기반 RAG(Retrieval-Augmented Generation)를 구성하는 과정에서 핵심 과제는 **"얼마나 잘 구조화된 단위로 청킹할 수 있는가"**였다.
교재는 이미 목차, 절, 문단, 코드, 표 등으로 **논리적 구조가 명확한 문서**이기 때문에, PDF Loader의 역할은 이를 최대한 **손실 없이 구조화된 텍스트로 변환**하는 것이다.

본 문서에서는 다음 5가지 PDF Loader를 비교하고, 기술적 의사결정 관점에서 결론을 정리한다.

* PyPDFium2
* Fitz (PyMuPDF)
* PyPDF2
* pdfplumber
* PyMuPDF4LLM

---

## PDF Loader별 비교

### 1. PyPDFium2

* **강점**

  * Google PDFium 기반으로 렌더링 정확도가 높음
  * 텍스트, 이미지, 좌표 추출이 안정적
* **한계**

  * 구조 개념 없음 (heading, paragraph 구분 불가)
  * Markdown 변환 직접 구현 필요
* **적합한 경우**

  * PDF 뷰어, 렌더링, 이미지 처리 중심 파이프라인

---

### 2. Fitz (PyMuPDF)

* **강점**

  * 레이아웃 정보(span, line, block)까지 상세 추출 가능
  * 코드 블록, 수식 등 휴리스틱 기반 분리 가능
* **한계**

  * 구조화는 전적으로 사용자 책임
  * Markdown 변환 시 후처리 비용 큼
* **적합한 경우**

  * 커스텀 파서, 정밀 레이아웃 분석이 필요한 경우

---

### 3. PyPDF2

* **강점**

  * API 단순, 의존성 적음
* **한계**

  * 레이아웃 정보 거의 없음
  * 텍스트 순서 뒤섞임 빈번
* **적합한 경우**

  * 메타데이터 수정, 단순 텍스트 추출

---

### 4. pdfplumber

* **강점**

  * 표(table) 추출에 특화
  * 좌표 기반 텍스트 분석 가능
* **한계**

  * 문서 전체 구조(heading/section) 인식 한계
  * Markdown 변환 목적에는 과도한 저수준 API
* **적합한 경우**

  * 표 중심 문서, 재무/리포트 분석

---

### 5. PyMuPDF4LLM

* **강점**

  * PDF를 **LLM 친화적인 Markdown**으로 직접 변환
  * heading, list, paragraph 등 기본 구조 보존
  * RAG용 chunking 전처리 비용 최소화
* **한계**

  * 코드 블록 인식은 휴리스틱 수준
  * 세밀한 커스터마이징에는 한계
* **적합한 경우**

  * 문서 기반 RAG, 교재/기술 문서 처리

---

## 기술적 의사결정 결론

* 교재는 이미 **잘 정형화된 문서**이며,
* RAG 품질은 결국 **청킹 단위의 구조적 일관성**에 크게 의존한다.
* 이 목적에서는 **자연어 텍스트(JSON)보다 Markdown이 가장 적합한 중간 표현**이었다.

여러 PDF Loader를 비교한 결과,

> 교재 기반 RAG를 구성하는 데 있어 가장 비용 대비 효율적인 선택은
> **PDF를 직접 Markdown으로 변환해주는 PyMuPDF4LLM**이었다.

복잡한 커스텀 파서를 직접 구현하기보다,
**문서 구조를 최대한 보존한 Markdown을 기준으로 chunking 전략을 설계하는 것이**
전체 파이프라인의 복잡도와 유지보수 비용을 가장 낮추는 선택이었다.

---

## 결론

* 구조 없는 텍스트 추출 → RAG 품질 저하
* **Markdown 중심 구조화 → 안정적인 chunking → RAG 품질 향상**


> "Markdown helps you represent the structure inherent in PDFs (tables, headings, lists, etc.). LLMs can understand and leverage this structure during tasks like question-answering or summarization." [출처](https://www.appgambit.com/blog/llms-love-structure-using-markdown-for-pdf-analysis)


PDF는 본래 시각적인 문서를 위해 설계되었기 때문에 텍스트만 추출하면 표나 제목, 리스트 등의 구조 정보가 모두 사라지고 평면화(Flatten)됩니다. 마크다운을 사용하면 이러한 문서 고유의 계층 구조를 보존할 수 있어, 모델이 질문 답변이나 요약 시 문서의 구조를 활용해 더 정확한 맥락을 파악할 수 있게 합니다.

➡️ 교재 기반 RAG에서는 PyMuPDF4LLM이 기술적 의사결정에 가장 부합했다.
