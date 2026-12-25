<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Interactive BI Dashboards Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesoee"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Interactive-BI-Dashboards/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Interactive-BI-Dashboards?style=flat-square&logo=github" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome Interactive BI Dashboards

## 🚀 Top Interactive BI Dashboards Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Self-Service Visual Analytics, BI-as-Code Data Apps, Semantic Layer Dashboards, Embedded Analytics & AI Natural-Language Querying*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Interactive BI Dashboards**. These systems empower data teams and business stakeholders to explore relational databases and cloud data warehouses through interactive cross-filtering, drag-and-drop chart builders, SQL/notebook-backed dashboards, BI-as-code version control, embedded customer-facing analytics, and natural-language AI querying.



**Examples** include Databricks AI/BI Dashboards, Tableau, Microsoft Power BI, Google Cloud Looker, Sigma Computing, Omni, Preset (Apache Superset Cloud), Metabase Cloud, Mode, and Domo (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted self-service BI platforms (`Apache Superset`, `Metabase`, `Lightdash`, `Redash`, `DataEase`, `Frappe Insights`, `rill`), BI-as-code & reactive data-app frameworks (`Evidence`, `Observable Framework`, `Streamlit`, `Vizro`, `Marimo`), headless semantic BI layers (`Cube`), and interactive charting libraries (`Apache ECharts`, `Plotly`, `Vega-Lite`) — ideal for BI engineers, analytics engineers, data scientists, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global Business Intelligence (BI) and data analytics market is estimated at **$35B–$40B+** in annual spend, growing steadily at ~10–12% CAGR as enterprises adopt cloud data warehouses, embedded analytics, and AI natural-language querying. The sector is **moderately fragmented**: hyperscalers and incumbents (Microsoft Power BI, Tableau/Salesforce, Google Looker) command the largest enterprise share, while high-growth challengers (Databricks AI/BI, Sigma, Omni) and a vibrant open-source ecosystem (Superset, Metabase, Streamlit, Evidence) capture specialized modern data-stack and BI-as-code workloads.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power BI](https://microsoft.com)** | Enterprise business intelligence suite offering interactive DAX-powered reports, Power Query data modeling, Copilot AI visuals, and Microsoft Fabric integration. | **$14/user/month** (Pro, billed annually); **$24/user/month** (PPU, billed annually); Fabric F-SKUs from **~$263/month** | **Free forever (Power BI Desktop / Free):** Local authoring & personal `My workspace` only; **no cloud sharing or collaboration** | **~$3T+ market cap** (Microsoft; >$200B annual revenue) |
| **[Google Cloud Looker & Looker Studio](https://google.com)** | Governed enterprise BI platform powered by the LookML semantic modeling layer alongside Looker Studio for rapid self-service dashboards. | **Looker:** **$5,000/month** platform fee (Standard, up to 50 users) + **$30–$125/user/month**; **Looker Studio Pro:** **$9/user/project/month** | **Looker:** **90-day free trial** ($0 instance); **Looker Studio:** **Free forever** for unlimited reports with native Google connectors (no team workspaces) | **~$2T+ market cap** (Alphabet; Google Cloud >$30B/yr revenue; Looker acquired for $2.6B) |
| **[Tableau (Salesforce)](https://tableau.com)** | Industry-standard visual analytics and interactive BI platform featuring VizQL drag-and-drop exploration, Tableau Pulse AI insights, and cross-database blending. | **$15/user/month** (Viewer), **$42/user/month** (Explorer), **$75/user/month** (Creator) on Standard (billed annually; min 1 Creator) | **14-day free trial** (Tableau Cloud/Server); **Tableau Public** is **free forever** for public, non-private data | **~$250B+ market cap** (Salesforce; >$30B/yr revenue; Tableau acquired for $15.7B) |
| **[Databricks AI/BI Dashboards](https://databricks.com)** | AI-powered interactive dashboarding and Genie natural-language analytics suite built directly into the Databricks Lakehouse with Unity Catalog governance. | **$0.22/DBU** (SQL/BI Warehousing) & **$0.07/DBU** (Genie); **$0 per-seat/viewer fee** | **14-day free trial** (free trial DBUs; cloud VM costs may apply); **Community Edition** is **free forever** for learning | **$236B valuation** (>$8B revenue run-rate) |
| **[Mode (ThoughtSpot)](https://mode.com)** | Collaborative analytics workspace combining SQL editors, Python/R notebooks, and interactive visual dashboards for data analysts and business teams. | **~$49,000/year** median contract (Mode); ThoughtSpot Essentials starts at **$25/user/month** (billed annually) | **Mode Studio:** **Free forever** for up to **3 users** (basic SQL/Python/R); **14-day free trial** for Pro | **$4.2B valuation** (ThoughtSpot; >$150M ARR; Mode acquired for $200M) |
| **[Sigma Computing](https://sigmacomputing.com)** | Cloud-native spreadsheet-interface BI platform enabling business users to interactively pivot, drill down, and analyze billions of rows directly in Snowflake, BigQuery, and Databricks. | **~$300/month** entry reseller tier; enterprise platform from **$150,000/year** + **~$2,000/creator/year** ($0/viewer) | **14-day free trial** (for teams / up to 5 users via cloud marketplaces) | **$3B valuation** (>$200M ARR) |
| **[Omni](https://omni.co)** | Modern BI platform uniting a governed dbt-compatible semantic modeling layer with flexible ad-hoc SQL/spreadsheet exploration and interactive dashboards. | Custom annual contracts (typically **multi-thousand $/month**, positioned ~50% below Looker stack costs) | **Guided free trial / POC** upon request (no self-serve free tier) | **$1.5B valuation** (~$10M+ ARR, 4x YoY growth) |
| **[Domo](https://domo.com)** | Cloud-native BI and data experience platform delivering real-time KPI cards, automated ETL pipelines, mobile dashboards, and embedded analytics apps. | **$30,000/year** starting Tier 1 contract (median **~$50,000/year**; unlimited user seats, credit-based) | **30-day free trial** (no credit card required; full core features) | **~$300M–$320M annual revenue** (core AI/data business acquired by Progress Software for $400M; ~$140M–$175M market cap) |
| **[Metabase Cloud](https://metabase.com)** | Managed cloud hosting for open-source Metabase providing intuitive no-code visual query building, interactive drill-through dashboards, and white-label embedding. | **$100/month** (Starter, includes 5 users; +$6/extra user/mo) or **$575/month** (Pro, includes 10 users; +$12/extra user/mo) | **14-day free trial** on Starter & Pro; **Open Source** is **free forever** (self-hosted, unlimited users) | **~$13M–$16M estimated ARR** ($51M–$53M total VC funding) |
| **[Preset (Managed Apache Superset)](https://preset.io)** | Fully managed cloud service built by the original creators of Apache Superset offering multi-workspace dashboards, embedded analytics, and zero-maintenance upgrades. | **$20/user/month** (Professional, billed annually) or **$25/user/month** (monthly) | **Free forever (Starter):** Max **5 users**, **1 workspace**, hibernates after **30 days** of inactivity (no SSO/RBAC/embedding) | **Private Series B** (undisclosed valuation/revenue; backed by Benchmark & NEA) |



## 🛠️ Open-Source GitHub Projects

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Apache-2.0 enterprise-ready data exploration and visualization platform featuring 40+ interactive chart types, cross-filtering, SQL Lab, RBAC, and semantic metrics.

- **[Apache ECharts (`apache/echarts`)](https://github.com/apache/echarts)** [![GitHub stars](https://img.shields.io/github/stars/apache/echarts?style=social&color=white)](https://github.com/apache/echarts/stargazers)  
  Apache-2.0 powerful open-source JavaScript visualization library delivering interactive dashboards, geo maps, Sankey diagrams, and WebGL rendering for millions of data points.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  AGPL-3.0 popular open-source BI and embedded analytics platform enabling non-technical users to build interactive drill-through dashboards and SQL/visual queries in minutes.

- **[Streamlit (`streamlit/streamlit`)](https://github.com/streamlit/streamlit)** [![GitHub stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Apache-2.0 open-source Python framework turning data scripts into shareable, interactive web dashboards with sliders, filters, and Plotly/Altair/ECharts visuals.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  BSD-2-Clause lightweight open-source SQL query and visualization platform enabling teams to build parameterized dashboards and threshold alerts across 40+ data sources.

- **[DataEase (`dataease/dataease`)](https://github.com/dataease/dataease)** [![GitHub stars](https://img.shields.io/github/stars/dataease/dataease?style=social&color=white)](https://github.com/dataease/dataease/stargazers)  
  GPL-3.0 open-source drag-and-drop BI and data visualization tool featuring rich dashboard templates, big-screen KPI layouts, and multi-source database connectors.

- **[Plotly & Dash (`plotly/dash`)](https://github.com/plotly/dash)** [![GitHub stars](https://img.shields.io/github/stars/plotly/dash?style=social&color=white)](https://github.com/plotly/dash/stargazers)  
  MIT-licensed Python/R/Julia framework for building analytical web applications and interactive BI dashboards without writing JavaScript.

- **[Marimo (`marimo-team/marimo`)](https://github.com/marimo-team/marimo)** [![GitHub stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Apache-2.0 reactive Python notebook and interactive web app builder combining SQL cells, DuckDB, and live UI filters.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Apache-2.0 universal open-source semantic layer and headless BI API providing centralized metric definitions, pre-aggregation caching, and row-level security for dashboards.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  MIT-licensed BI-as-code framework turning SQL queries and Markdown into fast, interactive, version-controlled data apps and dashboards powered by DuckDB WASM.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  MIT-licensed open-source Looker alternative built natively on dbt transforming dbt models and metrics into governed, self-service interactive dashboards.

- **[Vizro (`mckinsey/vizro`)](https://github.com/mckinsey/vizro)** [![GitHub stars](https://img.shields.io/github/stars/mckinsey/vizro?style=social&color=white)](https://github.com/mckinsey/vizro/stargazers)  
  Apache-2.0 low-code Python toolkit built by McKinsey on Plotly and Dash for creating modular, responsive, multi-page interactive BI dashboards with minimal code.

- **[Observable Framework (`observablehq/framework`)](https://github.com/observablehq/framework)** [![GitHub stars](https://img.shields.io/github/stars/observablehq/framework?style=social&color=white)](https://github.com/observablehq/framework/stargazers)  
  ISC-licensed open-source static-site generator for building fast, reactive, code-driven interactive dashboards and data apps using SQL, Python, R, and JavaScript.

- **[Rill (`rilldata/rill`)](https://github.com/rilldata/rill)** [![GitHub stars](https://img.shields.io/github/stars/rilldata/rill?style=social&color=white)](https://github.com/rilldata/rill/stargazers)  
  Apache-2.0 operational BI and conversational analytics dashboard engine built on DuckDB and ClickHouse for sub-second slice-and-dice dimensional exploration.

- **[Frappe Insights (`frappe/insights`)](https://github.com/frappe/insights)** [![GitHub stars](https://img.shields.io/github/stars/frappe/insights?style=social&color=white)](https://github.com/frappe/insights/stargazers)  
  AGPL-3.0 100% open-source business intelligence and visual query builder offering interactive dashboards, custom expressions, and seamless ERPNext/SQL integration.



- **[Shaper (`taleshape-com/shaper`)](https://github.com)**  

  Apache-2.0 minimal, SQL-first embeddable analytics dashboard platform powered by DuckDB and React for fast, lightweight operational reporting.



- **[Helical Insight Community Edition (`helicalinsight`)](https://github.com)**  

  AGPL-3.0 open-source Java BI framework offering drag-and-drop ad-hoc dashboarding, canned reports, and multi-tenant embedding APIs.



### Additional Strong Open-Source Options



- **[Marimo (`marimo-team/marimo`)](https://github.com)** for an Apache-2.0 reactive Python notebook and interactive web app builder combining SQL cells, DuckDB, and live UI filters.

- **[Perspective (`finos/perspective`)](https://github.com)** for a FINOS Apache-2.0 WebAssembly/C++ streaming pivot table and interactive data visualization engine built for high-frequency datasets.

- **[Graphic Walker / PyGWalker (`Kanaries/pygwalker`)](https://github.com)** for an Apache-2.0 open-source Tableau-like drag-and-drop visual exploration interface embedded in Jupyter, Streamlit, and React apps.

- **[Vega & Vega-Lite (`vega/vega-lite`)](https://github.com)** for a BSD-3-Clause declarative JSON grammar of interactive graphics enabling rich cross-filtering and linked selections.

- **[DuckDB-Wasm (`duckdb/duckdb-wasm`)](https://github.com)** for executing sub-second analytical SQL queries directly inside browser-based dashboards over Parquet files with zero backend latency.



**Frameworks for building custom systems**: Combine **Apache Superset / Metabase / Lightdash** (for self-service team BI) or **Evidence / Observable Framework / Vizro** (for BI-as-code data apps) with **Cube** (for governed semantic metrics & caching) and **DuckDB / ClickHouse** for a complete, vendor-independent interactive BI stack.



## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Interactive-BI-Dashboards&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Interactive-BI-Dashboards&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Interactive BI Dashboards**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data & analytics community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer
