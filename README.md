# Doyoon Han · Portfolio

GitHub에 올린 프로젝트를 한곳에 모은 포트폴리오입니다.
Streamlit 웹 앱 개발, Git 협업, C++ · HTML/CSS 기초 학습을 정리했습니다.

- GitHub: [@DoyoonHan](https://github.com/DoyoonHan)

## 기술 스택

| 분야 | 사용 기술 |
|---|---|
| 언어 | Python, C++, HTML, CSS |
| 웹 | Streamlit, requests, PokeAPI GraphQL |
| 테스트 · 배포 | pytest, GitHub Actions, Streamlit Community Cloud |
| 도구 | Git, GitHub, Visual Studio |

## 대표 프로젝트

### 포켓몬 도감 — [`t2`](https://github.com/DoyoonHan/t2)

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
  - 기능별 pytest 테스트와 GitHub Actions CI 구성
  - 커밋 64개로 가장 오래 다듬은 프로젝트 (현재 v1.2)

## 학습 · 연습 프로젝트

| 저장소 | 내용 | 기술 |
|---|---|---|
| [`calc_project`](https://github.com/DoyoonHan/calc_project) | 사칙연산과 제곱 기능이 있는 계산기. 팀원과 함께 Git 협업(브랜치 · 머지)과 GitHub Actions를 연습 | Python, GitHub Actions |
| [`cpp-trial`](https://github.com/DoyoonHan/cpp-trial) | C++ 기초 학습. 자료형 · 형변환 · 연산자 우선순위 · 네임스페이스(2장), 포인터 · 배열 · 동적 메모리(`new`/`delete`) · 함수 · 문자열(3장) | C++, Visual Studio |
| [`web1`](https://github.com/DoyoonHan/web1) | HTML · CSS 기초 연습. 박스 모델, 그리드 레이아웃, 미디어 쿼리 | HTML, CSS |

## 연도별 정리

| 연도 | 프로젝트 |
|---|---|
| 2021 | `web1` |
| 2026 | `cpp-trial`, `calc_project`, `t2` |
