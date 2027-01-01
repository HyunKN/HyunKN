![HyunKN · AI Engineer](./assets/seoul.svg)

<p align="center">
  <strong>LLM Applications &nbsp;·&nbsp; AI Agents &nbsp;·&nbsp; Multimodal AI</strong><br>
  <a href="./README.md">English</a> · <strong>한국어</strong> &nbsp; / &nbsp; <a href="https://doryo.tistory.com/">기술 블로그</a>
</p>

컴퓨터공학을 공부하며 AI 애플리케이션을 만듭니다. 모델이 답변의 근거를 찾는 방법, 에이전트가 사용자에게 승인을 요청할 시점, 실행 환경에 맞는 모델을 고르는 기준에 관심이 있습니다.

## 주요 프로젝트

### [학사픽](https://github.com/HaksaPick/haksapick-chat) · 학사 공지 검색과 개인화

> “학부생이 지원할 수 있는 AI 인턴 공지를 찾아주고, 다음 모집도 알려줘.”

팀에서 공지 검색과 개인화를 맡았습니다. Claude가 한 문장에 담긴 두 요청을 구분하면 LangGraph가 각각의 처리 흐름을 정합니다. **이번 공지**는 SQL과 BM25로 바로 찾고, **다음 모집 알림**은 학생에게 설정 변경안을 먼저 보여줍니다. 학생이 승인하면 서버가 소유자와 설정 버전을 확인한 뒤 저장합니다.

<details>
<summary><strong>첫 AI 인턴 공지는 왜 320번째에 있었을까?</strong></summary>

최신 공지부터 30건씩 분석하면 관심 공지에 도달하기 전에 하루 모델 사용 한도를 소진할 수 있었습니다. 학생이 승인한 관심어가 제목에 있는 공지를 먼저 가져오도록 SQL을 바꾸고, 이미 처리했거나 보류한 공지의 키는 쿼리마다 한 번만 계산했습니다.

| 전체 후보 | 날짜순 | 관심어 우선 |
| ---: | ---: | ---: |
| 2,313건 | 320번째 | 3번째 |
| 2,318건 | 325번째 | 1번째 |

두 작업에서 제목에 ‘AI 인턴’이 들어간 첫 공지가 몇 번째로 조회되는지 측정했습니다. 모델이 지원 자격을 판단하기 전의 순서입니다.

</details>

[승인 흐름 설계](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/B_DIALOGUE_APPROVAL_DESIGN.md) · [SQL 측정 기록](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/technical-review/2026-12-02-demo-engineering-review.md#8-추천-후보를-늦게-발견하는-문제와-sql-개선) · [시연 화면](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/evidence/demo-20261202/README.md)

### [Mimir-Skills](https://github.com/HyunKN/Mimir-Skills) · 코딩 에이전트의 작업 인계와 검증

코딩 에이전트가 진행 중인 작업을 인계하고, PR의 변경 이유를 설명하고, CI 실패를 조사할 때 쓰는 스킬을 만들었습니다. 예를 들어 시간 초과로 실패한 Linux 작업이 재실행에서 통과하면, 원인은 미확인으로 남기고 다음 세 번의 실행에서 무엇을 살펴볼지 기록합니다.

[작업 인계 스킬](https://github.com/HyunKN/Mimir-Skills/blob/main/skills/prepare-handoff/SKILL.md) · [CI 조사 예시](https://github.com/HyunKN/Mimir-Skills/blob/main/examples/linux-ci-rerun-watch/.ai/records/decisions/dec-20260316-linux-ci-rerun-watch-001.json)

### [Landmark Assistant](https://github.com/HyunKN/ondevice-landmark-assistant) · 이미지와 텍스트로 서울 명소 찾기

서울 명소 23곳을 대상으로 MobileCLIP2의 학습 조건 8가지를 5겹 교차 검증으로 비교했습니다. **총 40번의 학습**에서 얻은 검증 정확도와 모델 크기를 비교해 S3를 고르고, ONNX Runtime으로 이미지·텍스트 인코더를 Android 앱에 연결했습니다.

<details>
<summary><strong>검증 정확도가 더 높은 S4 대신 S3를 선택한 이유는?</strong></summary>

| 모델 | 평균 검증 Top-1 | 이미지 인코더 파라미터 |
| --- | ---: | ---: |
| S3 | 98.85% | 1억 2,510만 개 |
| S4 | 99.05% | 3억 2,160만 개 |

등록된 명소 23곳 중 하나를 맞히는 분류 실험에서 5개 폴드의 평균 검증 정확도 차이는 0.20%p였습니다. 앱에는 이미지 인코더 **파라미터가 약 61% 적은 S3**를 선택했습니다.

</details>

[실험 결과](https://github.com/HyunKN/ondevice-landmark-assistant#experiment-evidence) · [배포 과정에서 확인한 점](https://github.com/HyunKN/ondevice-landmark-assistant#deployment-findings)

## 그 밖의 작업

- **[LocalTwin](https://github.com/HyunKN/hub-fork)** — 예비 창업자가 후보 지역을 비교할 수 있도록 점포 위치와 서울시 상권 데이터를 연결했습니다. AI Agent Challenge에서 개발하고 네이버 1784에서 발표했습니다.
- **누비** — 경복궁 전각을 찍은 관람객이 궁금한 건 현판의 뜻일 수도 있습니다. 팀원들과 함께 사진 인식에 실패해도 장소와 주제를 직접 골라 설명을 읽을 수 있게 했습니다.

## 사용 기술

`Python` `PyTorch` `LangChain` `LangGraph` `FastAPI` `Java` `Spring Boot` `PostgreSQL`
