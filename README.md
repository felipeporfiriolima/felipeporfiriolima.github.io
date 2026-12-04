# Felipe Porfirio · Portfolio

Personal portfolio of **Felipe Porfirio**, Senior Data Engineer (SQL Server performance, ETL/ELT, Databricks, Delta Lake and RAG pipelines).

🔗 **Live site:** https://felipeporfiriolima.github.io/ · [Versão em português](https://felipeporfiriolima.github.io/pt/)

## Featured projects

| Project | Stack | Highlight |
|---|---|---|
| [Service Order Knowledge Base (RAG)](https://github.com/felipeporfiriolima/intelligent-service-order-knowledge-base) | Python · ChromaDB · Embeddings | Semantic search over Service Orders and attachments |
| [Delta Lake Performance Optimization](https://github.com/felipeporfiriolima/delta-lake-optimization) | Databricks · Delta Lake | 200 → 7 files, up to 48% faster queries, 80% less data scanned |
| [Databricks Sales Pipeline](https://github.com/felipeporfiriolima/databricks-sales-pipeline) | Databricks · PySpark · DLT | Medallion architecture with two-level quarantine |
| [SQL Server Index Rationalization](https://github.com/felipeporfiriolima/sql_index_optimization) | T-SQL · DMVs | ~16.66 GB of index storage released |
| [SQL Server Query Performance Intelligence](https://github.com/felipeporfiriolima/sql_server_workload_analysis) | T-SQL · DMVs | Ranks the most expensive queries by CPU, I/O and time |

## Structure

```
index.html            English page
pt/index.html         Portuguese page
css/styles.css        Start Bootstrap Resume theme (Bootstrap 5), unmodified
css/custom.css        Portfolio theme: colors, light/dark mode, components
js/scripts.js         Scrollspy, theme toggle, project filters
assets/docs/          Resume PDFs (EN and PT)
assets/img/           Profile photo, favicon, social share images
```

When adding a project, update **both** `index.html` and `pt/index.html`. The `data-category` attribute on each
`.project-item` (`ai`, `databricks`, `sql`) controls the filters.

## Run locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Credits

Based on [Start Bootstrap - Resume](https://startbootstrap.com/theme/resume) (MIT).
