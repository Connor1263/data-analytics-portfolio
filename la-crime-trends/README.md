# LA Crime Trends (2020–Present)

**Question:** How has the volume of reported crime in Los Angeles changed since 2020, and which crime types are most common?

**Data:** [LAPD Crime Data from 2020 to Present](https://catalog.data.gov/dataset/crime-data-from-2020-to-present), 1M+ reported incidents

**Pipeline:** data.gov CSV → AWS S3 → pandas (date parsing, null checks, year/month features) → seaborn

## Results

![Monthly trend](images/monthly_trend.png)

- About 15,500–18,500 reports per month in 2020–21, rising to a plateau of about 19,000–20,500 in 2022–23.
- The decline after early 2024 is a **reporting-system artifact**: LAPD moved to a NIBRS-based records system on March 7, 2024 and stopped updating this dataset.

![Top 15 crimes](images/top_crimes.png)

- Stolen vehicles are the most common report (~115,000), about 50% more than the next category.
- Vehicle-related categories (theft, burglary from a vehicle, theft from a vehicle) total about 255,000 reports.

## Next steps
- Merge in the LAPD NIBRS Offenses dataset to extend the trend past March 2024.
- Map hotspots by LAPD area using the lat/long fields.

→ **[Open the notebook](la_crime_trends.ipynb)**
