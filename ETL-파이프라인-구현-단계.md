
<img width="1129" height="151" alt="image" src="https://github.com/user-attachments/assets/c3f4c5a1-94ed-4dcf-8bfd-ff2af1ed039f" />


## 1단계: 자료 선정

RAG 시스템을 구축하려면 당연히 데이터가 필요하다. 문제는 "어떤 데이터를 쓸 것인가?"였다.

처음에는 단순하게 생각했다. 인터넷에 PDF 자료가 널려있으니까 적당히 가져다 쓰면 되지 않을까? 하지만 조금만 생각해보면 이게 굉장히 위험한 발상이라는 걸 알 수 있다. RAG 시스템에서 저작권 문제는 생각보다 심각하다.

> "If the data is sourced from copyrighted material, businesses must obtain permission or licenses to use this data legally. Failure to do so can lead to legal disputes and potential financial liabilities."
> 
> 
> — [Legal Foundations, "Legal Considerations with Retrieval Augmented Generation (RAG)"](https://legalfoundations.org.uk/blog/legal-considerations-with-retrieval-augmented-generation-rag/)
> 

실제로 2024년에 Dow Jones와 New York Post가 Perplexity AI를 상대로 소송을 제기한 사례가 있다. RAG 데이터베이스 구축 과정에서 허가 없이 기사를 대량 복제했다는 이유였다.

> "Perplexity AI copied a large number of their articles without permission when constructing the retrieval-augmented database. This large-scale copying behavior in the 'input stage' itself already constitutes copyright infringement, regardless of the final output content."
> 
> 
> — [36Kr, "New Copyright Concerns in Retrieval Augmented Generation (RAG)"](https://eu.36kr.com/en/p/3422429684387205)
> 

RAG의 출력물이 저작권을 침해하지 않더라도, **입력 단계에서 저작물을 무단 복제하는 것 자체가 침해**라는 거다. 이건 우리가 간과하기 쉬운 부분이었다.

<br/>

### 어떻게 해결했는가?

결론부터 말하면, **CC (Creative Commons) 라이선스로 출판된 교재**를 사용하기로 했다.

[Open Textbook Library](https://open.umn.edu/opentextbooks)는 미네소타 대학교의 Open Education Network에서 운영하는 오픈 교재 라이브러리다. 현재 1,760권 이상의 교재가 등록되어 있고, 모두 자유롭게 사용하고 수정하고 배포할 수 있는 라이선스로 제공된다.

우리가 선정한 자료는 다음과 같다:

| 분야 | 교재명 | 라이선스 |
| --- | --- | --- |
| 네트워크 | Computer Networks: A Systems Approach | CC BY 4.0 |
| 데이터베이스 | Database Design - 2nd Edition | CC BY 4.0 |

CC BY 4.0 라이선스는 저작자 표시만 하면 상업적 이용과 2차 저작물 생성이 모두 가능하다. RAG 시스템의 데이터 소스로 사용하기에 법적으로 안전하다.

<br/><br/>

## 2단계: PDF 변환

### 왜 이 단계가 필요했는가?

PDF를 RAG 시스템에 넣으려면 텍스트로 변환해야 한다. 근데 단순히 텍스트만 뽑아내면 될까?

교재는 이미 목차, 절, 문단, 코드, 표 등으로 **논리적 구조가 명확한 문서**다. 문제는 PDF가 본래 "시각적 렌더링"을 위해 설계된 포맷이라는 점이다. 텍스트만 추출하면 제목인지, 본문인지, 코드인지 구분이 안 된다. 구조 정보가 전부 날아가버린다.

RAG 품질은 결국 **청킹 단위의 구조적 일관성**에 크게 의존한다. 구조 없이 평면화된 텍스트를 청킹하면? 검색 품질이 떨어질 게 뻔하다.

<br/>

### 변환 전 준비: 챕터 분할

PDF를 통째로 변환하면 문제가 생긴다. 몇 백장의 문서를 한 번에 처리하면 페이지가 넘어가면서 내용이 중간에 잘리는 경우가 발생한다. 문단이 페이지 경계에서 끊기면 의미 단위가 깨져버린다.

이걸 해결하려면 **논리적인 단위로 먼저 분할**해야 했다. 교재에는 이미 좋은 기준이 있었다. 바로 **목차**다.

목차 페이지를 보고 각 챕터의 시작 페이지를 수동으로 매핑했다:

<img width="410" height="485" alt="image" src="https://github.com/user-attachments/assets/1ca67145-7d4d-4459-81d5-59017d9714f4" />

이렇게 챕터 단위로 나누면:

- 페이지 경계에서 내용이 잘려도, **같은 챕터 내에서는 연속성이 유지**된다
- 이후 노이즈 제거 단계에서 챕터별 특성(첫 페이지 패턴 등)을 활용할 수 있다
- 메타데이터에 챕터 정보를 넣어서 검색 시 필터링이 가능해진다

챕터 단위로 나누는 건 해결했다. 이제 문제는 각 챕터를 **어떤 도구로 변환할 것인가**였다.

그래서 우리의 목표는 명확했다: **PDF의 구조를 최대한 보존하면서 텍스트로 변환하자.**

<br/>

### 어떤 도구를 검토했는가?

PDF Loader는 생각보다 종류가 많다. 우리가 검토한 5가지 도구를 비교하면 다음과 같다:

| 도구 | 강점 | 한계 | 적합한 경우 |
| --- | --- | --- | --- |
| **PyPDFium2** | Google PDFium 기반, 렌더링 정확도 높음 | 구조 개념 없음, Markdown 변환 직접 구현 필요 | PDF 뷰어, 이미지 처리 |
| **Fitz (PyMuPDF)** | 레이아웃 정보 상세 추출 가능 | 구조화는 사용자 책임, 후처리 비용 큼 | 커스텀 파서, 정밀 레이아웃 분석 |
| **PyPDF2** | API 단순, 의존성 적음 | 레이아웃 정보 거의 없음, 텍스트 순서 뒤섞임 | 메타데이터 수정, 단순 추출 |
| **pdfplumber** | 표(table) 추출 특화 | 문서 전체 구조 인식 한계 | 표 중심 문서, 재무 리포트 |
| **PyMuPDF4LLM** | LLM 친화적 Markdown 직접 변환, 구조 보존 | 코드 블록 인식은 휴리스틱 수준 | 문서 기반 RAG, 교재 처리 |

결론부터 말하면, **PyMuPDF4LLM**을 선택했다.

<br/>

### 왜 PyMuPDF4LLM인가?

다른 도구들은 "텍스트 추출" 후에 "구조화"를 별도로 해야 한다. 직접 파서를 만들어야 한다는 뜻이다. 반면 PyMuPDF4LLM은 PDF를 **바로 Markdown으로 변환**해준다. heading, list, paragraph 등 기본 구조가 보존된다.

> "Markdown helps you represent the structure inherent in PDFs (tables, headings, lists, etc.). LLMs can understand and leverage this structure during tasks like question-answering or summarization."
> 
> 
> — [AppGambit, "LLMs Love Structure: Using Markdown for PDF Analysis"](https://www.appgambit.com/blog/llms-love-structure-using-markdown-for-pdf-analysis)
> 

복잡한 커스텀 파서를 직접 구현하는 것보다, **문서 구조를 최대한 보존한 Markdown을 기준으로 청킹 전략을 설계하는 게** 전체 파이프라인의 복잡도와 유지보수 비용을 낮추는 선택이었다.

<br/><br/>

## 3단계: 노이즈 제거

### 왜 이 단계가 필요했는가?

PDF를 마크다운으로 변환하고 나니까 문제가 보였다. 모든 페이지 상단에 이런 텍스트가 반복적으로 들어가 있었다:

<img width="415" height="560" alt="image" src="https://github.com/user-attachments/assets/104b02cc-27cf-4923-8304-300112790b7c" />

책 제목, 챕터명, 섹션명, 페이지 번호... 사람이 책을 읽을 때는 유용한 정보지만, RAG 시스템에 들어가면? **의미 없는 노이즈**다. 이게 그대로 임베딩되면 검색 품질이 떨어질 게 뻔했다.

<br/>

### 어떻게 처리했는가?

노이즈 패턴을 분석해보니 크게 세 가지 유형이 있었다:

| 유형 | 위치 | 예시 | 처리 방법 |
| --- | --- | --- | --- |
| **헤더 패턴** | 페이지 상단 | 책 제목, 챕터명 | 특정 문자열 매칭 후 삭제 |
| **푸터 영역** | 페이지 하단 4줄 | 페이지 번호, 챕터명, 빈 줄 | 무조건 삭제 |
| **챕터 첫 페이지** | 챕터 시작 부분 | 개요, 소개 문구 | 특정 패턴 삭제 |

<br/>

### 노이즈 제거 결과

| 챕터 | 원본 | 정제 후 | 제거량 |
| --- | --- | --- | --- |
| Chapter 1 | 119,014자 | 115,129자 | 3,885자 (3.3%) |
| Chapter 2 | 163,058자 | 157,640자 | 5,418자 (3.3%) |
| Chapter 3 | 218,432자 | 211,876자 | 6,556자 (3.0%) |
| ... | ... | ... | ... |

챕터당 평균 **3% 정도의 노이즈**가 제거됐다. 숫자로 보면 작아 보이지만, 이게 수백 개의 청크에 분산되어 들어가면 검색 품질에 영향을 준다.

<br/><br/>

## 4단계: 헤더 라벨링

### 왜 이 단계가 필요했는가?

PyMuPDF4LLM이 마크다운 헤더를 잘 잡아주긴 하는데, 모든 섹션을 인식하지는 못했다. 문제는 책에 있는 특정 섹션들이 헤더로 인식되지 않고 그냥 **볼드 텍스트**로 변환된다는 거였다.

예를 들어:

```
**Key Takeaway**

네트워크 레이어는 end-to-end 연결을 담당하며...
```

이게 왜 문제일까? 다음 단계인 **청킹**에서 마크다운 헤더를 기준으로 문서를 나누는데, 헤더로 인식되지 않으면 의미 단위로 쪼개지지 않는다. `Key Takeaway` 같은 중요한 섹션이 이전 내용과 뭉뚱그려져 버린다.

<br/>


### 어떻게 처리했는가?

해결책은 간단했다. 전체 텍스트를 순회하면서 **특정 패턴에 부합하는 줄을 강제로 마크다운 헤더로 변환**하는 거다.

변환 로직은 이렇다:

1. 각 줄에서 마크다운 특수 기호(`*`, `#`,  등) 제거
2. 정의한 키워드와 대소문자 무관하게 비교
3. 매칭되면 해당 레벨의 마크다운 헤더로 변환

<br/>

### 라벨링 결과

이 과정을 통해 PyMuPDF4LLM이 놓쳤던 섹션들이 마크다운 헤더로 분류됐다:

| 변환 전 | 변환 후 | 역할 |
| --- | --- | --- |
| `**Key Takeaway**` | `# Key Takeaway` | 각 섹션의 핵심 내용 요약 |
| `_Exercises_` | `# Exercises` | 연습 문제 섹션 |
| `_Key Terms_` | `# Key Terms` | 주요 용어 정리 |
| `**Attribution**` | `# Attribution` | 저작자 표시 |

이제 청킹 단계에서 이 섹션들이 독립적인 청크로 분리될 수 있다. 이전에는 앞뒤 내용과 뭉뚱그려졌던 부분들이 별도의 의미 단위가 된 거다.

<br/><br/>

## 5단계: 청킹

### 왜 이 단계가 필요했는가?

임베딩 모델에는 입력 토큰 제한이 있다. 챕터 하나를 통째로 넣을 수는 없다. 그래서 문서를 적절한 크기의 **청크(chunk)** 로 나눠야 한다.

문제는 "어떻게 나눌 것인가?"다. 단순히 글자 수로 자르면? 문장이 중간에 잘리고, 의미 단위가 깨진다. 

<br/>

### 어떻게 처리했는가?

2단계로 나눠서 처리했다.

**1단계: 마크다운 헤더 기반 분할**

PyMuPDF4LLM이 변환한 마크다운에는 이미 헤더 구조가 있다. `MarkdownHeaderTextSplitter`를 사용해서 헤더 기준으로 먼저 나눴다.

이렇게 하면 `# 1.2 Requirements` 아래의 내용이 하나의 청크가 된다. 페이지가 넘어가도 같은 섹션이면 하나로 묶인다. **의미 단위가 보존**되는 거다.

**2단계: 큰 청크 재분할**

근데 문제가 있었다. 어떤 섹션은 내용이 너무 길었다. 한 섹션이 수만 자에 달하는 경우도 있었다.

예를 들어서, Chapter 5의 하나의 청크는 74,000자를 넘어서는 경우가 있었다.

LLM 입장에서 토큰 수가 1,000개를 넘어가면 하나의 주제라도 여러 내용을 담게 된다. 그러면 임베딩의 의미가 퇴색될 수 있다. 그래서 `RecursiveCharacterTextSplitter`로 **문단 단위**로 한 번 더 나눴다.

<img width="768" height="502" alt="image" src="https://github.com/user-attachments/assets/90bab638-eef6-40fb-8e4a-4cfba633851d" />

교재를 살펴봤을 때, **문단을 구분하는 기준은 대문자로 시작한다.** 라는 특징을 발견했다. 따라서 분할 우선순위는 `공백이 2개 이상이며 대문자로 시작하는 단어 기준` 으로 잡았다. 그리고 재분할된 청크에도 **원래 헤더 정보를 메타데이터로 보존**해서, 나중에 어떤 섹션에서 온 청크인지 알 수 있게 했다.

<br/>

### 이 방법이 정답일까?

청킹 전략은 RAG 품질에 큰 영향을 미치는데, 최적의 방법을 찾으려면 여러 테스트가 필요하다. 지금 방식은 **청크 사이즈가 너무 커지는 것을 막으려는 의도**였다.

다른 접근법도 생각해볼 수 있다. 예를 들어 LLM에게 텍스트를 주고 "의미 기반으로 적절히 나눠줘"라고 요청하는 방법. 비용과 시간이 더 들겠지만, 더 나은 의미 단위를 얻을 수 있을지도 모른다.

<br/><br/>

## 6단계: 청킹 필터링

### 왜 이 단계가 필요했는가?

모든 청크가 데이터베이스에 들어갈 필요는 없다. `Exercises`, `Attribution` 같은 섹션은 CS 지식 검색에 도움이 안 된다. 오히려 검색 결과에 노이즈만 추가할 뿐이다.

<br/>

### 어떻게 처리했는가?

4단계 헤더 라벨링에서 마크다운 헤더로 분류해둔 섹션들을 활용했다. 청크의 메타데이터에는 어떤 헤더 아래에 속하는지 정보가 담겨 있으니까, 이걸 기준으로 불필요한 청크를 걸러냈다.

필터링 기준은 두 가지다:

- **헤더 기반 제거**: `Exercises`, `Attribution`, `Key Takeaway` 등 학습에 불필요한 섹션
- **위치 기반 제거**: 각 챕터의 앞부분 서론 (반복되는 챕터 소개 문구)

<br/><br/>

## 7단계: 임베딩

### 왜 이 단계가 필요했는가?

RAG 시스템에서 검색은 **벡터 유사도**를 기반으로 동작한다. 사용자의 질문과 의미적으로 가까운 청크를 찾으려면, 텍스트를 숫자 벡터로 변환해야 한다. 이게 임베딩이다.

<br/>

### 어떤 임베딩 모델을 선택할 것인가?

임베딩 모델은 종류가 많다. 우리가 검토한 모델들:

| 모델 | 제공사 | 특징 |
| --- | --- | --- |
| **Clova Embedding v2** | Naver | 다국어 지원, 1024차원, 토큰 제한 여유로움 |
| OpenAI text-embedding-3 | OpenAI | 높은 성능, 비용 발생 |
| Sentence-BERT | 오픈소스 | 무료, 직접 호스팅 필요 |

솔직히 말하면, **Clova를 선택한 결정적인 이유는 NCloud에 크레딧이 남아있었기 때문**이다. 추가 비용 없이 사용할 수 있었다.

물론 이게 정답이라고 생각하지 않는다. 임베딩 모델의 성능은 도메인에 따라 다르고, 실제로 검색 품질을 비교해봐야 최적의 모델을 알 수 있다. 다만 Clova Embedding v2가 다국어를 지원하고, 영문 원서를 처리하는 데 문제가 없었기 때문에 일단 진행했다.

<br/>

### 어떻게 처리했는가?

Clova Studio의 Embedding v2 API를 사용해서 각 청크를 1024차원 벡터로 변환했다. API에는 분당 요청 제한(QPM)이 있어서, Rate Limiter를 구현해서 제한을 초과하지 않도록 조절했다.