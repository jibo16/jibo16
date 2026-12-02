# Jorge Vergara

**Data acquisition systems · Market intelligence · Quantitative research**

I build scrapers and data pipelines for markets where the evidence is scattered across platforms. At [Noctivel](https://noctivel.com/), I investigate how platforms publish data, design collectors that can recover from interruptions, and validate the results before they inform a decision.

## Selected work

### Mexican real estate

**We recovered more precise platform-reported coordinates for 56,213 listings.** We revisited 173,455 listings whose pins pointed to area centers. We rejected invalid and clustered candidates, then kept the approximation label wherever we could not support a better location. The June 2026 inventory covered **3.55 million listing rows across 16 portals**.

[Coordinate audit](https://noctivel.com/Casos.dc.html#trabajo-ubicacion) · [Dataset inventory](https://noctivel.com/Inteligencia.dc.html#escala)

### Fragrance purchasing at Augurea

**We withdrew a recommendation to buy an entire 50-variant lot.** The pipeline checked the proposal against **160,139 historical records from 47 sources**, matching fragrance, bottle size and concentration. We established 36 defensible matches. A separate commercial finance study used **20,000 Monte Carlo paths** to compare preorder demand, lead times and cash exposure over 24 months.

[Purchasing and commercial finance studies](https://noctivel.com/Casos.dc.html)

### Systematic trading research

I built a research lab for U.S. equities, ETFs and crypto. I use Numba-accelerated backtests, out-of-sample tests and intraday replay to investigate strategy robustness and position sizing, with simulated execution in Binance Spot Demo.

[Early public DAX and VOO research notebooks](https://github.com/jibo16/ProyectPredictor)

![An illustrated observatory where a silicon wafer turns scattered signals into mapped points, a time series and structured records.](./silicon-observatory.jpg)

*We write spells in code and run them on carefully engineered rocks.*

## Engineering behind the work

I went from discovering listing IDs through sitemaps to reverse-engineering how platforms represent data across interfaces and coordinating multiple collectors. When fragrance crawls stopped partway through, we reproduced the failure, traced it to the execution budget and added persistent cursors so they could resume.

<details>
<summary>Orchestration, redundancy, deployment and tools</summary>

- **Acquisition and concurrency.** Isolated, staggered Python processes for property crawls. Prefect, HTTPX and Pydantic for fragrance collection, with resource budgets and per-source locks.
- **Recovery and evidence.** We retain source-specific history and test that interrupted writes preserve the last valid snapshot. We compared 104 fragrance catalogs across 5,356 pairs to investigate source overlap. [Source independence study](https://noctivel.com/Inteligencia.dc.html)
- **Data and application stack.** MySQL, PostgreSQL/PostGIS, DuckDB and Parquet for storage and analysis. Docker Compose with PostgreSQL and Redis for the real estate development environment. Django, FastAPI, React and Vite for applications.
- **Quantitative stack.** pandas, NumPy, Numba, Jupyter and TradingView Pine Script.

</details>

[LinkedIn](https://www.linkedin.com/in/jorge-vergara-dominguez/)
