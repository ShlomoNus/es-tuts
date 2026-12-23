# Recommended Official Elastic Skills

The local `elasticsearch-learning-mentor` skill controls **how and when** the course is taught. Official Elastic skills provide specialist Elasticsearch knowledge.

Recommended initial upstream skills from `elastic/agent-skills`:

1. `elasticsearch-onboarding`
2. `elasticsearch-index-design`
3. `elasticsearch-search-relevance`
4. `elasticsearch-reindex`
5. `elasticsearch-query-optimization`

Add later only when needed:

- `elasticsearch-esql`
- `elasticsearch-ingest`
- `elasticsearch-cluster-health`

Do not install every available Elastic skill by default. Keep routing context focused.

## Responsibility split

```text
elasticsearch-learning-mentor
        |
        +-- controls ROADMAP / STATE / lesson flow
        +-- enforces REST-first teaching
        +-- creates/updates course artifacts
        |
        +-- delegates specialist facts when useful to:
            - elasticsearch-onboarding
            - elasticsearch-index-design
            - elasticsearch-search-relevance
            - elasticsearch-reindex
            - elasticsearch-query-optimization
```

Integrate these upstream skills through this repository's existing `.ai` catalog/sync mechanism so `.ai` remains canonical and provider adapters remain generated consistently.
