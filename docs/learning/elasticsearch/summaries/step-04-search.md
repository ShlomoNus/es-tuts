# Step 4 — `_search` and Result Anatomy

## Goal

Move from direct `_id` lookup to query-based retrieval.

## Key points

- `_search` executes queries against documents.
- `match_all` matches all documents.
- Search hits contain Elasticsearch metadata plus `_source`.
- `hits.total.value` is the number of matching documents (subject to total-hit tracking behavior).
- `hits.hits` is the array actually returned in the current response.
- `_source` filtering controls which source fields are returned; it does not remove them from the stored document.
- `from` and `size` provide basic pagination.
- `_count` returns a count without returning search hits.

## Commands introduced

```http
GET /movies/_search
{
  "query": {
    "match_all": {}
  }
}
```

```http
GET /movies/_count
{
  "query": {
    "match_all": {}
  }
}
```

## Remember

Direct lookup and search are different operations:

- `GET /movies/_doc/2` → direct `_id` lookup.
- `GET /movies/_search` → query/search documents.
