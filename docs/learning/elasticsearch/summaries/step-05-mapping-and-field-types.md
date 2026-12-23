# Step 5 — Mapping and Field Types

## Goal

Understand how a mapping controls how values are interpreted and indexed.

## Key points

- Dynamic mapping can infer types, but explicit mappings give intentional control.
- `text` is designed for analyzed full-text search.
- `keyword` is designed for exact values, filters, sorting, and aggregations.
- Numeric, boolean, and date fields have dedicated types.
- A multi-field can index one source value in multiple ways, for example `title` as `text` and `title.keyword` as `keyword`.
- Elasticsearch fields can naturally contain multiple values; there is no ordinary separate `array` field type.
- Existing field types generally cannot simply be changed in place; incompatible mapping changes normally require a new index and later reindexing.
- New fields can be added to an existing mapping.

## Example multi-field

```json
"title": {
  "type": "text",
  "fields": {
    "keyword": {
      "type": "keyword"
    }
  }
}
```

## Remember

A mapping is not only validation. It determines how data is indexed and therefore how it can be searched, filtered, sorted, and aggregated.
