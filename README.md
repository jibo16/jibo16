# Jorge Vergara

**Data acquisition systems · Market intelligence · Quantitative research**

I reverse-engineer how platforms publish data and build scrapers that can recover from interruptions. At Noctivel, we trace records back to their sources before they inform a decision.

[Local developments](#local-developments) · [Open the GitHub map](./coordinate-audit-example.geojson)

## Try it here

A trade newsletter and a buyers’ forum both report a shortage. How many independent sources support the claim?

<details>
<summary><strong>Open the newsletter’s evidence</strong></summary>

The newsletter quotes a message from a distributor.

</details>

<details>
<summary><strong>Open the forum’s evidence</strong></summary>

The forum posts a screenshot of that same distributor’s message. Both reports trace back to **one source**.

</details>

[**Run the full source-tracing demo**](https://noctivel.com/#investigacion) · [Explore the catalog overlap matrix](https://noctivel.com/Inteligencia.dc.html#solapamiento)

[![Animation tracing two reports back to one shared source. Open the full exercise on Noctivel.](./trace-a-signal.gif)](https://noctivel.com/#investigacion)

## Explore the work

### Mexican real estate

**56,213 listings with more precise platform-reported coordinates.** We audited 173,455 pins that pointed to area centers, rejected invalid and clustered candidates, and retained approximation labels wherever the evidence fell short. The June 2026 inventory covered **3.55 million listing rows across 16 portals**.

[**Explore the interactive map on GitHub**](./coordinate-audit-example.geojson) · [Coordinate audit](https://noctivel.com/Casos.dc.html#trabajo-ubicacion) · [Dataset inventory](https://noctivel.com/Inteligencia.dc.html#escala)

The map uses synthetic points. Open the purple pin for the area-level estimate and the amber pins for the two more specific candidates.

### Fragrance sourcing at Augurea

**A 50-variant bulk buy we stopped recommending.** We matched the proposed items against **160,139 historical records from 47 sources** using fragrance, size and concentration. We established 36 defensible matches and withdrew the recommendation to buy the entire lot. We also modeled preorder demand, lead times and cash exposure with **20,000 Monte Carlo paths** over 24 months.

[Assortment decision](https://noctivel.com/Casos.dc.html#trabajo-lote) · [Commercial finance study](https://noctivel.com/Casos.dc.html)

### Systematic trading research · Equities, ETFs and crypto

I study U.S. equities, ETFs and crypto with Numba-accelerated backtests, out-of-sample checks, cross-market tests and intraday replay. I use simulated execution to evaluate strategy robustness and position sizing.

## Local developments

### HermesProsperitas · Quantitative research and paper trading

I built an event-driven backtesting and paper-trading platform for testing strategies and risk controls. It includes tick, volume and dollar bars, historical replay, and tests for the paper engine and signal orchestration. [Earlier public DAX and VOO research](https://github.com/jibo16/ProyectPredictor)

### Noctivel Data Observatory · Real estate analytics

A bilingual React and FastAPI platform for Mexican housing indicators and dashboards. Its data model carries location precision through to the API. The prototype includes account-scoped watchlists and PostgreSQL row-level security.

### Perfumes_success · Collector orchestration

A Python and Prefect system for running fragrance collectors concurrently and monitoring changes in prices and availability. It budgets resources per worker, resumes interrupted captures using saved cursors, and keeps the last valid output available during a failed write.

### Ecommerce_Success · Commerce engineering

A React and TypeScript storefront and admin interface with a local Supabase and PostgreSQL stack. The integration tests cover idempotent payment webhooks and repeated delivery.

### Mobility research prototype

A geospatial analysis workflow that organizes road-event observations over time and generates interactive maps for inspection.

### Corvyn · Desktop computer vision

A C#/.NET companion for Windows. It reads screen state, presents a click-through overlay and records a persistent campaign history.

## Engineering behind the work

I went from finding listing IDs in sitemaps to comparing how platforms represent the same record across interfaces and running collectors concurrently. When fragrance crawls ended with partial catalogs, we isolated the cause and added persistent cursors so later runs could resume.

<details>
<summary>Orchestration, redundancy and technical stack</summary>

- **Acquisition.** Isolated and staggered Python processes for property collection. Prefect, HTTPX and Pydantic for fragrance collection, with resource budgets and per-source locks.
- **Recovery and corroboration.** We retain source-specific history and test that interrupted writes preserve the last valid snapshot. We compared 104 catalogs across 5,356 pairs to investigate shared coverage. [Source independence study](https://noctivel.com/Inteligencia.dc.html#solapamiento)
- **Data and applications.** MySQL, PostgreSQL/PostGIS, DuckDB and Parquet. Docker Compose with PostgreSQL and Redis in the real estate development environment. Django, FastAPI, React and Vite for applications.
- **Modeling and backtesting.** pandas, NumPy, Numba, Jupyter and TradingView Pine Script.

</details>

![An illustrated observatory where a silicon wafer transforms scattered signals into structured data.](./silicon-observatory.jpg)

*We write spells in code and run them on carefully engineered rocks.*

[Noctivel](https://noctivel.com/) · [LinkedIn](https://www.linkedin.com/in/jorge-vergara-dominguez/)

[![Profile badge loads](https://komarev.com/ghpvc/?username=jibo16&label=Profile+badge+loads&color=62487a&style=flat-square)](https://github.com/antonkomarev/github-profile-views-counter)
