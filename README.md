# Felipe Porfirio · Portfolio

Site of **Felipe Porfirio**: a commercial home page (custom systems, websites and Business Intelligence) plus a
technical portfolio as Senior Data Engineer (SQL Server performance, ETL/ELT, Databricks, Delta Lake and RAG pipelines).

🔗 **Live site:** https://felipeporfiriolima.github.io/ · **Technical portfolio:** [PT](https://felipeporfiriolima.github.io/carreira/) · [EN](https://felipeporfiriolima.github.io/carreira/en/)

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
index.html              Main page (commercial, PT-BR)
css/home.css            Main page styles
assets/img/home/        Main page project illustrations (SVG)
carreira/index.html     Technical portfolio, Portuguese
carreira/en/index.html  Technical portfolio, English
pt/index.html           Redirect from the old /pt/ address to /carreira/
css/styles.css          Start Bootstrap Resume theme (Bootstrap 5), unmodified
css/custom.css          Technical portfolio theme: colors, light/dark mode, components
js/scripts.js           Scrollspy, theme toggle, project filters
assets/docs/            Resume PDFs (EN and PT)
assets/img/             Profile photo, favicon, social share images
```

The whole site uses one palette: graphite `#171b22` / `#20252e` and gold `#cba967` (`#85652d` for gold text on light
backgrounds). It is defined in `css/home.css` and mirrored in the tokens at the top of `css/custom.css`.

When adding a technical project, update **both** `carreira/index.html` and `carreira/en/index.html`. The `data-category` attribute on each
`.project-item` (`ai`, `databricks`, `sql`) controls the filters.

## Run locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Credits

Based on [Start Bootstrap - Resume](https://startbootstrap.com/theme/resume) (MIT).
