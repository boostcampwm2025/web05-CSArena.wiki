## 🏗️ MVP 기술 스택 및 의사결정 로그
작성일: 202X.XX.XX 작성자: 백엔드 팀 목표: CS 지식 배틀 서비스의 MVP 개발을 위한 핵심 기술 스택 확정 및 선정 근거 기록

### 📌 1. Core Framework
구분 | 기술 스택 | 비고
-- | -- | --
Backend | NestJS | Node.js 기반 프레임워크 표준
Frontend | React | SPA 라이브러리 표준


### 2. 상세 기술 의사결정 (Detailed Decisions)
📡 1. 실시간 통신 (1:1 매칭 및 게임 진행)
결정: WebSocket (Socket.io)

[고려 선택지]

WebSocket (WS): 양방향 실시간 통신

SSE (Server-Sent Events): 서버 → 클라이언트 단방향 통신

Polling: 일정 주기로 서버에 요청

[의사결정 근거]

양방향 통신의 필수성: CS 지식 배틀 특성상 서버의 상태 전송(타이머, 상대 점수)뿐만 아니라, 클라이언트의 데이터 전송(정답 제출)도 빈번하게 발생하므로 단방향인 SSE는 부적합함.

동기화 유리: 타이머 실시간 동기화 및 게임 상태(Phase) 관리에 있어 WebSocket이 가장 유리함.

기술 부채 방지: Polling은 구현은 쉬우나, "실시간성"을 위해 짧은 주기로 호출할 경우 서버 부하가 크며, 결국 추후 WebSocket으로 리팩토링해야 함. MVP 단계에서 바로 WebSocket을 도입하는 것이 전체 공수를 줄이는 길이라 판단.

구현 용이성: NestJS Gateways와 Socket.io를 활용하면 구현 난이도가 예상보다 높지 않음.


🤖 2. AI 모델 (채점 및 문제 생성)
결정: Naver Clova X (HyperCLOVA X)

[의사결정 근거]

비용 효율성: 지원받은 크레딧을 활용하여 초기 운영 비용 절감 가능.

유연성 (Switching): AI 서비스 로직을 모듈화하여, 성능 이슈 발생 시 GPT-4o나 Claude 등 타 모델로 쉽게 전환할 수 있도록 설계 예정.

전략: 우선 무료 크레딧이 있는 Clova 모델로 개발하되, 채점 정확도나 응답 속도에 불만이 생길 경우 다른 모델 도입을 고려.

💾 3.데이터베이스 (Database)
결정: PostgreSQL

[고려 선택지]

MySQL

PostgreSQL

[의사결정 근거]

RAG 확장성 고려: 추후 문제 생성 시 RAG(검색 증강 생성) 도입을 고려할 때, 벡터 DB가 필요함.

단일 DB 관리: PostgreSQL은 pgvector 확장을 통해 RDB와 Vector DB 기능을 하나의 인스턴스에서 처리할 수 있음. 별도의 벡터 DB(Pinecone 등)를 구축하지 않아도 되어 MVP 및 초기 운영 관리에 효율적임.

🎨 4. CSS 및 UI 라이브러리
결정: Tailwind CSS + shadcn/ui

[의사결정 근거]

AI 활용 최적화: AI(LLM)가 코드를 생성할 때 가장 정확도가 높고 범용적인 스타일링 도구가 Tailwind CSS임. 개발 생산성을 극대화할 수 있음.

개발 속도: MVP 단계에서는 디자인 시스템을 직접 구축하기보다, 유틸리티 클래스로 빠르게 UI를 구성하는 것이 중요.

컴포넌트 활용: 버튼, 인풋 등 기본적인 UI 요소는 shadcn/ui를 활용하여 디자인 고민 시간을 단축하고 통일성을 확보함.

리팩토링 용이성: 추후 디자인 고도화가 필요할 때, Tailwind 기반이므로 유지보수나 라이브러리 교체가 용이함.
