# Jorge Vergara

**Data acquisition systems · Market intelligence · Quantitative research**

I reverse-engineer how platforms publish data and build scrapers that can recover from interruptions. At Noctivel, we trace records back to their sources before they inform a decision.

[![Two reports trace back to the same distributor’s message. Open the interactive source-tracing exercise.](./trace-a-signal.gif)](https://noctivel.com/#investigacion)

[**Trace the reports yourself**](https://noctivel.com/#investigacion) · [Compare catalogs in an interactive matrix](https://noctivel.com/Inteligencia.dc.html#solapamiento)

## Explore the work

### Mexican real estate

**56,213 listings with more precise platform-reported coordinates.** We audited 173,455 pins that pointed to area centers, rejected invalid and clustered candidates, and retained approximation labels wherever the evidence fell short. The June 2026 inventory covered **3.55 million listing rows across 16 portals**.

[Coordinate audit](https://noctivel.com/Casos.dc.html#trabajo-ubicacion) · [Dataset inventory](https://noctivel.com/Inteligencia.dc.html#escala)

<details>
<summary>Open the interactive map example</summary>

Select a pin to see what it represents. The purple pin refers to an area. The two amber pins illustrate candidates from more specific records. These coordinates were drawn for this example.

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {"type":"Feature","properties":{"title":"Example search area","description":"A schematic area that contains two different observations.","stroke":"#8357ac","stroke-width":2,"fill":"#8357ac","fill-opacity":0.13},"geometry":{"type":"Polygon","coordinates":[[[-99.2,19.412],[-99.178,19.412],[-99.178,19.424],[-99.2,19.424],[-99.2,19.412]]]}},
    {"type":"Feature","properties":{"title":"Approximate location","description":"An area-level pin. Multiple listings may share this coordinate.","marker-color":"#8357ac","marker-size":"medium"},"geometry":{"type":"Point","coordinates":[-99.189,19.418]}},
    {"type":"Feature","properties":{"title":"Candidate A","description":"Illustrative location from a more specific record.","marker-color":"#aa6630","marker-size":"medium"},"geometry":{"type":"Point","coordinates":[-99.195,19.42]}},
    {"type":"Feature","properties":{"title":"Candidate B","description":"A second illustrative location within the same area.","marker-color":"#aa6630","marker-size":"medium"},"geometry":{"type":"Point","coordinates":[-99.182,19.416]}}
  ]
}
```

</details>

### Fragrance sourcing at Augurea

**A 50-variant bulk buy we stopped recommending.** We matched the proposed items against **160,139 historical records from 47 sources** using fragrance, size and concentration. We established 36 defensible matches and withdrew the recommendation to buy the entire lot. We also modeled preorder demand, lead times and cash exposure with **20,000 Monte Carlo paths** over 24 months.

[Assortment decision](https://noctivel.com/Casos.dc.html#trabajo-lote) · [Commercial finance study](https://noctivel.com/Casos.dc.html)

### Systematic trading research

I built a lab for U.S. equities, ETFs and crypto. It uses Numba-accelerated backtesting, out-of-sample and cross-market tests, intraday replay, and simulated execution to evaluate strategies and position sizing.

[Early DAX and VOO research notebooks](https://github.com/jibo16/ProyectPredictor)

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
