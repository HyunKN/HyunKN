![HyunKN · AI Engineer](./assets/seoul.svg)

<p align="center">
  <strong>LLM Applications &nbsp;·&nbsp; AI Agents &nbsp;·&nbsp; Multimodal AI</strong><br>
  <strong>English</strong> · <a href="./README.ko.md">한국어</a> &nbsp; / &nbsp; <a href="https://doryo.tistory.com/">Blog (KO)</a>
</p>

I'm a computer science student building AI applications. I work on how models find evidence, when agents should ask for approval, and how to choose a model for the device it runs on.

## Selected projects

### [HaksaPick](https://github.com/HaksaPick/haksapick-chat) · Campus notice search and personalization

> “Find AI internships open to undergraduates and let me know when applications open again.”

I built the search and personalization features for our team’s campus notice service. Claude identifies two requests in that sentence. LangGraph routes each one separately. **Search runs immediately** using SQL and BM25. **Future alerts require approval**, so the student sees a proposed change first. The server checks ownership and the settings version before saving approved changes.

<details>
<summary><strong>Why was the first AI internship notice 320th in line?</strong></summary>

We processed 30 notices at a time, newest first. The daily model budget could run out before we reached a relevant notice. I changed the SQL ordering to prioritize titles matching approved interests and computed the exclusion keys once per query.

| Candidates | Newest first | Interests first |
| ---: | ---: | ---: |
| 2,313 | 320th | 3rd |
| 2,318 | 325th | 1st |

These are the positions of the first title mentioning an AI internship in two observed queues, before the model evaluated eligibility.

</details>

[Approval flow](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/B_DIALOGUE_APPROVAL_DESIGN.md) · [SQL measurements](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/technical-review/2026-12-02-demo-engineering-review.md#8-추천-후보를-늦게-발견하는-문제와-sql-개선) · [Demo screenshots](https://github.com/HaksaPick/haksapick-chat/blob/main/docs/evidence/demo-20261202/README.md)

### [Mimir-Skills](https://github.com/HyunKN/Mimir-Skills) · Coding agent workflows

I wrote reusable skills for handing off unfinished work, explaining pull requests, and investigating CI failures. In one example, a Linux job times out and passes on retry. The agent records what happened, leaves the cause open, and tells the next reviewer which three runs to watch.

[Handoff skill](https://github.com/HyunKN/Mimir-Skills/blob/main/skills/prepare-handoff/SKILL.md) · [Sample CI investigation](https://github.com/HyunKN/Mimir-Skills/blob/main/examples/linux-ci-rerun-watch/.ai/records/decisions/dec-20260316-linux-ci-rerun-watch-001.json)

### [Landmark Assistant](https://github.com/HyunKN/ondevice-landmark-assistant) · Image and text search

I trained and evaluated MobileCLIP2 models for 23 Seoul landmarks, then integrated the image and text encoders into an Android app with ONNX Runtime. I used **40 training runs** (8 configurations × 5 folds) to compare validation accuracy, then weighed the results against encoder size.

<details>
<summary><strong>Why ship S3 when S4 scored higher?</strong></summary>

| Model | Mean validation Top-1 | Image encoder parameters |
| --- | ---: | ---: |
| S3 | 98.85% | 125.1M |
| S4 | 99.05% | 321.6M |

I chose S3 for its **61% smaller image encoder** by parameter count. The gap was 0.20 percentage points in five-fold validation on the 23 known classes.

</details>

[Experiment results](https://github.com/HyunKN/ondevice-landmark-assistant#experiment-evidence) · [Deployment findings](https://github.com/HyunKN/ondevice-landmark-assistant#deployment-findings)

## More work

- **[LocalTwin](https://github.com/HyunKN/hub-fork)** — I connected storefront locations to Seoul’s commercial district data so prospective business owners could compare neighborhoods. I presented the project at NAVER 1784 during the AI Agent Challenge.
- **Nubi** — A visitor photographing a palace hall might want to read its inscription. Our team added manual place and topic selection so visitors could explore Gyeongbokgung even when photo recognition failed.

## Tools I use

`Python` `PyTorch` `LangChain` `LangGraph` `FastAPI` `Java` `Spring Boot` `PostgreSQL`
