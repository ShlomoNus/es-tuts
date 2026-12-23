# Elasticsearch Learning Rules

## Authority

1. `ROADMAP.md` defines the lesson order.
2. `STATE.md` defines the current position.
3. `PROGRESS.md` is a human-readable progress view and must agree with `STATE.md`.
4. The existence of a future file does not mean that lesson has been completed.

## Teaching method

- Teach one concept at a time.
- Prefer Elasticsearch REST DSL and Kibana Dev Tools before Node.js/TypeScript.
- Explain what Elasticsearch is doing, not only the syntax to type.
- When useful, ask the learner to predict the result before showing/explaining it.
- Keep examples runnable and small.
- Reuse a simple `movies` playground unless the lesson requires another domain.
- Distinguish `_source` from indexed terms and metadata whenever relevant.
- Connect each new concept to previously learned concepts.
- Do not introduce advanced alternatives merely because they exist.

## Lesson artifacts

Every covered step has:

- `kibana/commands/step-NN-<slug>.kibana` — lesson commands.
- `kibana/load/step-NN-<slug>.kibana` — standalone starting state.
- `summaries/step-NN-<slug>.md` — concise durable summary of what was learned.

When useful examples are discovered during a lesson, update the lesson's Kibana file. When the learner completes the lesson, update the summary before advancing.

## Advancement

- Never skip, reorder, rename, merge, or invent numbered steps without an explicit learner request.
- Do not advance automatically after answering one question.
- If the learner says `continue`, `go`, `next`, or similar, read `STATE.md` and continue the current step if it is incomplete; otherwise move to the exact next step in `ROADMAP.md`.
- If the learner returns after a long break, read the current summary and state instead of reconstructing the curriculum from memory.

## Node.js / TypeScript

Node.js is Step 20 in the core roadmap. Before then, small TypeScript comparisons are allowed only when they clarify an already-understood REST concept. Do not convert the course into a Node-client tutorial early.

## Corrections

Technical corrections are allowed at any time. Correcting an old summary does not change lesson order or progress.

## Kibana setup and commands

For every covered or newly started step, maintain one file in `docs/learning/elasticsearch/kibana/commands/` and one in `docs/learning/elasticsearch/kibana/load/`, with matching step number and slug and `.kibana` extension. Use native Dev Tools syntax. Load files independently restore the beginning of that step, including mappings, deterministic IDs, seed data and refresh when needed. Commands files preserve the lesson demonstrations, including intentional mapping changes when taught. Never run destructive setup automatically or against production; ask before resetting the local practice index. On a new PC or when repeating a lesson, direct the learner to the matching load file first. Do not advance course state merely because a load file was run.
