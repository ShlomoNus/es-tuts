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
- Teach the concepts, queries, expected results, and corrections directly in chat. The learner should not have to study lesson files to get the teaching.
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

For every covered or newly started step, maintain one file in `docs/learning/elasticsearch/kibana/commands/` and one in `docs/learning/elasticsearch/kibana/load/`, with matching step number and slug and `.kibana` extension. Use native Dev Tools syntax. Load files independently restore the beginning of that step, including mappings, deterministic IDs, seed data and refresh when needed. Commands files preserve the lesson demonstrations, including intentional mapping changes when taught.

At the start of each new step, identify its matching load file and explain that it resets the practice index. Get the learner's approval for that reset; approval applies only to that one reset. After approval, execute requests in order only against the documented local Elasticsearch endpoint, `http://localhost:6027`. Preserve each request's method, path and body, check every response, stop on the first failure, and verify the restored mapping and sample documents with non-destructive reads. If local Elasticsearch is unavailable or cannot be accessed safely, provide the matching load file for the learner to run in Kibana Dev Tools and wait for confirmation. If the learner says the data is already loaded, verify it without resetting. Ask for new approval before any additional reset. Teach the step in chat, one concept at a time, using its commands file for demonstrations; the files support the teaching rather than replace it.

Load files restore setup, commands files preserve runnable examples, and summaries record what was covered. They support the lesson but are not a substitute for teaching it in chat. On a new PC or when repeating a lesson, use the matching load file to restore that step's starting data. Do not advance course state merely because a load file was run.
