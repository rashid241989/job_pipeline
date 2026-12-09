# Progress log

## 2026-12-08

- Created project folder, Git repo (branch main) and venv (.venv)
- Wrote .gitignore: secrets, rebuildable folders, data. Tested: .env hidden from Git
- Created structure: data/raw, docs, src, sql, README.md, requirements.txt
- Decided: Postgres = source (OLTP), DuckDB = warehouse (OLAP), Postgres joins after Phase 5
- Wrote README.md: intro, data flow, pipeline layers
- Next: requirements.txt, first commit, push to GitHub