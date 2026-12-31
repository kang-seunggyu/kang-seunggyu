<div align="center">

<img width="100%" src="./assets/header.svg" alt="강승규 | RAG · LLM Backend · Evaluation" />

<a href="https://github.com/seunggyukang/KANT-AI-LLM"><img src="https://img.shields.io/badge/TIL-KANT--AI--LLM-3730A3?style=for-the-badge&logo=github&logoColor=white" alt="TIL 저장소" /></a>
<a href="https://github.com/seunggyukang/LLM-project"><img src="https://img.shields.io/badge/Projects-LLM--project-1E1B4B?style=for-the-badge&logo=github&logoColor=white" alt="프로젝트 저장소" /></a>

</div>

## 👋 소개

문서를 정확히 읽고, 근거와 함께 답하고, 틀렸을 때 원인을 찾을 수 있는 LLM 서비스를 만드는 데 관심이 있습니다.

- **해 본 일**: PDF 파싱과 청킹, 벡터 색인, FastAPI 백엔드, 요청 추적, 로컬·클라우드 모델 비교
- **배우는 중**: KANT AI 부트캠프(2026.08 ~ 2027.05), 요즘은 AI 에이전트와 클라우드 배포

---

## 📂 프로젝트

| 프로젝트 | 담당 | 한 일 |
| :--- | :--- | :--- |
| ⚖️ [**법률 문서 QA**](https://github.com/kant-proj4-team5/korag-law-finetune)<br/>5인 팀 | 백엔드 서비스 | 모듈 5개의 공통 계약과 조립 구조 작성 · Langfuse 요청 추적 · `localhost` 연결 지연을 찾아 Qdrant 요청을 약 2초에서 0.02초 안팎으로 단축 · [PR 27개](https://github.com/kant-proj4-team5/korag-law-finetune/pulls?q=is%3Apr+author%3Aseunggyukang+is%3Amerged) |
| 🚢 [**해운 문서 RAG**](https://github.com/kant-proj3-team3/shipping_rag)<br/>팀 | PDF 파싱 · 청킹 · 색인 | PDF 50개(3,750쪽)를 청크 15,053개로 색인 · 임베딩 모델 비교 · 줄바꿈으로 깨진 표 안의 이메일 726칸을 찾아 수정 · [PR 4개](https://github.com/kant-proj3-team3/shipping_rag/pulls?q=is%3Apr+author%3Aseunggyukang+is%3Amerged) |
| 💞 [**러브코드**](https://github.com/seunggyukang/KANT-AI-LLM/tree/main/11_project2-lovecode)<br/>팀 | 해설 모델 비교 | 로컬 6개와 클라우드 1개를 같은 조건으로 비교 · 자동 채점이 놓친 위반과 잘못 잡은 위반을 직접 읽어 구분 |
| 📰 [**뉴스 요약 QA**](https://github.com/seunggyukang/LLM-project)<br/>개인 | 전체 | 8GB VRAM에서 로컬 모델 2종을 질문 10개로 2번씩 비교 · 같은 입력에 같은 결론을 낸 비율(100% 대 70%)과 라이선스를 근거로 모델 선정 |

---

## 📚 학습 기록

[**KANT-AI-LLM**](https://github.com/seunggyukang/KANT-AI-LLM)에 배운 내용과 막혔던 부분을 TIL로 정리합니다.

`Python` → `기초수학` → `머신러닝` → `딥러닝` → `LangChain` → `RAG` → `LLMOps` → `파인튜닝` → `AI 에이전트` → `클라우드`

---

## 💡 일하는 방식

- **조용히 틀리는 것보다 멈추는 게 낫다**: 설정이 어긋나거나 기록이 안 남으면 바로 오류로 알립니다
- **평균만 보지 않는다**: 점수가 이상하면 틀린 답을 직접 읽고, 채점 코드가 맞는지도 확인합니다
- **작은 차이를 크게 말하지 않는다**: 문항 한두 개 차이인지, 우연으로 볼 수 있는지 먼저 따집니다

---

## 🛠️ Tech Stack

| 분야 | 도구 |
| :--- | :--- |
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **LLM · RAG** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **Test · 관측** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square) ![Langfuse](https://img.shields.io/badge/Langfuse-111827?style=flat-square) |
| **학습 중** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) |
