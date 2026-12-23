# Step 2 — Cluster, Node, Index, Document

## Goal

Understand the four basic structural concepts used throughout Elasticsearch.

## Key points

- A **cluster** is the Elasticsearch system as a whole.
- A **node** is one running Elasticsearch process/server participating in the cluster.
- An **index** groups documents and has mappings/settings/shards.
- A **document** is a JSON object stored in an index.
- `_id` is Elasticsearch metadata used to identify a document.
- `_source` contains the stored source JSON returned for a document.
- An `_id` is different from a normal `id` field inside `_source`.

## Commands introduced

```http
GET /_cluster/health
GET /_nodes
PUT /movies
GET /_cat/indices?v
PUT /movies/_doc/1
GET /movies/_doc/1
```

## Remember

`GET /movies/_doc/1` is a direct lookup by Elasticsearch `_id`; it is not a search query.
