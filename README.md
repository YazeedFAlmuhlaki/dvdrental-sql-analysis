# dvdrental-sql-analysis

**SQL case study on the PostgreSQL “DVD Rental” dataset.**  
Joins, CTEs, window functions, and aggregations to answer four business questions, with Excel pivot charts for clear visuals.

---

## Contents
- `queries.txt` — all four SQL queries, well-formatted and commented by question.
- `report.pdf` — concise slide deck with charts, titles, and brief explanations.
- 

> Note: The sample database dump is **not** included. See Setup below.

---

## Questions answered
1. **Set 1 – Q1**: List every *family* movie (Animation, Children, Classics, Comedy, Family, Music), its category, and the number of times it was rented.
2. **Set 1 – Q2**: Compute quartiles (Q1–Q4) of `film.rental_duration` across **all films** (via `NTILE(4)`), then show only family titles with their quartile.
3. **Set 2 – Q1**: For each year/month, count how many rental orders **each store** fulfilled (store attributed via `rental → staff → store`).
4. **Set 2 – Q2**: Find the **top 10** paying customers in **2007** (by total amount), and show their **monthly payment counts and amounts**.

---

## Setup (PostgreSQL)

1) Install PostgreSQL locally.  
2) Download the standard **DVD Rental** sample dump (custom `.tar`/`.backup` format).  
3) Create and restore:

```bash
# Create database
createdb dvdrental

# Restore the sample dump (update the path/filename)
pg_restore -d dvdrental /path/to/dvdrental.tar
