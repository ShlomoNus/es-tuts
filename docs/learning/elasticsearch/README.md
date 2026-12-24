# Elasticsearch Learning Workspace

This directory is the source of truth for the Elasticsearch course.

## Local Elasticsearch and Kibana

Install Docker with Compose and allocate at least 4 GB of memory to Docker Desktop. The first run downloads images from Elastic's registry. From the repository root, start the single-node learning stack:

```bash
docker compose up -d
```

- Elasticsearch: <http://localhost:6027>
- Kibana Dev Tools: <http://localhost:6028>

Kibana starts after Elasticsearch is healthy and may take a few more minutes to become available. Elasticsearch data is stored in a named Docker volume and persists when the containers are stopped. Stop the stack with `docker compose down`; do not add `-v` unless you intend to delete the stored data.

This stack disables authentication and TLS for local learning. Both published ports bind to localhost only, but containers on the same Docker network can also reach the services. Do not use this configuration for production or expose it to untrusted networks.

## Files

- `ROADMAP.md` — fixed lesson order. Do not let an AI assistant invent or reorder lessons.
- `STATE.md` — current lesson and next lesson.
- `PROGRESS.md` — quick human-readable progress overview.
- `LEARNING-RULES.md` — teaching and completion rules.
- `ELASTIC-SKILLS.md` — recommended official Elastic skills and when to add them.
- `kibana/` — two native Kibana Dev Tools files per lesson: commands and load.
- `summaries/` — durable records of covered concepts; the learner does not need to study them because lessons are taught in chat.

## Learning loop

For every lesson:

1. Read the lesson goal from `ROADMAP.md`.
2. Use the matching load, commands and summary files to prepare and record the lesson; teach every concept here in chat, one at a time. The learner does not need to study those files.
3. Before a new step's load file resets the practice index, get the learner's approval. After approval, run it against the documented local Elasticsearch endpoint (`http://localhost:6027`) and verify its responses. If safe local access is unavailable, have the learner run it in Kibana Dev Tools and confirm completion.
4. Use Kibana/REST DSL first and ask the learner to predict important results before revealing them.
5. Demonstrate and discuss the commands one at a time, then give a focused exercise.
6. Update that lesson's Kibana file if new useful examples were added.
7. Update that lesson's summary.
8. Mark the step complete in `STATE.md` and `PROGRESS.md` only when the learner completes it.
9. Continue only to the exact next lesson in `ROADMAP.md`.

Node.js/TypeScript is deliberately later in the course. The REST DSL must be understood first.

## Kibana setup and commands

For every covered or newly started step, maintain one file in `docs/learning/elasticsearch/kibana/commands/` and one in `docs/learning/elasticsearch/kibana/load/`, with matching step number and slug and `.kibana` extension. Use native Dev Tools syntax. Load files independently restore the beginning of that step, including mappings, deterministic IDs, seed data and refresh when needed. Commands files preserve the lesson demonstrations, including intentional mapping changes when taught. Get explicit approval before each reset, execute only against the documented local practice endpoint, and verify the result. If the local endpoint is unavailable, have the learner run the matching load file in Kibana Dev Tools. Do not advance course state merely because a load file was run.
