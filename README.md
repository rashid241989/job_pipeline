# Job Postings Pipeline

An end-to-end data engineering pipeline built on job-postings data.
It ingests a Kaggle dataset and a live API, lands the raw data,
cleans and models it, and loads it into DuckDB for analysis.

**Status:** In progress, currently Phase 2 (exploring the Kaggle dataset).

## How the data flows

Source (Kaggle file, API, later Postgres) → Bronze → Silver → Gold

All three layers live in DuckDB.

## Pipeline layers

- **Bronze:** raw data, copied in exactly as it arrives from the source. Never edited.
- **Silver:** cleaned data. Correct types, standard formats, no duplicates. Bad rows go to a rejects table with the reason.
- **Gold:** business-ready tables in a star schema (facts and dimensions), ready for reporting.
