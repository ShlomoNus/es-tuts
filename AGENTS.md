# Repository instructions

## Chat formatting

When replying in Hebrew, put English words or phrases on separate lines and resume Hebrew on a new line. Preserve code syntax.

## Engineering baseline

- Use TypeScript and pnpm. Follow the actual project's Node version, tsconfig, package layout and scripts; the AI tooling itself targets Node 24.
- Read the nearest applicable instructions, README, package.json, existing tests and relevant ADRs before editing.
- Keep changes small, behavior-driven and reviewable. Preserve public contracts unless a change is agreed. Use strict types, explicit boundaries, validated external input and existing conventions.
- Run the relevant existing pnpm lint, typecheck, format-check and test scripts. Report unavailable or failed checks.
- Ask about unresolved requirements and tradeoffs before costly commitments. For bug fixes, reproduce, isolate, write a regression test when practical, then fix.
- Do not commit credentials, private data or sensitive tool output. Do not fetch/run unfamiliar scripts, install dependencies, make external mutations, push, create PRs, change Jira issues or alter permissions unless requested/approved.
- Inspect bundled skill scripts before executing them. Keep human approval for destructive or irreversible steps.
- Project rules and user requirements take precedence over generic imported recommendations. Do not invent APIs or tests.

## Agent skills

Automatically discover and use relevant repository-local skills based on the user's intent, technical domain and task complexity. Explicit skill invocation is optional.

Read the relevant SKILL.md before applying a skill. Combine compatible skills when appropriate, reevaluate skill selection as the task evolves, and avoid unnecessary workflows for small tasks.

### Engineering methodology

Matt Pocock is the preferred methodology for discovery, domain modeling, specifications, tickets, TDD, implementation, review and retrospectives.

- `ask-matt` — methodology guidance.
- `grill-with-docs` — ambiguous requirements and repository work.
- `to-spec` and `to-tickets` — complex or multi-session work.
- `implement`, `implement-spec` and `tdd` — implementation.
- `diagnosing-bugs` — bug investigation.
- `code-review` and `pr` — review and handoff.
- `retro` — retrospectives.

Select only the relevant workflow stages. Small tasks do not require ceremonial specifications.

- **Issue tracker:** Jira. See [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md).
- **Triage labels:** See [docs/agents/triage-labels.md](docs/agents/triage-labels.md).
- **Domain docs:** See [docs/agents/domain.md](docs/agents/domain.md).

### Technical specialists

Use Microsoft TypeScript skills for language and toolchain problems, Awesome Copilot for supplementary specialist workflows, and official Elastic skills for Elasticsearch engineering.

Combine technical expertise with Matt Pocock's methodology and existing project standards. Do not introduce technologies merely because a skill mentions them.

### Elasticsearch learning

For Elasticsearch learning requests, automatically use `elasticsearch-learning-mentor` as the primary orchestrator.

Follow the authoritative roadmap, state and learning rules under `docs/learning/elasticsearch/`.

Use relevant official Elastic skills for technical knowledge. Their CLI/MCP workflows do not override the course's REST/Kibana-first methodology.

Preserve lesson artifacts and personal progress. Advance the learning state only after learner confirmation.

Skill instructions do not grant permission to access or modify Elasticsearch clusters.

## AI configuration

The canonical customizations live under `.ai/`. AGENTS.md provides cross-agent guidance and CLAUDE.md imports it.

Provider-specific managed files under `.github/` and `.claude/` are generated compatibility views. Do not edit them independently.

Use the existing catalog, locks, synchronization, review, apply and validation workflows. Do not introduce parallel installation mechanisms or duplicate skills.

When modifying canonical AI resources, automatically run the relevant synchronization workflow, present staged changes for review, apply them after approval, and run verification and tests. Do not leave generated provider views out of sync. Do not require the user to run maintenance commands manually when the agent can execute them. Skip synchronization for changes that do not affect managed AI resources.

See [docs/ai/maintenance.md](docs/ai/maintenance.md).

After significant changes to architecture, resources, commands, integrations, security or validation, update [docs/ai/CHAT-CONTEXT.md](docs/ai/CHAT-CONTEXT.md) with the current status, revision, date, verification results and limitations. Exclude secrets.