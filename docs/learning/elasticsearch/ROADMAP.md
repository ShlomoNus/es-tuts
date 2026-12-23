# Elasticsearch Learning Roadmap

This file is authoritative. Do not skip, reorder, rename, merge, or invent steps unless the learner explicitly changes the roadmap.

## Core roadmap

| Step | Lesson | Main outcome |
| ---: | --- | --- |
| 1 | What Elasticsearch is | Understand Elasticsearch as a search/analytics engine that stores JSON documents in indices. |
| 2 | Cluster, node, index, document | Understand the core hierarchy and Elasticsearch metadata such as `_id` and `_source`. |
| 3 | CRUD | Create, read, replace, partially update, create-only, and delete documents. |
| 4 | `_search` and result anatomy | Use `match_all`, basic field search, `_source`, `from`, `size`, and `_count`; understand `hits`. |
| 5 | Mapping and field types | Understand explicit/dynamic mappings, `text`, `keyword`, numeric, boolean, date, multi-fields, and arrays. |
| 6 | Analysis and analyzers | Understand tokens, tokenizer/filter pipeline, index-time vs search-time analysis, `_analyze`, and inverted-index basics. |
| 7 | `match` vs `term` | Distinguish analyzed full-text search from exact indexed-term lookup. |
| 8 | `bool` queries | Combine conditions with `must`, `should`, `filter`, and `must_not`; understand scoring vs filtering context. |
| 9 | `multi_match` and multi-field search | Search several text fields, understand `best_fields`, boosts, and field selection. |
| 10 | Structured queries | Use `range`, `exists`, IDs/exact-value queries, and choose the correct query for structured data. |
| 11 | Sorting | Sort by keyword, numeric, and date fields; understand why sorting on analyzed `text` is different. |
| 12 | Pagination and returned fields | Use `from`/`size`, understand deep-pagination limits, introduce `search_after`, and control `_source`/returned fields. |
| 13 | Scoring and relevance | Understand `_score`, BM25 at a practical level, boosts, and how query structure affects ranking. |
| 14 | Aggregations | Build metric and bucket aggregations and understand aggregation-friendly field types. |
| 15 | Bulk API | Index/update/delete many documents correctly with NDJSON and understand partial failures. |
| 16 | Object vs `nested` | Understand arrays of objects, flattening, cross-object matches, and when `nested` is required. |
| 17 | Index management | Learn settings, aliases, refresh, index lifecycle basics, and safe application-facing index changes. |
| 18 | Reindex and mapping migrations | Change incompatible mappings safely with a new index, `_reindex`, verification, and alias cutover. |
| 19 | Shards, replicas, cluster health, performance basics | Understand distribution, green/yellow/red health, shard choices, and basic query/index performance reasoning. |
| 20 | Node.js + TypeScript Elasticsearch client | Translate understood REST DSL into TypeScript client calls without hiding Elasticsearch concepts. |

## Advanced extensions after the core roadmap

These are not part of the numbered core course until explicitly promoted into it:

- ES|QL
- Ingest pipelines
- Security/authentication
- Monitoring and troubleshooting
- Production architecture
- Lucene internals
- Vector search and hybrid search

The learner may add any extension later, but Copilot must not silently insert one into Steps 1–20.
