# Client for the Pangaea Database

[Pangaea database](https://www.pangaea.de/)

## Details

Package includes tools to interact with the Pangaea Database, including
functions for searching for data, fetching datasets by dataset ID,
working with the Pangaea OAI-PMH service, and Elasticsearch service.

## Getting data

The main workhorse function for getting data is
[`pg_data()`](https://docs.ropensci.org/pangaear/reference/pg_data.md).
One thing you may want to do is set a different path for caching the
data you download: see
[pg_cache](https://docs.ropensci.org/pangaear/reference/pg_cache.md) for
details
