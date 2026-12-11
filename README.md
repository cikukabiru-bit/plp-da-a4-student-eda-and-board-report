# Student Performance EDA and Duka Board Report

PLP Academy · Data Analytics with Python · Week 4 assignment

This repository holds two pieces of work that show both halves of an analyst's job: **finding the story** and **telling it**.

**Engagement 1 · County education office.** An exploratory data analysis of 1,200 students for a County Director of Education who is planning a learner-support programme. It follows the five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses), adds `average_score` and `performance_band`, tests whether the private-school gap persists across attendance and study-hour groups, fits a trend line of score against study hours, and ends with findings, recommendations and limitations.

**Engagement 2 · Duka Electronics board.** A one-page visual report on H1 2026 sales for a non-technical board reading on their phones. It is planned with a storyboard (audience, decision, Big Idea, SCR) before any code, includes a before-and-after chart makeover, and comes with a live Looker Studio dashboard (see [`dashboard.md`](dashboard.md)).

## Repository layout

| Path | Contents |
|---|---|
| `generate_data.py` | Both dataset generators, unchanged: student performance (seed 55) and Duka Electronics (seed 2026) |
| `student_eda.ipynb` | Engagement 1: the five EDA sections, correlation matrix, school-type pivot tables, trend line, Findings, Recommendations and Limitations |
| `board_report.ipynb` | Engagement 2: storyboard, chart code with calculated insight titles, before-and-after makeover, the one-page report and the dashboard data export |
| `figures/` | Six EDA charts (`eda_*.png`) plus `before.png` and `after.png` from the chart makeover |
| `reports/duka_board_report.png` | The one-page board report |
| `dashboard.md` | Public Looker Studio link and screenshots |
| `duka_dashboard_data.csv` | Tidy data for the dashboard, written by `board_report.ipynb` |
| `requirements.txt` | Python libraries used |

The raw generated files (`student_performance.csv`, `duka_sales.csv`) are not committed. They are recreated by `generate_data.py`.

## How to run

```bash
git clone https://github.com/cikukabiru-bit/plp-da-a4-student-eda-and-board-report.git
cd plp-da-a4-student-eda-and-board-report
pip install -r requirements.txt
python generate_data.py
jupyter notebook
```

1. **Regenerate the data:** `python generate_data.py` writes `student_performance.csv` and `duka_sales.csv`. Each notebook also runs it automatically if a file is missing.
2. **Engagement 1:** open `student_eda.ipynb` and choose **Kernel → Restart & Run All**. Charts are saved to `figures/`.
3. **Engagement 2:** open `board_report.ipynb` and choose **Kernel → Restart & Run All**. It saves `figures/before.png`, `figures/after.png`, `reports/duka_board_report.png` and `duka_dashboard_data.csv`.

## Five key EDA insights

1. **About 1 in 12 learners is At Risk:** 99 of 1,200 (8.2%) average below 60; 56.0% are Meeting and 35.8% Exceeding expectations.
2. **Study hours have the strongest link to results:** r = 0.70, and each extra study hour is associated with about 2.1 more points (R² = 0.50).
3. **Low attendance is a strong warning sign:** learners attending less than 70% of days are At Risk at 24.2%, against 2.4% above 85%. When low attendance and bottom-quartile study hours occur together, 60% are At Risk.
4. **Private-school students score 5.5 points higher (76.0 vs 70.5), and attendance and study time do not explain the gap.** It persists in every attendance band and study-hour quartile, and 94 of the 99 At Risk learners attend public schools.
5. **County and gender are poor guides to need:** At Risk shares range only from 6.4% (Nakuru) to 9.2% (Nairobi), and girls and boys average 72.1 and 71.9.

**Recommendation in one line:** target public-school learners with attendance below 70% or bottom-quartile study hours in every county. That is 337 learners (28% of the cohort) and 82% of everyone At Risk, so the programme should be piloted with a comparison group, because these results show association, not causation.

## Duka Electronics: one-page board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

### Board Summary

Duka Electronics earned KES 71.8 million from 1,000 orders in the first half of 2026. Nairobi is our largest branch, bringing in 36% of sales, and two premium products carry the business: laptops and tablets together earn 85% of revenue, laptops alone 58%. The concern is momentum. Daily sales peaked in April and were 17% lower by June, and because so much depends on premium devices, any slip in those sales affects the whole company. We see a clear opportunity: premium orders placed online in Nairobi and Mombasa are worth KES 123,000 on average, 1.7 times a typical order, and online already brings in nearly a third of revenue. For the second half, we recommend three actions: keep laptops and tablets in stock in every branch; run a targeted online campaign for premium devices in Nairobi and Mombasa; and identify what drove April's strong month so we can repeat it.

## Live dashboard

**Public Looker Studio dashboard:** https://lookerstudio.google.com/reporting/8158a508-1e21-4ecc-9d82-fe5a6cc265bf

It has scorecards, a monthly trend, branch and product breakdowns, and date and channel filters. See [`dashboard.md`](dashboard.md) for screenshots and how it was built.
