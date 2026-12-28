![HyunKN · Applied AI & Backend](assets/seoul.svg)

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

I'm a computer science student building **AI-powered search and recommendation systems** and the backends behind them. I focus on getting relevant results to users sooner and making recommendations easy to check against the source.

`Python` `FastAPI` `LangChain` `LangGraph` `Java` `Spring Boot` `PostgreSQL`

## Selected projects

### [LocalTwin](https://github.com/HyunKN/hub-fork) · Neighborhood market analysis

I built LocalTwin during the four-week [AI Agent Challenge](https://github.com/connect-AIAgentChallenge-26-1), organized by NAVER Connect Foundation and Seoul National University. On the final day, **I presented the project at NAVER 1784.**

I linked storefront locations to Seoul’s commercial district data so prospective business owners could compare neighborhoods. The map shows [quarterly sales, foot traffic, competitor counts, and business openings and closures](https://github.com/HyunKN/hub-fork/blob/main/docs/features/market-analysis.md).

### [HaksaPick](https://github.com/HaksaPick/haksapick-chat) · Personalized campus notices

I built the conversation flow for “Find me an AI internship” and “Tell me when the next one opens.” The first request runs a search. The second proposes a preference change that the server saves only after the student approves it.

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

### [Landmark Assistant](https://github.com/HyunKN/ondevice-landmark-assistant#experiment-evidence) · Image classification

I compared eight MobileCLIP2 training configurations using five-fold cross-validation on images of 23 Seoul landmarks.
