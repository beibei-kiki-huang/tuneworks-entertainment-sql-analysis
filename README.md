# TuneWorks Entertainment Analytics
### SQL + Python EDA | USC Marshall DSO | November 2025

![SQL](https://img.shields.io/badge/SQL-EDA-blue)
![Python](https://img.shields.io/badge/Python-Visualization-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## Project Overview

End-to-end data analysis engagement for TuneWorks, a mid-sized entertainment
agency managing entertainers, agents, customers, and bookings. Conducted as
a simulated consulting project (McBrainsey & Co.) with both independent SQL
analysis and AI-assisted Python/ChatGPT parallel workflow.

---

## Key Findings

| Area | Insight |
|---|---|
| Revenue concentration | Top 5–6 entertainers drive majority of total revenue |
| Top entertainer | Country Feeling: highest demand, revenue, and contract price |
| Group vs solo | Group entertainers generate **88%** of total revenue |
| Supply gap | Modern Rock, 40's Ballroom, 80's Music — demand exists, no supply |
| Top market | Bellevue (~$32K) leads all cities; significant gap vs lower-tier cities |
| Pricing outlier | Engagement #99 (~$14K) — clear outlier heavily skewing averages |
| Seasonality | January 2018 demand spike; peak start times: 8pm, 5pm, 2pm |
| Agent risk | Some agents over-reliant on a single customer — concentration risk |

---

## Analysis Workflow

**Stage 1 — Data Familiarization:** Reviewed all tables (Agents, Customers,
Entertainers, Engagements), built full data dictionary, identified ambiguous fields

**Stage 2 — Data Cleaning:** Missing value checks, duplicate detection, outlier
identification (e.g. agent salary = $50)

**Stage 3 — EDA:** Univariate and multivariate SQL analysis, cross-table joins,
KPI calculation; parallel Python analysis via ChatGPT + Google Colab

**Stage 4 — Recommendations:** Customer segmentation, entertainer tiering,
agent performance rebalancing, revenue optimization

---

## Recommendations Summary

**Customer Strategy:** Premium tiers for top clients; geographic expansion
in Bellevue, Auburn, Tacoma

**Entertainer Optimization:** Formalize "Preferred Artist" relationships;
redirect underbooked entertainers; fill supply gaps in Modern Rock & 80's Music

**Agent Performance:** Reduce single-client dependency; incentivize
balanced portfolio management

**Revenue Optimization:** Pricing buckets by entertainer tier; premium
pricing for short-duration bookings

---

## Human vs AI: Key Takeaways

ChatGPT accelerated SQL generation, visualization, and pattern summarization.
The team contributed business judgment — identifying unrealistic values (salary = $50),
validating assumptions, and prioritizing strategically relevant insights.
**Combining both produced stronger outcomes than either approach alone.**

---

## Project Files

| File | Description |
|---|---|
| `SQL_presentation.pdf` | Executive presentation deck |
| `SQL_G1_Independent_Work.docx` | Full SQL analysis + data dictionary |
| `SQL_G1_ChatGPT_Collaboration.docx` | AI-assisted analysis + Python code |
| `TuneWorks_Data_Dictionary.xlsx` | Complete data dictionary |
| `SQL_G1_Key_Takeaways.docx` | Human vs AI reflection |

---

## Team — SQL Group 1 | USC Marshall DSO 552 (November 2025)
Kiki Huang · Charlie Quan · Ashley Yang · Haofeng Zhang ·
Yichen Su · Jingya Hu · Angela Sun · Olivia Tang
