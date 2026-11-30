# Data Analytics & AI Pipelines

**Connor Reynolds** · Intelligence Analysis, Applied Computing minor · James Madison University

Projects from **IA 340: Data Analytics**. They cover cloud data pipelines: pulling data from APIs and AWS S3, storing it in SQL and NoSQL databases, cleaning it with pandas, and using large language models to analyze and query text at scale.

`Python` `pandas` `AWS S3` `AWS Secrets Manager` `PostgreSQL` `MongoDB Atlas` `OpenAI API` `RAG` `seaborn`

---

## Projects

| | Project | What it does | Stack |
|---|---|---|---|
| ⭐ | **[LA Crime Trends](la-crime-trends/)** | Original analysis of 1M+ LAPD crime reports (2020–present): monthly trends, top crime types, and a data-quality finding about the 2024 reporting change | S3, pandas, seaborn |
| | **[LLM Twitter Pipelines](llm-twitter-pipelines/)** | RAG chatbot over a vector database of tweets, plus LLM-based sentiment, emotion and entity extraction written back to MongoDB | MongoDB Atlas Vector Search, OpenAI |
| | **[Census SQL Analysis](census-sql-analysis/)** | Loads 15 years of Census data into PostgreSQL, then analyzes it with SQL window functions | Census API, PostgreSQL |
| | **[Data Cleaning Basics](data-cleaning-basics/)** | Exploratory cleaning and analysis of COVID-19 and retail sales data | S3, pandas |

---

## Featured: LA Crime Trends

![Monthly reported crimes in Los Angeles](la-crime-trends/images/monthly_trend.png)

- Reported crime rose from about 15,500–18,500 incidents per month in 2020–21 to a plateau of about 19,000–20,500 in 2022–23.
- Vehicle-related crime dominates: stolen vehicles alone account for about 115,000 reports.
- **The 2024 "drop" isn't real.** LAPD switched to a new NIBRS-based records system in March 2024 and stopped updating this dataset, so the decline is a reporting artifact.

→ [Full notebook](la-crime-trends/la_crime_trends.ipynb)

---

## Notes
- **Security:** No credentials are stored in this repo. All API keys and database connection strings are loaded at runtime from AWS Secrets Manager.
- **Attribution:** The LLM, Census and COVID notebooks follow IA 340 course tutorials (Twitter/RAG material adapted from [LBSocial](https://www.lbsocial.net)). The LA crime analysis is my own independent project.
