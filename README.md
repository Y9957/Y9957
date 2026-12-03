### 안녕하세요, 오정우입니다 👋

LangGraph 기반 AI Agent와 머신러닝 모델을 만들고, 백엔드·클라우드 환경에 연결해 온 **신입 AI 개발자**입니다.
AI가 내놓은 결과를 그대로 쓰기보다, **데이터로 검증하고 근거를 남기는 것**을 중요하게 생각합니다.

- 🎓 경성대학교 빅데이터응용통계학과 (2027.02 졸업 예정)
- 🏫 KT AIVLE School 8기 AI 개발자 트랙 (2025.09 – 2026.03)
- 🏆 Big Project 우수상 · Dean's List (2026.03) · AICE Associate · ADsP
- 📒 [Notion 포트폴리오](https://www.notion.so/AI-Engineer-Portfolio-2ba8d3fb1c0280d08dd9e1a199681720)

---

#### 🧪 개인 프로젝트

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [**jobmate-ai**](https://github.com/Y9957/jobmate-ai) | 이력서·채용공고 적합성 분석 Agent. LLM이 인용한 근거를 코드로 원문과 대조하고 LLM으로 한 번 더 검증. LLM으로 초안을 만든 평가 라벨 174개(test 40개는 직접 재검토)로 검증 단계별 정확도를 측정하고, 보지 않은 test에서 차이가 없었던 결과까지 그대로 기록 | LangGraph · FastAPI · React · PostgreSQL · Ollama |
| [**bapchingu**](https://github.com/Y9957/bapchingu) | 공강 기반 식사 매칭 서비스. HTML 프로토타입을 FastAPI·PostgreSQL로 이전(동시 신청을 DB에서 막아 12명 동시 요청 중 1명만 성공), 카카오 로컬 API 수집 파이프라인(703곳, 기존 맛집 연결 16→35/43), 이용자 가격 제보는 사람 확인 전까지 분리 | FastAPI · PostgreSQL · Docker · GitHub Actions |

#### 📌 KT AIVLE School 프로젝트

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [**frima-risk-ml**](https://github.com/Y9957/frima-risk-ml) | 가맹점 위험 진단 AI (팀 프로젝트). 더미데이터 10만 건 생성, LightGBM 3단계 위험 분류, SHAP 판정 근거 카드, Isolation Forest 이상탐지, 날씨·공휴일 외부 요인 코멘트 담당. 점포 단위 분할로 평가 누수를 걷어낸 재평가 포함 · **Big Project 우수상** | LightGBM · SHAP · scikit-learn · GitHub Actions |
| [**ai-interview-agent**](https://github.com/Y9957/ai-interview-agent) | 이력서 분석 → 질문 → 답변 평가 → Reflection → 심화 질문 → 리포트까지 상태 기반으로 제어하는 AI 면접관 Agent (팀장) | LangGraph · LangChain · OpenAI |
| [**multimodal-video-generator**](https://github.com/Y9957/multimodal-video-generator) | PPT를 스크립트·음성·영상으로 자동 변환하는 멀티모달 Agent. TTS·영상 노드와 State 설계, 제작 시간 80% 이상 단축 | LangGraph · TTS · FFmpeg |
| [**demo** (BookMuseum)](https://github.com/Y9957/demo) | JWT 쿠키 인증 기반 도서 창작 플랫폼 백엔드 REST API, 공통 예외 처리 | Spring Boot · Spring Security · JPA |
| [**data-analysis-project**](https://github.com/Y9957/data-analysis-project) | 미세먼지(PM10) 1시간 뒤 예측, 스마트폰 센서 561개 피처 행동 인식 | scikit-learn · XGBoost · pandas |

팀 서비스 전체 코드: [FRIMA (Franchise-Management-System)](https://github.com/jiyoung456/Franchise-Management-System) — 백엔드 Dockerfile, GitHub Actions 배포(GHCR → EC2) 담당

---

#### 🛠 기술 스택

- **AI / LLM** — Python · LangGraph · LangChain · OpenAI API
- **ML / Data** — LightGBM · scikit-learn · SHAP · pandas · PostgreSQL
- **Backend / Cloud** — FastAPI · Spring Boot · JPA · REST API · AWS (EC2 · RDS) · Docker · GitHub Actions
- **Frontend** — React · TypeScript (JobMate AI)
