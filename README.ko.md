![HyunKN · Applied AI & Backend](assets/seoul.svg)

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

컴퓨터공학을 공부하며 **머신러닝 실험과 LLM 기반 서비스 개발**에 집중하고 있습니다.<br>
모델을 같은 조건에서 비교하고, 사용자가 원하는 답을 얻지 못한 사례를 찾아 서비스를 개선합니다.

`Python` `PyTorch` `LangChain` `LangGraph` `FastAPI` `Java` `Spring Boot` `PostgreSQL`

## 주요 프로젝트

### [Landmark Assistant](https://github.com/HyunKN/ondevice-landmark-assistant#experiment-evidence) · ML 실험 설계와 모델 평가

서울 명소 23곳을 분류하는 모델을 고르기 위해 MobileCLIP2의 모델 크기, 미세조정 방식, 손실 함수를 바꿔 **8가지 학습 조건을 5겹 교차 검증**으로 비교했습니다. 각 실험의 데이터 분할 시드와 체크포인트, 평가 지표를 기록했습니다.

<details>
<summary><strong>검증 정확도가 0.20%p 차이 날 때 어떤 모델을 골랐을까?</strong></summary>

같은 조건에서 전체 모델을 미세조정했을 때 S4의 평균 검증 정확도가 조금 더 높았습니다.

| 모델 | 5개 폴드 평균 검증 Top-1 | 이미지 인코더 파라미터 |
| --- | ---: | ---: |
| S3 | 98.85% | 1억 2,510만 개 |
| S4 | 99.05% | 3억 2,160만 개 |

정확도 차이가 작아 이미지 인코더 파라미터가 약 61% 적은 **S3**를 선택했습니다. 이 수치는 서울 명소 23종 중 하나를 맞히는 분류 실험에서 측정했습니다.

[실험 결과와 모델 선택 기준](https://github.com/HyunKN/ondevice-landmark-assistant#why-the-app-uses-s3)

</details>

### [학사픽](https://github.com/HaksaPick/haksapick-chat) · 학사 공지 추천을 위한 LLM 엔지니어링

LangChain으로 연결한 Claude가 학생의 관심사와 지원 자격을 해석하고, 서버가 공지 원문과 대조해 최종 추천을 결정하도록 설계했습니다. 자격이나 마감일이 불분명하면 **확인 필요**로 표시하고, 관심 조건은 학생이 승인한 뒤에만 저장합니다.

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

### Nubi · 관람객의 요구를 반영한 경복궁 가이드

시제품 테스트에서 사진에 현판이 보여도 관람객이 궁금해하는 건 전각의 이름일 수도, 현판의 뜻일 수도 있다는 점을 발견했습니다. 팀과 함께 관람객이 **장소와 관심 주제를 직접 선택**할 수 있도록 바꿨습니다. 사진 인식에 실패해도 현판이나 단청 등 원하는 주제의 설명을 읽을 수 있습니다.

### [LocalTwin](https://github.com/HyunKN/hub-fork) · 서울 상권 비교 지도

네이버 커넥트재단과 서울대학교가 함께 진행한 [AI Agent Challenge](https://github.com/connect-AIAgentChallenge-26-1)에서 4주간 LocalTwin을 개발하고, 마지막 날 **네이버 1784에서 프로젝트를 발표했습니다.**

예비 창업자가 후보 상권을 비교할 수 있도록 점포 위치와 서울시 상권 데이터를 연결했습니다. 지도에서 [분기별 매출과 유동인구, 경쟁 점포 수, 개업·폐업 현황](https://github.com/HyunKN/hub-fork/blob/main/docs/features/market-analysis.md)을 함께 살펴볼 수 있습니다.

## 기술 블로그

프로젝트에서 배운 기술과 실험 과정, 문제를 해결한 방법을 기록합니다.

**[티스토리 블로그 바로가기 ↗](https://doryo.tistory.com/)**
