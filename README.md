# Data Analytics Portfolio

I'm a data analyst candidate in Taipei who's bilingual in English and Mandarin. 

Two projects below: why Brazilian marketplace deliveries run late (Power BI, PostgreSQL), and where payments fail and how to flag fraud (SQL, PostgreSQL, Python).

I'm looking for roles where I turn data into decisions, such as data analyst, business analyst, operations analyst, reporting/BI analyst, marketing or e-commerce analyst, or bilingual operations roles that use SQL, Power BI, Excel, or Python.

## Projects

### Olist E-commerce: Late Deliveries and Review Scores (Power BI, PostgreSQL)

[olist-delivery-reviews-analysis](https://github.com/JTx3y4/olist-delivery-reviews-analysis)

Two-page Power BI report on about 98,000 orders from the Brazilian marketplace Olist that uses data mostly from 2017 to 2018.

I looked at where deliveries run late, what late orders line up with (seller handling time, carrier transit time, and the promised delivery date), and how review scores differ for late orders.

Main finding: late orders average 2.27 stars vs 4.29 for on-time orders, and late rates are the highest in the states with the shortest promise buffers.

I built a data model with one-to-many relationships and a custom date table, plus DAX measures for late delivery rate, promise buffer, and review score. Totals were cross-checked using PostgreSQL queries.

### Payments Analytics: Failures, Fees, and Fraud (SQL, PostgreSQL, Python)

[payments-failures-fees-fraud-sql](https://github.com/JTx3y4/payments-failures-fees-fraud-sql)

SQL analysis of simulated payments data using 1,000 customers, 50 merchants, and about 50,000 transactions over 12 months. I designed the schema, cleaned the raw JSON in pandas, loaded it into PostgreSQL, and answered six business questions on failures, fees, volume, and fraud.

Main finding: cross-border payments fail about twice as often as domestic ones (about 12% vs. 5% to 6.5%) and carry fees one percentage point higher. I tested a velocity rule (5 transactions in 5 minutes) that flagged 20 customers accounting for all 132 fraud-labeled transactions.

The data came from a generator written with AI assistance, so the findings show the method rather than real-world rates.

## Skills

- **SQL (PostgreSQL):** joins (including finding unmatched rows), CTEs and subqueries, window functions (ROW_NUMBER, RANK, LAG, running totals), frequency distributions, date handling, data-quality checks. Used in both projects.
- **Power BI:** data modeling, DAX (CALCULATE, time intelligence, VAR / RETURN), Power Query, drill-through pages, custom tooltips, row-level security. Used in the Olist project: data model, date table, DAX measures.
- **Excel:** XLOOKUP and INDEX/MATCH, SUMIFS / COUNTIFS, dynamic arrays, pivot tables, data cleaning.
- **Python:** pandas (cleaning, groupby, merge) and SQLAlchemy to load data into PostgreSQL. Shown in the payments project.
- **SEO and web analytics:** Google Analytics, Google Search Console, Ahrefs, Screaming Frog.

## Background

I'm an American who has lived in Taiwan for 19 years. I spent 10 years as a bilingual ESL teacher, two years at an immigration center giving presentations to potential clients, and a year as an SEO coordinator, where I crawled a site, picked 30 of 66 pages to improve in order of effort, and tested title changes on pages stuck at positions 3 and 4 in search results. That is where I first worked with web traffic data and found I enjoyed the analysis.

## Languages

- **English:** native.
- **Mandarin:** TOCFL Band C (the highest level, 2012), 19 years in Taiwan, 10 years teaching in Mandarin. I'm building my business and analytics vocabulary, and I can work with Taiwanese teams and overseas stakeholders.
