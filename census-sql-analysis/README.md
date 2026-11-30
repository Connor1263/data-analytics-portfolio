# Census SQL Analysis

A two-step pipeline. Run the notebooks in order.

| Step | Notebook | What it does |
|---|---|---|
| 1 | [`1_collect_census_data.ipynb`](1_collect_census_data.ipynb) | Pulls state population and median household income (2005–2019) from the Census API and loads them into PostgreSQL tables |
| 2 | [`2_rhode_island_sql_analysis.ipynb`](2_rhode_island_sql_analysis.ipynb) | Uses SQL on those tables to compute year-over-year population growth (with a `LAG()` window function), compare population with income, and find the year with the largest population gain |

**Stack:** Census API, PostgreSQL (psycopg2), pandas, matplotlib, AWS Secrets Manager
