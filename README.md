# Goodnight Inn | Investment Plan 2027 to 2032

A two-page Power BI report built for **Round 1 of the Power BI Dataviz World Championships** (Pillow & Key Group investment challenge). It reviews the Goodnight Inn budget hotel brand and recommends how the Board should spend a $60M investment budget, with the impact measured through 2032.

![Brand Review](screenshots/GoodnightInn_Page1_BrandReview.png)
![Investment Strategy](screenshots/GoodnightInn_Page2_InvestmentStrategy.png)

## The brief

Pillow & Key Group is a fictional hospitality company with four hotel brands. Each entrant picks one brand and answers two questions for the Board:

1. **Brand review:** where does the brand stand today (2021 to 2025)?
2. **Investment strategy:** where should the money go (2027 to 2031), and what is the impact through 2032?

Rules: at least three initiatives including one focused on growth, stay within budget, use only the provided data, exactly two visible report pages.

## Page 1: Brand Review

Goodnight Inn is busy but losing margin.

- Revenue grew 42% from 2021 to 2025, but operating margin peaked at 36.5% in 2023 and fell to 33.7% in 2025.
- Online travel agencies grew from 33% to 50% of room revenue, and distribution costs rose from $12.6M to $22.7M.
- NPS fell from 8.5 to 3.3. Years since renovation correlate strongly with lower NPS, and the 10 oldest hotels now have negative NPS.
- Airport hotels lead on revenue per available room (RevPAR). Gatwick is 90% full with RevPAR of $145, the highest in the brand.

## Page 2: Investment Strategy

**Recommendation: $16.0M across four projects**, with $44M held in reserve.

| Project | Capex | Why |
|---|---|---|
| Direct booking app | $5.0M | Reduce dependence on online travel agencies |
| Self check-in kiosks | $2.0M | Faster check-in; requires the app |
| Revenue management system | $2.4M | Address stalled pricing |
| Gatwick 40-room extension | $6.6M | Growth where demand is strongest |

Expected case: pays back in 2032, positive NPV at 8%, operating profit rising to $76.4M a year (2025 dollars). $29.5M of the reserve is earmarked for a refresh of the 10 oldest hotels in 2029 if their revenue starts to slip.

The Board can switch between Low, Expected and High scenarios, compare three plans in one click (Digital only, Recommended, Full investment), or tick projects to build their own plan, with a warning if it goes over budget.

## How the model works

- **ProjectTimeline:** a calculated DAX table with one row per project per month (2027 to 2032), recording build or live phase, capex spend, revenue lost while rooms are out of service, and ramp-up factor.
- Rules come from the dataset's FinanceParameters table: capex spread evenly over each build, ramp-up of 50%, 85% then 100%, 2025 dollars versus 2025 actuals, NPV at 8% discounted to 2026, no project before January 2027.
- Key measures: Profit Uplift, Net Cash Flow, Cumulative Net Cash (running total over the date table), NPV, Payback Year, Guest Score Uplift and Budget Status.
- Brand KPIs: occupancy, ADR, RevPAR, operating margin, OTA revenue share and survey-weighted NPS, with year-over-year and 2021 baseline comparisons.

## Design and accessibility

- Custom theme where colour carries meaning: coral for problems, teal for the plan and positive results, amber for investment.
- Insight-led chart titles, including a dynamic title on the cash flow chart.
- Alt text on every visual (dynamic on the cash flow chart), logical tab order, contrast checked against WCAG guidelines, and colour never the only signal.

## Repository contents

- `GoodnightInn_InvestmentPlan.pbix`: the report
- `screenshots/`: images of both pages

## How to open

Open the PBIX in Power BI Desktop (Windows). The data is included in the file.

## Data

The dataset was provided by the challenge organisers and describes a fictional company.
