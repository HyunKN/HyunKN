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
<summary><strong>How do I keep quotes faithful to the original notice?</strong></summary>

Claude sometimes added words when copying a passage. I gave each source passage an ID and asked Claude to select the IDs supporting its answer. The server retrieves the exact text and rejects invalid references.

[Source lookup](https://github.com/HaksaPick/haksapick-chat/blob/main/core/app/notice/notice_evidence.py) · [Tests for invalid references](https://github.com/HaksaPick/haksapick-chat/blob/main/core/tests/test_notice_evidence_ids.py)

</details>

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

### Nubi · A visual guide to Gyeongbokgung Palace

Two visitors can take the same photo and have different questions. One wants the name of the hall. The other wants to know what the inscription above the door means. After testing the prototype, our team added a way to **choose a place and a topic directly**, even when the model couldn’t identify the building.

### [LocalTwin](https://github.com/HyunKN/hub-fork) · Comparing Seoul’s commercial districts

I linked storefront locations to Seoul’s public data so prospective business owners could compare [quarterly sales, foot traffic, and nearby competitors](https://github.com/HyunKN/hub-fork/blob/main/docs/features/market-analysis.md) on a map. I built LocalTwin during the four-week AI Agent Challenge and presented it at **NAVER 1784**.

## Tools I use

`Python` `PyTorch` `LangChain` `LangGraph` `FastAPI` `Java` `Spring Boot` `PostgreSQL`

---

**[SSACTHREE Book Store](https://github.com/nhnacademy-be7-Ssacthree)** · I worked with six teammates to build an online bookstore using Java and Spring Boot in NHN Academy’s 7th backend cohort.
