# Freelancer Earnings & Job Trends Dashboard
### A Pay-to-Competition and Ratings Analysis | Power BI + Excel

> Does a higher client rating actually mean higher earnings — or is it a ratings trap? This project tests that assumption directly using real freelancer job data, alongside a second question: which job category offers the best pay relative to how competitive it is?

![Executive Overview](screenshots/executive_overview.png)

---

## 🎯 Objective

Freelancers usually pick a job category based on guesswork, not data — and it's widely assumed that a high client rating automatically leads to higher pay. This project tests both assumptions directly:

1. Which job category offers the best pay relative to its competition?
2. Does a higher client rating really increase earnings — or is it a ratings trap?

## 🛠️ Tools Used

| Category | Tools |
|---|---|
| Data Cleaning | Microsoft Excel, Power Query |
| Data Modeling | Power BI (Star Schema), DAX |
| Visualization | Power BI Desktop (7-page interactive dashboard) |

## 📊 Data Sources

| Dataset | Description | Source |
|---|---|---|
| Freelancer Earnings & Job Trends | 1,950 rows, 15 fields — job category, platform, experience level, client region, hourly rate, earnings, client rating, job success rate | [Kaggle](https://www.kaggle.com/datasets/shohinurpervezshohan/freelancerearnings-and-job-trends) — shohinurpervezshohan |
| Cost-of-Living Index | 125 countries aggregated into the primary dataset's 7 client regions, joined to enable fair regional pay comparison | [Numbeo](https://www.numbeo.com/cost-of-living/) |

Data quality: zero nulls, zero duplicates, consistent category spelling — verified before modeling.

## 🧭 Methodology — 3 Metrics Engineered From Scratch

None of these existed in the raw data; each was built to answer a specific question the raw fields couldn't answer alone.

| Metric | Formula | Why |
|---|---|---|
| **Competition Index** | Freelancer count ÷ Jobs completed | No demand/competition signal existed in the raw data |
| **Normalized Rate** | Hourly rate ÷ (Cost of living ÷ 100) | Makes pay comparable fairly across regions |
| **Rating Tiers** | 4 bands: 3.0–3.9 up to 4.8–5.0 | Buckets ratings to directly test the "ratings trap" |

## 📄 Dashboard Pages (7)

| Page | What it shows |
|---|---|
| Executive Overview | KPIs, earnings by category treemap, platform/trend combo chart |
| Pay vs Competition | Pay-to-Competition Ratio by category, live quadrant scatter chart |
| Ratings Trap Analysis | Earnings by rating tier, hourly rate by rating tier |
| Regional Cost of Living Analysis | Raw vs. normalized hourly rate, cost-of-living vs. pay by region |
| Platform & Experience Analysis | Earnings by platform, Platform × Experience heatmap |
| Key Insights & Recommendations | Best category/region/platform/rating tier, top 5 categories |
| Journey | Project narrative from topic selection to final insights |

## 📈 Key Findings

- **Best category:** Digital Marketing has the highest pay-to-competition ratio (8,513), meaning the strongest pay relative to how crowded the category is. App Development is the most oversaturated (7,490).
- **The ratings trap is real:** the 3.0–3.9 rating tier earns nearly the same as the 4.8–5.0 tier ($4,966 vs. $5,301 avg. earnings) — a higher rating does **not** meaningfully predict higher pay.
- **Pay isn't the same as value:** the Middle East has the highest raw hourly rate ($54.51/hr), but once adjusted for cost of living, **Asia gives the best real purchasing power** (normalized rate 132.2 vs. 118.0).
- **Platforms are close:** average earnings sit in a tight $4,923–$5,068 band across all 5 platforms — no platform dominates. Fiverr edges out slightly. Experience level matters more than platform: Intermediate freelancers consistently out-earn both Beginners and Experts.
- **Recommendation:** beginners should target lower-competition, steady-demand categories like Digital Marketing or SEO rather than chasing high star ratings.

## ⚠️ Limitations

- The dataset was very clean (no nulls/duplicates), so cleaning effort focused on outlier review and business-rule validation rather than raw data repair
- Client ratings rarely fall below 3.0, narrowing how far the ratings-trap analysis can be tested at the low end
- One judgment call: Cyprus was grouped under Asia rather than Middle East due to geographic ambiguity in the source cost-of-living data
- The ratings-trap finding is an **observed pattern, not a causal claim** — no controlled experiment was performed

## 🖼️ Screenshots

*(Export each page from Power BI: File → Export → Export to image, or right-click each page tab, and save into `/screenshots` with the filenames below)*

| Executive Overview | Pay vs Competition |
|---|---|
| ![Overview](screenshots/executive_overview.png) | ![Pay vs Competition](screenshots/pay_vs_competition.png) |

| Ratings Trap Analysis | Regional Cost of Living |
|---|---|
| ![Ratings Trap](screenshots/ratings_trap.png) | ![Regional](screenshots/regional_analysis.png) |

## 📁 Repo Structure

```
├── docs/           → Proposal PDF + presentation deck
├── excel/          → Cleaned dataset workbook (RawData, CostOfLiving, CategoryMetrics, MainData, DataCheck)
├── powerbi/         → Dashboard.pbix (7-page interactive dashboard)
├── screenshots/     → Dashboard page exports
```

## 👤 Author

**Dineshkumar M**
B.E. Computer Science Engineering | Data Science, BI & ML
[LinkedIn](#) · [GitHub](#)

---
*Capstone Project 1 — Power BI / Excel Dashboarding*
