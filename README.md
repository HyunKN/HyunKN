![HyunKN · Applied AI & Backend](assets/seoul.svg)

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

I'm a computer science student focused on **machine learning experiments and LLM engineering**. I compare models under consistent conditions and improve search tools by studying where users get stuck.

`Python` `PyTorch` `LangChain` `LangGraph` `FastAPI` `Java` `Spring Boot` `PostgreSQL`

## Selected projects

### [Landmark Assistant](https://github.com/HyunKN/ondevice-landmark-assistant#experiment-evidence) · ML experiment design and model evaluation

I compared **eight MobileCLIP2 training configurations using five-fold cross-validation** to classify 23 Seoul landmarks. I varied model size, fine-tuning strategy and loss function, and tracked the data split seed, checkpoint and metrics for each run.

<details>
<summary><strong>How did I choose between models just 0.20 percentage points apart?</strong></summary>

S4 scored slightly higher when I compared the two models under the same full fine-tuning setup.

| Model | Mean validation Top-1 across five folds | Image encoder parameters |
| --- | ---: | ---: |
| S3 | 98.85% | 125.1M |
| S4 | 99.05% | 321.6M |

I chose **S3** because its image encoder has about 61% fewer parameters and the accuracy gap was small. These scores measure classification among the 23 known landmarks.

[Experiment results and selection criteria](https://github.com/HyunKN/ondevice-landmark-assistant#why-the-app-uses-s3)

</details>

### [HaksaPick](https://github.com/HaksaPick/haksapick-chat) · LLM engineering for campus recommendations

I used LangChain to connect Claude to a campus notice service. Claude interprets student interests and eligibility criteria. The server checks the evidence against the original notice and makes the final recommendation. It flags unclear eligibility or deadlines for review and saves preference changes only with student approval.

<details>
<summary><strong>How I fixed inaccurate quotes in AI recommendations</strong></summary>

When the model copied supporting passages, it sometimes added sentences that never appeared in the notice. I numbered the source sentences and asked the model to select only their IDs. The server retrieves the original text for each selected ID and displays it with the recommendation.

</details>

<details>
<summary><strong>How the first AI internship listing moved from 320th to 3rd</strong></summary>

Processing the newest notices in batches of 30 could exhaust the daily analysis budget before the system reached relevant listings. I changed the SQL query to prioritize titles matching the student's approved interests before selecting a batch.

| Candidates | Newest first | Interests first |
| ---: | ---: | ---: |
| 2,313 | 320th | 3rd |
| 2,318 | 325th | 1st |

Each row shows where the first title mentioning an AI internship appeared in one observed job. I kept both candidate pools intact and measured retrieval order before model evaluation.

[SQL changes and measurements](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/technical-review/2026-12-02-demo-engineering-review.md#8-추천-후보를-늦게-발견하는-문제와-sql-개선)

</details>

### Nubi · Designing a Gyeongbokgung Palace guide around visitor needs

During prototype testing, we found that visitors who photographed a palace hall might want its name or the meaning of the inscription above the door. My team and I added a way for visitors to **choose a location and topic directly** so they could explore inscriptions or decorative paintwork even when photo recognition failed.

### [LocalTwin](https://github.com/HyunKN/hub-fork) · Neighborhood market analysis

I built LocalTwin during the four-week [AI Agent Challenge](https://github.com/connect-AIAgentChallenge-26-1), organized by NAVER Connect Foundation and Seoul National University. On the final day, **I presented the project at NAVER 1784.**

I linked storefront locations to Seoul’s commercial district data so prospective business owners could compare neighborhoods. The map shows [quarterly sales, foot traffic, competitor counts, and business openings and closures](https://github.com/HyunKN/hub-fork/blob/main/docs/features/market-analysis.md).

## Blog

I write about what I learn from my projects, the experiments I run, and how I solve problems along the way.

**[Read my blog on Tistory (in Korean) ↗](https://doryo.tistory.com/)**
