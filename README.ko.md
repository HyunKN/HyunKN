![HyunKN · Applied AI & Backend](assets/seoul.svg)

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

컴퓨터공학을 공부하며 **AI를 활용한 검색·추천 서비스와 백엔드**를 만듭니다.  
특히 사용자가 원하는 정보를 먼저 찾고, AI가 제시한 근거를 원문에서 확인할 수 있게 하는 데 관심이 있습니다.

`Python` `FastAPI` `LangChain` `LangGraph` `Java` `Spring Boot` `PostgreSQL`

## 주요 프로젝트

### [LocalTwin](https://github.com/HyunKN/hub-fork) · 서울 상권 비교 지도

네이버 커넥트재단과 서울대학교가 함께 진행한 [AI Agent Challenge](https://github.com/connect-AIAgentChallenge-26-1)에서 4주간 LocalTwin을 개발하고, 마지막 날 **네이버 1784에서 프로젝트를 발표했습니다.**

예비 창업자가 후보 상권을 비교할 수 있도록 점포 위치와 서울시 상권 데이터를 연결했습니다. 지도에서 [분기별 매출과 유동인구, 경쟁 점포 수, 개업·폐업 현황](https://github.com/HyunKN/hub-fork/blob/main/docs/features/market-analysis.md)을 함께 살펴볼 수 있습니다.

### [학사픽](https://github.com/HaksaPick/haksapick-chat) · 학사 공지 검색과 개인화 추천

“AI 인턴 공지를 찾아줘”라고 하면 바로 검색하고, “다음에도 알려줘”라고 하면 추천 조건을 제안하도록 설계했습니다. 학생이 변경안을 승인해야 서버가 설정을 저장합니다.

<details>
<summary><strong>AI가 공지 원문을 잘못 인용하는 문제를 어떻게 해결했을까?</strong></summary>

모델이 추천 근거를 직접 옮겨 적으면서 공지에 없는 문장을 만들어 냈습니다. 원문의 문장마다 번호를 붙이고, 모델은 근거가 되는 번호만 고르도록 바꿨습니다. 서버가 선택한 번호에 해당하는 원문을 찾아 추천 결과에 표시합니다.

</details>

<details>
<summary><strong>첫 AI 인턴 공지가 320번째에서 3번째로 올라온 이유</strong></summary>

최신 공지부터 30건씩 처리하면 관심 공지를 찾기 전에 하루 분석 한도를 소진할 수 있었습니다. 먼저 학생이 승인한 관심어가 제목에 들어간 공지를 우선 정렬한 뒤 30건을 가져오도록 SQL을 바꿨습니다.

| 전체 후보 수 | 기존 날짜순 | 관심어 우선 |
| ---: | ---: | ---: |
| 2,313건 | 320번째 | 3번째 |
| 2,318건 | 325번째 | 1번째 |

두 작업에서 제목에 AI 인턴이 등장한 첫 공지의 조회 순위입니다. 후보 수는 그대로 유지했고, 모델이 추천 여부를 판단하기 전에 측정했습니다.

[SQL 변경 과정과 측정 기록](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/technical-review/2026-12-02-demo-engineering-review.md#8-추천-후보를-늦게-발견하는-문제와-sql-개선)

</details>

### [Landmark Assistant](https://github.com/HyunKN/ondevice-landmark-assistant#experiment-evidence) · 이미지 분류 모델 평가

서울 명소 23곳을 구분하는 실험에서 MobileCLIP2 학습 조건 8가지를 5겹 교차 검증으로 비교했습니다.
