---
agent: 'agent'
description: 'Explain an Elasticsearch query using the current course mental model and mappings/analysis when relevant'
---

Explain the Elasticsearch query or search behavior I am currently working on.

First read the course `STATE.md` so the explanation matches my current level.

For search-query explanations, reason in this order when relevant:

1. Field mapping/type.
2. Index-time analysis/indexed representation.
3. Query type and search-time analysis.
4. Matching/filtering behavior.
5. Scoring behavior, only if relevant to the current lesson.
6. Expected results.

Do not introduce later roadmap topics unless they are necessary to answer my question; if mentioned, label them as later topics rather than teaching them now.
