# Myles Williams

**Finance Officer & Financial Analyst** · London, UK

I work in finance and use code to remove manual reporting bottlenecks. Rather than sticking to a single stack, I pick the right tool for the financial problem: building structured ledgers and ETL pipelines in Go and SQL, running variance and quantitative analysis in Python, and delivering reconciled executive reporting in Power BI.

![Finance & Reporting](https://img.shields.io/badge/Finance_%26_Reporting-1B365D?style=flat-square)
![Go](https://img.shields.io/badge/Go-2F4858?style=flat-square)
![Python](https://img.shields.io/badge/Python-2F4858?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-2F4858?style=flat-square)
![Power BI & DAX](https://img.shields.io/badge/Power_BI_%26_DAX-2F4858?style=flat-square)

<!-- TODO: Uncomment and add your links when ready
[Email](mailto:<your-email>) · [LinkedIn](<your-linkedin-url>) · [Portfolio](<your-portfolio-url>)
-->

---

## Featured Project: Automated Ledger & Income Statement Dashboard

<!-- TODO: Export your Power BI Income Statement dashboard to assets/income-statement-dashboard.png -->
![Income Statement Dashboard](./assets/income-statement-dashboard.png)

```text
Ledger / Source Data → Custom Go Ledger DB (WAL + Snapshots) → Flat JSON / CSV HTTP API → Power BI Executive Dashboard
```

- **Financial problem solved:** Turns raw ledger entries into a reconciled, drill-down Income Statement with period filtering, removing manual spreadsheet consolidation from month-end reporting.
- **Accounting & storage design:** Append-only ledger engine written from scratch in Go (zero external dependencies) with whole-number `int64` GBP storage, sign normalization (positive revenue, negative expense, compensating reversals instead of overwrites or deletes), CRC32 Write-Ahead Log crash recovery, and atomic snapshot compaction.
- **BI integration:** Serves flat JSON (`GET /v1/transactions`) and CSV (`GET /v1/transactions.csv`) endpoints directly into Power BI and Excel via parameterized Power Query scripts.
- **Tools used:** `Go`, `Power Query (M)`, `Power BI`, `DAX`
- **Repository:** [TraderMyles/go-build-database](https://github.com/TraderMyles/go-build-database)

---

## Toolkit

| Financial Job-to-be-Done | Tools & Technologies | Where I Use It |
| :--- | :--- | :--- |
| **Financial Modeling & Quantitative Analysis** | Python (`pandas`, `NumPy`), Variance & Portfolio Analysis | Budget-vs-actual diagnostics, portfolio risk/return analysis, and company fundamentals |
| **Data Engineering & Automation** | Go, SQL, ETL workflows | Reliable ledger ingestion, relational data modeling, and repeatable reporting pipelines |
| **Executive Reporting & BI** | Power BI (`.pbip` / TMDL), DAX | Reconciled P&L / Income Statement models, period comparisons, and drill-down dashboards |
| **Workflow & Version Control** | Git, GitHub | Version-controlled code, Power BI semantic models, and reproducible analysis |

---

## Selected Projects

| Project | Financial Focus | Tools Used | Link |
| :--- | :--- | :--- | :--- |
| **go-build-database** | Append-only GBP accounting ledger (CRC32 WAL recovery, reversal entries) feeding a Power BI Income Statement dashboard | Go, Power Query, Power BI, DAX | [Repo](https://github.com/TraderMyles/go-build-database) |
| **Variance-Analysis-GPT** | Automated budget-vs-actual variance breakdown and narrative commentary | Python, GPT | [Repo](https://github.com/TraderMyles/Variance-Analysis-GPT) |
| **Portfolio_Analysis** | Portfolio performance tracking, allocation review, and return analysis | Python | [Repo](https://github.com/TraderMyles/Portfolio_Analysis) |
| **Company_Financial_Analysis** | Financial statement analysis, key ratios, and company fundamentals | Python | [Repo](https://github.com/TraderMyles/Company_Financial_Analysis) |
| **Moving_Avereage_Analysis** | Moving-average trend and crossover analysis across market price series | Python | [Repo](https://github.com/TraderMyles/Moving_Avereage_Analysis) |

<!-- TODO: add upcoming project (paste additional rows into the table above as new repos go live):
| **Project Name** | One-line financial problem solved | Go, SQL | [Repo](https://github.com/TraderMyles/<repo-name>) |
-->

---

Open to **Financial Analyst**, **FP&A**, and **Financial Systems** conversations where commercial finance meets hands-on automation.
