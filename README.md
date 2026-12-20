# Shama Kolhar

### Turning raw, unvalidated data into statistical insight, predictive models and business decisions.

**Data and Product Analytics** &nbsp;|&nbsp; **MSc Data Science, Distinction, University of Exeter** &nbsp;|&nbsp; **Bengaluru, India**

I clean and validate large datasets in **SQL and Python**, isolate the key drivers through **exploratory data analysis and hypothesis testing**, and deliver the results as **machine learning models and Power BI dashboards**. When a result looks anomalous, I trace it to the source before I report it.

> **189,606** pull requests analysed &nbsp;|&nbsp; **118,558** hotel bookings cleaned &nbsp;|&nbsp; **€16.7M** in lost bookings explained

**[LinkedIn](https://www.linkedin.com/in/shamakolhar)** &nbsp;|&nbsp; **[MergeMate, live app](https://mergemate.streamlit.app)** &nbsp;|&nbsp; **[Hotel recommendations memo](https://github.com/ShamaKolhar/hotel-cancellations/blob/main/reports/recommendations_memo.md)**

---

## Three times the data looked wrong

Finding a number is easy. Knowing when not to trust it is the part I care about.

| What I saw | What was really going on | What I did |
|---|---|---|
| Pull requests with one GitHub label were merged **0%** of the time, and with another, **94%** | GitHub updates the label after a merge, so it was giving away the answer | Dropped it and worked out who was new from the full history ([MergeMate](https://github.com/ShamaKolhar/MergeMate)) |
| Hotel bookings with a non-refundable deposit were cancelled **99%** of the time | Nearly all came from one country through group and agency channels, which points to how they were recorded | Flagged it for checking and kept it out of the conclusions ([Hotel Cancellations](https://github.com/ShamaKolhar/hotel-cancellations)) |
| A cancer-risk model gave **1,422** exams almost the same score | It was trained without the setting I was using to measure its uncertainty | Traced the cause and redesigned the method ([Dissertation](https://github.com/ShamaKolhar/AsymMirai_Uncertainty-Quantification)) |

---

## Featured analysis

### [MergeMate](https://github.com/ShamaKolhar/MergeMate)

**Is open source getting harder for newcomers? Yes, and sharply since 2024.**

First pull requests merged within 30 days, across 50 projects:

```text
2021  ███████████████████ 57%
2022  ████████████████████ 60%
2023  ███████████████████ 56%
2024  ███████████████████ 56%
2025  ████████████████ 48%
2026  █████████████ 38%
```

- **Scale:** 189,606 pull requests collected through the GitHub API, with 11,442 first-time contributions analysed in SQL.
- **Retention:** newcomers whose first pull request was merged were twice as likely to come back within 90 days (22% vs 11%). That's a link, not proof of cause.
- **Product:** a [live app](https://mergemate.streamlit.app) estimates a pull request's chance of being merged, explains why, and checks it against that project's own rules.

<details>
<summary><b>How I built and tested it</b></summary>

- Trained a LightGBM model with time-based cross-validation. It reached a ROC-AUC of 0.714 on a held-out 2026 test set, level with logistic regression, so I report both.
- Cut the calibration error by 38% after finding the model was too optimistic about 2026.
- Built a review coach with LangChain and Claude, then hand-checked 20 of the AI judge's verdicts and agreed with 18.
- Designed an [A/B test](https://github.com/ShamaKolhar/MergeMate/blob/main/docs/ab_test_design.md) to measure whether the advice leads to more merges. It hasn't been run yet.

`Python` `SQL` `LightGBM` `Optuna` `MLflow` `LangChain` `Claude` `FastAPI` `Streamlit`

</details>

### [Hotel Booking Cancellations](https://github.com/ShamaKolhar/hotel-cancellations)

**€16.7M of bookings never turned into a stay. The further ahead people book, the more they cancel.**

Share of bookings cancelled, by how far ahead they were made:

```text
0-7 days     ██ 10%
8-30 days    ███████ 28%
31-90 days   █████████ 38%
91-180 days  ███████████ 45%
181-365 days ██████████████ 56%
Over a year  █████████████████ 68%
```

- **Cost:** 37.3% of 118,558 bookings were cancelled or ended in a no-show, worth 39% of booked revenue.
- **Where it goes:** online travel agents account for 61% of the lost revenue, even though group bookings cancel more often.
- **Recommendation:** trial a first-night deposit on bookings made more than 90 days ahead. It pays off if it puts off fewer than about 14% of the guests who would have stayed.

<details>
<summary><b>How I got there</b></summary>

- Turned mostly empty agent and company IDs into useful yes/no flags, and removed 832 records that couldn't be real, including a €5,400-a-night typo.
- Tested three deposit scenarios, from no guests put off to 10%, because the data can't show how guests would react. The estimate runs from €0.45M to €1.58M kept over two years.
- Built a one-page Power BI dashboard and wrote a short memo for a revenue team.

`Python` `pandas` `Matplotlib` `Power BI` `DAX`

</details>

---

## More projects

- **[Trust-Aware AI for Mammography](https://github.com/ShamaKolhar/AsymMirai_Uncertainty-Quantification)** (MSc dissertation): can a breast cancer risk model tell you when it isn't sure? Built on 145,482 mammograms, narrowed to 31,686 usable images. The redesigned version is still being tested on real data.
- **[P2P Invoice Exception Intelligence](https://github.com/ShamaKolhar/P2P-Invoice-Exception-Intelligence)**: where does a purchasing process go wrong? Of 251,734 order lines in a real SAP log, 34.1% triggered at least one of six exception rules.
- **In progress:** a product analytics project on EdNet, a learning-app dataset, using PostgreSQL, Python and Power BI.

---

## What I can do

| | What I do | With |
|---|---|---|
| **Clean** | Validate, preprocess and reshape large, messy datasets | Python, pandas, NumPy, Excel |
| **Query** | Join, group and summarise data to answer a business question | SQL |
| **Explore** | Exploratory analysis, descriptive statistics, hypothesis testing | Python, Jupyter Notebook |
| **Show** | Dashboards, charts and presentations | Power BI, Matplotlib, Excel, PowerPoint |
| **Predict** | Linear and logistic regression, decision trees, random forest, gradient boosting | scikit-learn |
| **Work with AI** | Evaluate LLM answers, build basic RAG applications | LangChain, Claude Code |

## Experience and education

**AI/LLM Analyst, Innodata** (remote), January to August 2026
Checked AI answers for factual errors and hallucinations, wrote prompts for training data, and annotated image, video and text data. Rated exceptional in weekly quality audits.

**MSc Data Science, University of Exeter**, 2024 to 2025
Distinction, with a Global Excellence Scholarship.

**BE Computer Science and Engineering, SJB Institute of Technology**, 2020 to 2024
First Class with Distinction.

---

**Got messy data? [Let's talk on LinkedIn.](https://www.linkedin.com/in/shamakolhar)**
