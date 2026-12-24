# Step 8 — `bool` queries

## Status

In progress.

## Goal

Combine query clauses with `must`, `should`, `filter`, and `must_not`, and distinguish relevance scoring from filtering.

## Clauses

- `must`: every clause must match; matching clauses contribute to `_score`.
- `should`: clauses can match as alternatives or boost relevance. With only `should` clauses, at least one must match. When a `must` or `filter` is present, `should` is optional by default.
- `filter`: every clause must match, but clauses do not contribute to `_score`. Use it for structured conditions such as exact values and ranges.
- `must_not`: matching documents are excluded; the clause does not contribute to `_score`.

Use `minimum_should_match` when at least one `should` clause must match alongside `must` or `filter`.

## Example

Require a title match and a genre, constrain the year without scoring it, and exclude crime:

```http
GET /movies/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "title": "matrix"
          }
        }
      ],`
      "filter": [
        {
          "term": {
            "genre": "sci-fi"
          }
        },
        {
          "range": {
            "year": {
              "gte": 2000
            }
          }
        }
      ],
      "must_not": [
        {
          "term": {
            "genre": "crime"
          }
        }
      ]
    }
  }
}
```

In this example, only `The Matrix Reloaded` matches. The title query determines relevance; the filters and exclusion do not add to the score.
