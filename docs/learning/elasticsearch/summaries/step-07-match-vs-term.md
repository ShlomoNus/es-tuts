# Step 7 — `match` vs `term`

## Status

Current lesson retry is still in progress.

## Goal

Understand the difference between analyzed full-text search and exact indexed-term queries.

## `match`

- Intended mainly for full-text fields such as `text`.
- Analyzes the search input using the field's search analysis behavior.
- Useful for human-language search.
- Multi-word `match` is OR-like by default; `operator: "and"` can require all analyzed terms.

Example:

```http
GET /movies/_search
{
  "query": {
    "match": {
      "title": "matrix"
    }
  }
}
```

## `term`

- Looks for an exact indexed term.
- Does not perform normal full-text analysis on the supplied query value.
- Commonly used with `keyword`, numeric, boolean, and other exact/structured fields.

Example:

```http
GET /movies/_search
{
  "query": {
    "term": {
      "genre": "sci-fi"
    }
  }
}
```

## Why `term` on a `text` field is surprising

If `_source` contains:

```json
{
  "title": "The Matrix"
}
```

an analyzed `text` representation may contain terms such as:

```text
the
matrix
```

Therefore:

- `term` on `title` with `matrix` can match because `matrix` may be an indexed term.
- `term` on `title` with `The Matrix` normally does not match because that whole phrase is not a single indexed term.
- `term` on `title.keyword` with the exact value `The Matrix` can match because that multi-field contains an exact keyword representation.

## Core rule

```text
match → analyze query text → full-text intent
term  → exact indexed term  → exact/structured intent
```

## Critical mental model

`_source` is what was stored as source JSON. Search queries operate on indexed representations produced from the mapping and analysis process.
