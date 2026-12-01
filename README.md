<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Elasticsearch & OpenSearch as Tables in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-elasticsearch/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-elasticsearch/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-elasticsearch/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-elasticsearch?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/elasticsearch/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-elasticsearch</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (Go) that queries an **Elasticsearch /
OpenSearch** index as a SQL table from DuckDB. It uses **Point-In-Time (PIT) +
`search_after`** for consistent, resumable **deep pagination** — the deprecated
stateful scroll API is *not* used. The pagination cursor (the PIT id + the last
hit's sort values) is externalized into the worker's gob-encoded scan state, so a
scan resumes statelessly across VGI batch boundaries with **no duplicates and no
drops**.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/elasticsearch/">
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

ATTACH 'elasticsearch' AS elasticsearch (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-elasticsearch'
);

-- Bind the column schema for the products index from an explicit fields
-- spec: the _id/_score meta columns plus one typed column per declared
-- source field.
DESCRIBE SELECT _id, _score, name, price
FROM elasticsearch.main.es_search(
  'http://localhost:9200',
  'products',
  fields => 'name:keyword,price:double'
);

-- Bind the schema for a projected, filtered, sorted read of the products
-- index — name/price project down via _source filtering and price > 100
-- pushes into the query DSL.
DESCRIBE SELECT name, price
FROM elasticsearch.main.es_search(
  'http://localhost:9200',
  'products',
  fields => 'name:keyword,price:double'
)
WHERE price > 100
ORDER BY price DESC;

-- Bind the schema for an error-log scan over the logs-* index pattern on an
-- Elasticsearch cluster, using API-key auth, the Elasticsearch PIT dialect,
-- and a raw query-DSL escape hatch.
DESCRIBE SELECT level
FROM elasticsearch.main.es_search(
  'https://es.example.com',
  'logs-*',
  fields => 'level:keyword',
  api_key => 'BASE64APIKEY',
  flavor => 'elasticsearch',
  query => '{"term":{"level":"error"}}'
);
```

## Documentation

- **[Orchard: Query Elasticsearch & OpenSearch as Tables](https://query.farm/products/orchard/connectors/elasticsearch/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/elasticsearch/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
