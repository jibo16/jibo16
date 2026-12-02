# Jorge Vergara

**Data acquisition engineering · Reverse engineering · Quantitative research**

I investigate where data lives, build systems that can collect it repeatedly, and verify what the resulting records can support. At Noctivel, that work informs property market analysis and purchasing decisions for Augurea.

[Engineering](#engineering) · [Case studies](#case-studies) · [Financial research](#financial-research) · [Technology](#technology) · [Noctivel](https://noctivel.com/) · [LinkedIn](https://www.linkedin.com/in/jorge-vergara-dominguez/)

![A data wizard’s observatory. A silicon wafer turns scattered signals into mapped points, a time series and structured records.](./silicon-observatory.jpg)

*We write spells in code and run them on carefully engineered rocks.*

## Engineering

### From listing IDs to multiple acquisition routes

I started with individual real estate scrapers. By February 2026, I had turned that work into a three-stage pipeline for sitemap discovery, listing ID inventory and detail collection. As the work expanded, I reverse-engineered how platforms represent the same property across different interfaces. When a collection route left gaps, I looked for other published representations and historical captures, then checked what each could actually recover.

### From one collector at a time to concurrent systems

I built an orchestrator that runs property collectors in isolated Python processes and staggers launches to control database load. For fragrance collection, we used Prefect to launch concurrent runs and added worker budgets based on memory and browser demand. Source locks prevent overlapping runs for the same catalog.

### Recovering from interruptions

When several fragrance collectors repeatedly returned partial catalogs, we tested the infrastructure hypothesis in live runs. The runs were exhausting their execution budgets before finishing and had no saved position. We adjusted the pacing and added persistent cursors so work could resume. Publication tests check that an interrupted write preserves the last valid snapshot.

### Redundancy and source independence

We keep historical captures and source-specific records so we can reprocess observations and fill gaps from other sources. In fragrance research, we compared **104 catalogs across 5,356 pairs** to investigate shared coverage. We traced agreements to their origin before using them as independent evidence for a purchase. [Published methods](https://noctivel.com/Inteligencia.dc.html)

### Reproducible environments

We packaged the real estate development environment in **Docker Compose** with FastAPI, PostgreSQL and Redis. We also used containers to test tenant isolation with ordinary PostgreSQL roles. The collection systems use Python workers, with Prefect orchestration in the fragrance pipeline.

## Case studies

- **Mexican real estate.** The June 2026 inventory contained **3,548,607 listing rows** across six datasets covering 16 portals. We audited records whose coordinates pointed to a zone center and recovered more precise, platform-reported coordinates for **56,213 listings**. We retained approximation labels where the evidence was insufficient. [Dataset inventory](https://noctivel.com/Inteligencia.dc.html#escala) · [Coordinate audit](https://noctivel.com/Casos.dc.html#trabajo-ubicacion)
- **Fragrance intelligence at Augurea.** Collectors track price and availability across retailers and suppliers. Matching uses fragrance identity, concentration, size and presentation. We checked **50 proposed variants against 160,139 historical records from 47 sources**, found 36 defensible matches and withdrew the recommendation to buy the entire lot. [Published case studies](https://noctivel.com/en/)

## Financial research

- **Systematic trading lab.** I work with historical data for U.S. equities, ETFs and crypto. The lab runs Numba-accelerated backtests, out-of-sample and cross-market checks, and intraday replays. I use it to investigate sector rotation and position sizing, with simulated execution in Binance Spot Demo. [Early DAX and VOO notebooks](https://github.com/jibo16/ProyectPredictor)
- **Commercial finance at Augurea.** We model landed cost across exchange rates, freight and taxes, and test how purchasing decisions tie up cash. We ran **20,000 Monte Carlo paths over 24 months** to compare preorder scenarios under different demand and lead times. [Published analysis](https://noctivel.com/Casos.dc.html)

## Technology

| Work | Tools |
| --- | --- |
| Collection and orchestration | Python, HTTPX, Prefect, Pydantic |
| Storage and spatial analysis | MySQL, PostgreSQL, PostGIS, DuckDB, Parquet |
| Development environments | Docker Compose, Redis, PostgreSQL |
| Product interfaces | Django, FastAPI, React, Vite |
| Modeling and backtesting | pandas, NumPy, Numba, Jupyter, TradingView Pine Script |
