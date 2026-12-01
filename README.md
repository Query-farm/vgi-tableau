<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Tableau Dashboards, Usage, Data Sources and Lineage in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-tableau/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-tableau/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-tableau/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-tableau?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/tableau/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-tableau</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Tableau Cloud and Tableau Server metadata and usage as SQL, read-only, through the
[REST API](https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_ref.htm) and the
[Metadata API](https://help.tableau.com/current/api/metadata_api/en-us/index.html): which
dashboards and worksheets exist and how often they are viewed, who owns what and where it
lives, which data sources and database connections it uses, who has which license, what
the extract refreshes and Prep flows did, and which warehouse tables feed each workbook.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/tableau/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'tableau' AS tableau (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-tableau'
);

-- The dashboards columns (binds only; create a tableau secret and drop
-- LIMIT 0 for rows)
SELECT tool, id, title, folder_path, owner, view_count, url
FROM tableau.main.dashboards
LIMIT 0;

-- The unified.runs columns (binds only; create a tableau secret and drop
-- LIMIT 0 for rows)
SELECT orchestrator, run_id, pipeline, status, started_at, ended_at
FROM tableau.unified.runs
LIMIT 0;

-- The ten most viewed dashboards
SELECT title, folder_path, view_count
FROM tableau.main.dashboards
ORDER BY view_count DESC
LIMIT 10;
```

## Documentation

- **[Orchard: Query Tableau Dashboards, Usage, Data Sources and Lineage](https://query.farm/products/orchard/connectors/tableau/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/tableau/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (filter translation, JWT, sessions, backoff)
make test-sql                  # test/sql/tableau.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
