# Progress log

## 2026-12-08

- Created project folder, Git repo (branch main) and venv (.venv)
- Wrote .gitignore: secrets, rebuildable folders, data. Tested: .env hidden from Git
- Created structure: data/raw, docs, src, sql, README.md, requirements.txt
- Decided: Postgres = source (OLTP), DuckDB = warehouse (OLAP), Postgres joins after Phase 5
- Wrote README.md: intro, data flow, pipeline layers
- Next: requirements.txt, first commit, push to GitHub

## 2026-12-09

- Installed pandas and duckdb in the venv; saved exact versions to requirements.txt with pip freeze
- First commit (43ad420): .gitignore, README.md, requirements.txt, docs/progress.md
- Created public GitHub repo job_pipeline and pushed main (github.com/rashid241989/job_pipeline)
- Phase 1 complete
- Next: Phase 2, explore the Kaggle dataset

## 2026-12-09 - Phase 2 started

- Dataset: jobvetta/global-direct-employer-job-postings-25k-sample (Kaggle)
- Licence CC BY-NC 4.0, 74.8 MB, CSV + Parquet, 94 columns
- Jobvetta API covers India only, 50 calls/day free (early access)
- Next: download the file into data/raw and load it with pandas
