# Step 6 — Analysis and Analyzers

## Goal

Understand what Elasticsearch does to a `text` value before full-text search.

## Key points

- An analyzer turns text into tokens.
- Conceptually an analyzer can include character filters, a tokenizer, and token filters.
- The standard analyzer typically splits text into tokens and lowercases them.
- Analysis occurs at index time for `text` fields and typically at search time for full-text queries such as `match`.
- `_analyze` is an important debugging/learning API for inspecting tokens.
- A `keyword` field keeps the value as one exact term rather than applying normal full-text analysis.
- Elasticsearch full-text search relies on an inverted-index structure that maps terms to documents.

## Example

```http
POST /_analyze
{
  "analyzer": "standard",
  "text": "The Matrix Reloaded"
}
```

Conceptually:

```text
The Matrix Reloaded
        ↓
the | matrix | reloaded
```

## Remember

For text-search problems, ask: **What tokens were indexed, and what tokens did the query produce?**
