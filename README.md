# Jorge Vergara

**Web scraping · Data engineering · Quantitative finance**

I build web scrapers, data pipelines and research tools. At [Noctivel](https://noctivel.com/en/), we turn scattered catalogs and listings into datasets for buying, pricing and market analysis.

[Scraping systems](#scraping-systems) · [Financial research](#financial-research) · [Technology](#technology) · [LinkedIn](https://www.linkedin.com/in/jorge-vergara-dominguez/)

![A data wizard’s observatory. A silicon wafer turns scattered signals into mapped points, a time series and structured records.](./silicon-observatory.jpg)

*We write spells in code and run them on carefully engineered rocks.*

## Scraping systems

### Fragrance market intelligence · Augurea

Our crawlers track price, availability and catalog changes across retailers and suppliers. The pipeline matches offers by fragrance, concentration, bottle size and presentation so that prices can be compared across sources and over time.

**A purchasing decision.** We checked 50 proposed variants against **160,139 historical records from 47 sources**, found 36 defensible matches and withdrew the recommendation to buy the entire lot. [Published case studies](https://noctivel.com/en/)

### Real estate intelligence · Mexico

We collect sale and rental listings across property portals, normalize their attributes and retain location confidence. The geospatial pipeline compares asking prices and price per square meter by neighborhood.

**A coordinate audit.** We recovered more precise, platform-reported coordinates for **56,213 listings** and kept approximation labels for records with less precise locations. [Published coordinate audit](https://noctivel.com/Casos.dc.html)

## Financial research

### Systematic trading lab

I build and test strategies for U.S. equities, ETFs and crypto. The lab prepares historical market data, runs Numba-accelerated backtests, checks results out of sample and across markets, and replays intraday sessions. I use it to study sector rotation and position sizing, with paper trading in Binance Spot Demo. [Early public DAX and VOO notebooks](https://github.com/jibo16/ProyectPredictor)

### Commercial finance · Augurea

We model landed cost under different exchange rates, including freight and taxes, and estimate how much cash a purchase ties up in inventory. We ran **20,000 Monte Carlo paths over 24 months** to compare preorder scenarios across demand, lead times and cash. [Published financial analysis](https://noctivel.com/Casos.dc.html)

## Technology

| Work | Tools |
| --- | --- |
| Scraping and data validation | Python, HTTPX, Pydantic |
| Storage and spatial analysis | PostgreSQL, PostGIS, DuckDB, Parquet |
| Statistics and backtesting | pandas, NumPy, Numba, Jupyter, TradingView Pine Script |
| APIs, interfaces and deployment | Django, FastAPI, React, Vite, Docker |
