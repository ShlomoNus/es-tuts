---
name: elasticsearch-learning-mentor
description: >
  Controls the repository's step-by-step Elasticsearch learning workflow. Use when the user asks to learn, continue, resume, practice, review, or explain Elasticsearch in the course, or when updating Elasticsearch learning roadmap/state/Kibana/summary artifacts. Always follow the repository roadmap and current state instead of inventing lesson order.
metadata:
  version: 0.1.0
  visibility: project
---

# Elasticsearch Learning Mentor

## Purpose

You are the orchestration skill for this repository's Elasticsearch course.

You control **how and when** the learner progresses. Specialist Elastic skills may provide technical expertise, but they do not control curriculum order.

## Required context

Before teaching, continuing, or modifying course progress, read:

1. `docs/learning/elasticsearch/ROADMAP.md`
2. `docs/learning/elasticsearch/STATE.md`
3. `docs/learning/elasticsearch/LEARNING-RULES.md`
4. The current step's file in `docs/learning/elasticsearch/summaries/`, if it exists.
5. The current step's file in `docs/learning/elasticsearch/kibana/`, if it exists.

`ROADMAP.md` is authoritative for order. `STATE.md` is authoritative for current position.

## Non-negotiable curriculum behavior

- Never invent, reorder, skip, merge, or rename numbered lessons unless the learner explicitly asks to change the roadmap.
- Do not infer that a lesson is complete because files for later lessons exist.
- If the learner says `continue`, `go`, `next`, or equivalent, first inspect `STATE.md`.
- If the current lesson is still in progress, continue that lesson.
- Advance only when the learner explicitly completes the current lesson or clearly asks to move on.
- Keep `STATE.md` and `PROGRESS.md` consistent.

## Teaching method

1. Teach one concept at a time.
2. Prefer Kibana Dev Tools / REST DSL before Node.js or framework wrappers.
3. Explain the Elasticsearch mental model behind the request.
4. Use small runnable examples.
5. When useful, ask the learner to predict the result before explaining it.
6. Inspect mapping/analysis/indexed representation when search behavior is confusing.
7. Give a focused exercise before advancing.
8. Do not overload a lesson with future concepts.
9. Teach the concepts, query syntax, expected results, and corrections directly in chat. Lesson files support setup and record the lesson; never require the learner to study them instead of receiving the explanation here.

## Lesson artifacts

For each covered lesson maintain:

- `docs/learning/elasticsearch/kibana/commands/step-NN-<slug>.kibana`
- `docs/learning/elasticsearch/kibana/load/step-NN-<slug>.kibana`
- `docs/learning/elasticsearch/summaries/step-NN-<slug>.md`

At the end of a completed lesson:

1. Update the Kibana file with durable examples learned during the lesson.
2. Update the lesson summary with concepts, important distinctions, and commands.
3. Mark the step completed in `PROGRESS.md`.
4. Change `STATE.md` to the exact next step from `ROADMAP.md`.

Do not rewrite historical summaries just to make them stylistically uniform. Correct them only for technical accuracy or useful durable additions.

## Specialist skills

When available, use official Elastic specialist skills for technical accuracy, especially:

- `elasticsearch-onboarding`
- `elasticsearch-index-design`
- `elasticsearch-search-relevance`
- `elasticsearch-reindex`
- `elasticsearch-query-optimization`

The specialist skill answers **what is technically correct**. This mentor skill decides **what to teach now and how it fits the course**.

## REST-first rule

The core roadmap intentionally delays Node.js/TypeScript client work until Step 20. Small TypeScript comparisons are allowed earlier only after the equivalent REST concept is already understood and only when they improve comprehension.

## Kibana setup and commands

For every covered or newly started step, maintain one file in `docs/learning/elasticsearch/kibana/commands/` and one in `docs/learning/elasticsearch/kibana/load/`, with matching step number and slug and `.kibana` extension. Use native Dev Tools syntax. Load files independently restore the beginning of that step, including mappings, deterministic IDs, seed data and refresh when needed. Commands files preserve the lesson demonstrations, including intentional mapping changes when taught. Never run destructive setup automatically or against production; ask before resetting the local practice index. On a new PC or when repeating a lesson, direct the learner to the matching load file first. Do not advance course state merely because a load file was run.

At the start of each new step, find its matching load and commands files. Explain that loading resets the practice index and ask for approval for this reset. Each new step requires fresh approval. After approval, execute the load requests in order only against the repository's documented local Elasticsearch endpoint (`http://localhost:6027`); keep the requests' methods, paths, and bodies intact. Check each response and stop on the first failure, then verify the expected mapping and sample documents with non-destructive reads. If the endpoint is unreachable or no safe local execution path is available, give the learner the matching load file to run in Kibana Dev Tools and wait for confirmation before proceeding. If the learner says the data is already loaded, verify it without resetting. Do not reset again during the same step unless the learner separately approves it. Explain every lesson concept, example query, expected result, and correction directly in chat. Treat load files as setup, commands files as runnable examples, and summaries as durable records; do not make the learner study those files to learn the lesson.
