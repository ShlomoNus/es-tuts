---
applyTo: "docs/learning/elasticsearch/**,.ai/skills/elasticsearch-learning-mentor/**,.github/skills/elasticsearch-learning-mentor/**,.claude/skills/elasticsearch-learning-mentor/**"
---

# Elasticsearch course rules

- Treat `docs/learning/elasticsearch/ROADMAP.md` as the authoritative lesson sequence.
- Treat `docs/learning/elasticsearch/STATE.md` as the authoritative current position.
- Do not skip, reorder, rename, merge, or invent numbered lessons unless the learner explicitly requests a roadmap change.
- Keep Kibana/REST DSL first; Node.js/TypeScript client integration belongs to the roadmap's later client step.
- Every covered lesson should maintain its matching `kibana/commands/step-NN-*.kibana`, `kibana/load/step-NN-*.kibana` and `summaries/step-NN-*.md` artifacts.
- Update progress only after the learner completes a lesson; file existence alone never means completion.

## Kibana setup and commands

For every covered or newly started step, maintain one file in `docs/learning/elasticsearch/kibana/commands/` and one in `docs/learning/elasticsearch/kibana/load/`, with matching step number and slug and `.kibana` extension. Use native Dev Tools syntax. Load files independently restore the beginning of that step, including mappings, deterministic IDs, seed data and refresh when needed. Commands files preserve the lesson demonstrations, including intentional mapping changes when taught. Never run destructive setup automatically or against production; ask before resetting the local practice index. On a new PC or when repeating a lesson, direct the learner to the matching load file first. Do not advance course state merely because a load file was run.
