# Step 1 — What Elasticsearch Is

## Goal

Understand the basic purpose of Elasticsearch before learning its APIs.

## Key points

- Elasticsearch is a search and analytics engine that stores JSON documents.
- Documents are grouped into indices.
- A useful first comparison is `table ≈ index`, `row ≈ document`, `column ≈ field`, while remembering that Elasticsearch is not a relational database.
- Search behavior, mappings, analysis, relevance, and distributed execution are central Elasticsearch concepts.

## Commands introduced

```http
GET /
GET /_cluster/health
```

## Remember

Start with the mental model: **Elasticsearch stores JSON documents in indices and is optimized for searching them.**
