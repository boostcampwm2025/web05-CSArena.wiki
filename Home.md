<div align="center">

# ⚔️ CS Areana

**CS 학습을 게임처럼, 실력은 면접처럼!**

[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socket.io&logoColor=white)](https://socket.io/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)](https://www.langchain.com/)

**[🚀 라이브 데모](https://cs-arena.site)** &nbsp; | &nbsp; **[📂 GitHub](https://github.com/boostcampwm2025/web05-CSBattleArena)**

</div>

---

## 💡 프로젝트 소개

> **"CS 이론, 외웠는데 막상 면접에서 말로 설명하려니 막막했던 적 없으신가요?"**

CS 아레나는 **실시간 1:1 대결**과 **RAG 기반 문제 출제**를 결합하여 학습 동기와 신뢰도를 동시에 해결하는 CS 학습 플랫폼입니다.

---

## ✨ 주요 기능

| 기능 | 설명 |
|:----:|:-----|
| ⚔️ **실시간 1:1 대전** | 실력 기반 매칭으로 비슷한 수준의 상대와 제한 시간 내 CS 문제 대결 |
| 📝 **싱글플레이** | 원하는 카테고리 선택하여 부담 없이 자기주도 학습 |
| 🏆 **티어 & 리더보드** | 브론즈 ~ 다이아 티어 시스템과 순위 경쟁 |
| 📚 **문제 은행** | 풀었던 문제 저장, 오답 필터링, AI 피드백 확인 |

---

## 🔧 기술적 특징

- **RAG 기반 문제 출제**: LangChain + pgvector로 검증된 문서에서 문제 생성
- **실시간 매칭**: Socket.io 기반 티어 매칭 + 대기 시간에 따른 범위 확장
- **AI 채점**: Clova Studio를 활용한 서술형 답안 채점 및 피드백 제공

---

## 📚 Wiki 둘러보기

### 🏠 팀문화
- [Issue, PR 규칙](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%ED%8C%80-%EA%B7%9C%EC%B9%99%5D-Issue,-PR-%EA%B7%9C%EC%B9%99)
- [그라운드 룰](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%ED%8C%80-%EA%B7%9C%EC%B9%99%5D-%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9C-%EB%A3%B0)
- [팀 컨벤션](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%ED%8C%80-%EA%B7%9C%EC%B9%99%5D-%ED%8C%80-%EC%BB%A8%EB%B2%A4%EC%85%98)

### 🛠️ 기술 선택
- [WebSocket 선택 이유](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%EA%B8%B0%EC%88%A0-%EC%84%A0%ED%83%9D%5D-WebSocket-%EC%84%A0%ED%83%9D-%EC%9D%B4%EC%9C%A0)
- [PostgreSQL 선택 이유](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%EA%B8%B0%EC%88%A0-%EC%84%A0%ED%83%9D%5D-PostgreSQL%EC%9D%84-%EC%84%A0%ED%83%9D%ED%95%9C-%EC%9D%B4%EC%9C%A0)
- [PDF Loader 비교 및 선택](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%EA%B8%B0%EC%88%A0-%EC%84%A0%ED%83%9D%5D-PDF-Loader-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EC%84%A0%ED%83%9D-%EC%9D%B4%EC%9C%A0)
- [매칭 알고리즘 비교 및 선택](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%EB%A7%A4%EC%B9%AD-%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EC%84%A0%ED%83%9D)

### 💻 기술 문서
- [API 명세서](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5BBE%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- [웹소켓 이벤트 명세서](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%EC%84%A4%EA%B3%84%5D-%EC%9B%B9%EC%86%8C%EC%BC%93-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EB%AA%85%EC%84%B8%EC%84%9C-v.0.3.0)
- [ERD](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5BDB%5D-ERD)
- [채점 알고리즘](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5BBE%5D-%EC%B1%84%EC%A0%90-%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)
- [RAG 기반 문제 출제 설계](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5BRAG%5D-RAG-%EA%B8%B0%EB%B0%98-%EB%AC%B8%EC%A0%9C-%EC%B6%9C%EC%A0%9C-%EC%B1%84%EC%A0%90-%EA%B8%B0%EB%8A%A5-%EC%84%A4%EA%B3%84)

### 🎯 트러블 슈팅
- [실시간 타이머 동기화](https://github.com/boostcampwm2025/web05-CSBattleArena/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85%5D-%EC%8B%A4%EC%8B%9C%EA%B0%84-%ED%83%80%EC%9D%B4%EB%A8%B8-%EB%8F%99%EA%B8%B0%ED%99%94)

---

## 👥 팀원

<div align="center">

| [박수완](https://github.com/PSW99) | [박영준](https://github.com/NAKTA-Y) | [황재호](https://github.com/woghrk12) | [김민우](https://github.com/MINU234) | [최재영](https://github.com/Enble) |
|:---:|:---:|:---:|:---:|:---:|
| [![PSW99](https://github.com/PSW99.png?size=80)](https://github.com/PSW99) | [![NAKTA-Y](https://github.com/NAKTA-Y.png?size=80)](https://github.com/NAKTA-Y) | [![woghrk12](https://github.com/woghrk12.png?size=80)](https://github.com/woghrk12) | [![MINU234](https://github.com/MINU234.png?size=80)](https://github.com/MINU234) | [![Enble](https://github.com/Enble.png?size=80)](https://github.com/Enble) |
| Backend | Backend | Frontend | Frontend | Infra |

</div>