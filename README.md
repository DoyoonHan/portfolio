# Doyoon Han · Portfolio

GitHub에 올린 프로젝트를 한곳에 모은 포트폴리오입니다.
AI 캠퍼스에서 진행한 팀 · 개인 프로젝트(풀스택 웹 서비스, RAG 챗봇, 데이터 대시보드)와 개인 프로젝트, 학습 기록을 정리했습니다.

- GitHub: [@DoyoonHan](https://github.com/DoyoonHan)
- AI 캠퍼스 조직: [AI-Campus-1st](https://github.com/AI-Campus-1st)

## 기술 스택

| 분야 | 사용 기술 |
|---|---|
| 언어 | Python, JavaScript, SQL, C++, HTML, CSS |
| 백엔드 | FastAPI, Alembic, PostgreSQL, MySQL, SQLite |
| 프론트엔드 | React, Vite, Vitest, Testing Library |
| 데이터 · AI | pandas, NumPy, Plotly, Streamlit, OpenAI API, LangChain, Chroma(VectorDB), RAG, DART OpenAPI |
| 인프라 · 협업 | Docker, Docker Compose, nginx, Vercel, Streamlit Community Cloud, GitHub Actions, pytest, Git |

## 대표 프로젝트

### 1. 스톡냥이 — 주식 초보를 위한 학습 서비스 · [`stock_nyange`](https://github.com/AI-Campus-1st/stock_nyange)

AI 캠퍼스 팀 프로젝트 (3인). 고양이 캐릭터 "냥이"와 함께 주식 · 금융 · 공시 용어를 배우는 학습 서비스입니다. 팀에서 커밋을 가장 많이 했습니다(200개 이상).

- **기술:** FastAPI, React + Vite, PostgreSQL, Alembic, Docker Compose, nginx, Streamlit(관리자 웹), OpenAI API(RAG), 머신러닝, pytest
- **주요 기능**
  - **오늘의 레슨:** 챕터별(주식 → 금융 → 공시) 단어를 하루 5개씩 학습
  - **단어 테스트:** 하루 5문제, 틀린 단어는 맞힐 때까지 다음 날 다시 출제 · 단어장으로 복습
  - **도전 탭:** 실제 차트 · 공시 · 보도자료로 만든 문제, 업종 대장주 비교
  - **RAG 챗봇:** 학습 자료 · 공시 · 공식 보도자료를 근거로 답변하고 출처 카드를 표시
  - **오늘의 뉴스 · 관심 업종 개인화**, 배지 · 보상, 냥이 꾸미기 스토어, 커뮤니티
  - **관리자 웹:** 사용자 통계, 매출, 버그 제보, 문제은행 검수, 뉴스 업로드
- **맡은 일**
  - RAG 챗봇: 질문 분류, 회사명 · 별칭 인식, 최신 공시 · 보도자료 검색, 출처 카드 중복 제거
  - 공시 수집 배치(늦게 올라온 원문 재요청), 오늘의 뉴스 생성 배치 · API · 홈 화면
  - 커뮤니티 글 판별에 머신러닝 1차 필터 추가, 배지 · 보상 기능, 화면 개편
  - 챗봇 성능 측정 스크립트, 테스트 케이스 문서, 트러블슈팅 문서 작성

### 2. HBM 기술 인텔리전스 대시보드 — [`HBM-Technology-Intelligence-Dashboard`](https://github.com/AI-Campus-1st/HBM-Technology-Intelligence-Dashboard)

AI 캠퍼스 중간 프로젝트 (2인 1조, 7일). 3년 치 반도체 뉴스 7,177건과 SK하이닉스 · 삼성전자 DART 공시를 함께 분석해 HBM 경쟁 구도를 보여주는 애널리스트용 대시보드입니다.

- **기술:** Python(pandas · NumPy), 정규표현식, DART OpenAPI, OpenAI API, LangChain, Chroma, Plotly, Streamlit
- **분석 흐름:** HBM 이슈 비중 변화 → 급증 시점 탐지 → 기업별 보도 · 감성 비교 → 공시 근거 확인
- **맡은 일 (공시 분석 담당)**
  - DART 공시 수집 · 파싱, 실적 공시에 붙은 경영설명회 PDF의 쪽별 텍스트 추출
  - 공시 청킹 → `text-embedding-3-small` 임베딩 → Chroma 벡터 DB 구축
  - 공시 Q&A(RAG) 화면: 답변과 근거 공시 카드(DART 링크 · 발췌), 답할 수 없는 질문은 거절 표시
  - 팀원과 함께 통합 스키마, 요약 화면, 분석 리포트 작성

### 3. 카페 상권 분석 대시보드 — [`mini_project_2`](https://github.com/AI-Campus-1st/mini_project_2)

AI 캠퍼스 미니 프로젝트 (개인). 서울시 카페 · 거주인구 · 생활인구 데이터로 카페 출점 후보 지역을 고르는 대시보드입니다.

- **배포:** <https://mainpy-aljf2f9qwevehjymywyuxm.streamlit.app/>
- **기술:** Python, MySQL, Streamlit, 서울 열린데이터 API
- **주요 내용**
  - 데이터 수집기(`collector`) → DB 적재 → 마트 테이블 생성 → 대시보드로 이어지는 파이프라인
  - 카페당 생활인구, 월별 생활인구, 주말 집중도, 활동 비율 등 지표 화면
  - 지표를 합친 우선순위 점수로 출점 후보를 정하고, 검증 결과를 리포트로 정리

### 4. 간단 레시피 추천기 (프론트엔드) — [`doyoon-recipe-frontend`](https://github.com/AI-Campus-1st/doyoon-recipe-frontend)

가진 재료를 등록하면 만들 수 있는 레시피를 추천해 주는 웹 앱의 프론트엔드입니다.

- **배포:** <https://doyoon-recipe-frontend.vercel.app>
- **기술:** React, Vite, Vitest, Testing Library, Docker(nginx), Vercel
- **주요 내용**
  - 로그인 · 회원가입, 재료 등록, 레시피 추천 · 상세 · 검색, 요리 완료 처리
  - 모든 API 요청을 한 통로(`httpClient`)로 모아 로그인 쿠키 · 401 · 오류 응답을 한곳에서 처리
  - 백엔드 없이 화면을 확인할 수 있는 목업 모드와 실패 화면 재현 기능
  - 모달 접근성(포커스 트랩 · ESC · 스크롤 잠금), 화면 흐름 테스트

### 5. 포켓몬 도감 — [`t2`](https://github.com/DoyoonHan/t2)

1세대 포켓몬 151마리를 한눈에 보는 Streamlit 웹 앱입니다. 데이터는 PokeAPI GraphQL에서 받아옵니다.

- **배포:** <https://fwmiyjcelqvjn5gxaldmym.streamlit.app/>
- **기술:** Python, Streamlit, requests, PokeAPI GraphQL, pytest, GitHub Actions
- **주요 기능**
  - 151마리를 바둑판 형식으로 나열하고, 카드마다 이미지 · 번호 · 이름 · 속성을 한국어로 표시
  - 화면 폭에 따라 8 → 6 → 4 → 2칸으로 줄어드는 반응형 그리드
  - 상세 페이지, 지역 선택, 속성 필터
  - `st.cache_data`로 API 응답을 캐시해서 새로고침해도 다시 요청하지 않음
- **특징**
  - 같은 도감을 디자인 시스템별로 브랜치를 나눠 구현 (Spotify · Vercel · Notion 스타일)
  - 기능별 pytest 테스트와 GitHub Actions CI 구성 (현재 v1.2)

## 학습 · 연습 프로젝트

| 저장소 | 내용 | 기술 |
|---|---|---|
| [`TIL-DoyoonHan`](https://github.com/AI-Campus-1st/TIL-DoyoonHan) | AI 캠퍼스 매일 학습 기록(Today I Learned)과 과제. 자료구조, OOP, 파일 입출력, 오목 · 가위바위보 · 게시판 등 미니 프로그램 | Python, Jupyter Notebook |
| [`st_doyoon`](https://github.com/AI-Campus-1st/st_doyoon) | Streamlit 실습. 가상 주식 데이터를 DB에 저장해 보여주는 앱, 컴포넌트 · 페이지 · 상태 관리를 나눈 멀티 페이지 앱 | Python, Streamlit |
| [`calc_project`](https://github.com/DoyoonHan/calc_project) | 사칙연산과 제곱 기능이 있는 계산기. 팀원과 함께 Git 협업(브랜치 · 머지)과 GitHub Actions를 연습 | Python, GitHub Actions |
| [`cpp-trial`](https://github.com/DoyoonHan/cpp-trial) | C++ 기초 학습. 자료형 · 형변환 · 연산자 우선순위 · 네임스페이스(2장), 포인터 · 배열 · 동적 메모리(`new`/`delete`) · 함수 · 문자열(3장) | C++, Visual Studio |
| [`web1`](https://github.com/DoyoonHan/web1) | HTML · CSS 기초 연습. 박스 모델, 그리드 레이아웃, 미디어 쿼리 | HTML, CSS |

## 연도별 정리

| 시기 | 프로젝트 |
|---|---|
| 2021 | `web1` |
| 2026년 상반기 | `cpp-trial` |
| 2026년 7~9월 (AI 캠퍼스) | `TIL-DoyoonHan`, `calc_project`, `st_doyoon`, `mini_project_2` |
| 2026년 10~12월 (AI 캠퍼스) | `doyoon-recipe-frontend`, `t2`, `HBM-Technology-Intelligence-Dashboard`, `stock_nyange` |
