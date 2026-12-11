![Retail Weekly Sales BI Dashboard](assets/banner.png)

# Retail Weekly Sales Executive BI Dashboard (Evo Mart)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Power BI](https://img.shields.io/badge/Power%20BI-Executive%20Dashboard-F2C811.svg)](dashboard/evo_mart_sales.pbix)

An executive-ready, mobile-friendly **Power BI Business Intelligence solution** built for multi-branch departmental store leadership. Designed on a clean **Star Schema** data model, it automates weekly sales tracking, Year-over-Year (YoY) growth indexing, Year-to-Date (YTD) revenue rollups, and automated store-manager commission payouts.

---

## Star Schema Data Model

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_WEEKLY_SALES : "week_key"
    DIM_STORE ||--o{ FACT_WEEKLY_SALES : "store_id"
    DIM_DEPARTMENT ||--o{ FACT_WEEKLY_SALES : "department_id"

    DIM_DATE {
        int week_key PK
        int year
        int week_number
        date week_start
        date week_end
    }
    DIM_STORE {
        string store_id PK
        string store_name
        string manager_name
    }
    DIM_DEPARTMENT {
        string department_id PK
        string department_name
    }
    FACT_WEEKLY_SALES {
        int week_key FK
        string store_id FK
        string department_id FK
        float weekly_sales
        int transactions
    }
```

---

## Executive KPI Framework

| KPI / Measure | Definition | Business Decision Enabled |
| :--- | :--- | :--- |
| **Weekly Growth Index** | $(\text{Current Week Sales} / \text{Prior Year Same-Week Sales}) \times 100$ | Instant YoY momentum check (> 100 signals expansion; color-coded for executive scanning) |
| **YTD Sales & Growth Index** | Cumulative fiscal-year sales vs. prior-year YTD benchmark | Tracks full-year pacing across stores and departments |
| **Top 10 / Bottom Performers** | Ranked store & department leaderboards | Surfaces standout units for replication and laggards for operational intervention |
| **Manager Commissions** | Automated `0.5%` weekly sales commission for the Top 5 performing stores | Replaces manual spreadsheet commission calculations with auditable DAX logic |

---

## Business Impact

- **Mobile-First C-Suite Clarity**: High-signal KPI cards and uncluttered layouts tailored for weekly CEO review on desktop or mobile.
- **Automated Weekly Refresh**: Dropping new POS CSV/Excel extracts triggers full DAX recalculation across all visuals and commission tables in minutes.
- **Incentive Alignment**: Transparent Top-5 store commission tracking links weekly store performance directly to leadership rewards.

---

## Project Structure

```text
retail-weekly-sales-bi-dashboard/
├── dashboard/
│   └── evo_mart_sales.pbix      # Interactive Power BI report & Star Schema model
├── reports/
│   └── evo_mart_report.pdf      # Exported executive presentation / static report
├── assets/
│   └── logo.png                 # Brand asset used in dashboard header
├── .gitignore
├── LICENSE                      # MIT License
└── README.md
```

---

## Viewing the Dashboard

1. **Interactive Exploration**: Open [`dashboard/evo_mart_sales.pbix`](dashboard/evo_mart_sales.pbix) in **Power BI Desktop** (Windows).
2. **Executive Preview (No Power BI Required)**: View the exported static report directly in [`reports/evo_mart_report.pdf`](reports/evo_mart_report.pdf).

---

## Executive Dashboard Preview

![Evo Mart Weekly Sales Dashboard Preview](assets/dashboard_preview.png)

---

## License

This project is licensed under the [MIT License](LICENSE).
