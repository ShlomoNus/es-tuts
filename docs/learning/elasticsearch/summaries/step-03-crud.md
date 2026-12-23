# Step 3 — CRUD

## Goal

Understand how documents are created, read, replaced, partially updated, and deleted.

## Key points

- `PUT /index/_doc/<id>` indexes a document with an explicit `_id`; for an existing ID it replaces the document source.
- `POST /index/_doc` lets Elasticsearch generate `_id`.
- `GET /index/_doc/<id>` reads one document directly by `_id`.
- `POST /index/_update/<id>` with `doc` performs a partial update.
- `PUT /index/_create/<id>` is create-only and conflicts if the ID already exists.
- `DELETE /index/_doc/<id>` deletes one document, not the index.

## Critical distinction

Full replacement:

```http
PUT /movies/_doc/1
{
  "year": 2015
}
```

Partial update:

```http
POST /movies/_update/1
{
  "doc": {
    "year": 2015
  }
}
```

The first can remove fields omitted from the new source; the second changes only supplied fields.
