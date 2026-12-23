# Repository instructions

## Engineering baseline

- Use TypeScript and pnpm. Follow the actual project's Node version, tsconfig, package layout and scripts; the AI tooling itself targets Node 24.
- Read the nearest applicable instructions, README, package.json, existing tests and relevant ADRs before editing.
- Keep changes small, behavior-driven and reviewable. Preserve public contracts unless a change is agreed. Use strict types, explicit boundaries, validated external input, and existing conventions; do not introduce a framework or database merely because a skill mentions it.
- Run the relevant existing pnpm lint, typecheck, format-check and test scripts. If a check cannot run, report that honestly.
- Ask about unresolved requirements and tradeoffs before costly commitments. For bug fixes, reproduce, isolate, write a regression test when practical, then fix.
- Do not commit credentials, private data, or sensitive tool output. Do not fetch/run unfamiliar scripts, install new dependencies, make external mutations, push, create PRs, change Jira issues, or alter permissions unless requested/approved. Inspect bundled skill scripts before executing them. Keep human approval for destructive or irreversible steps.
- Project rules and user requirements take precedence over generic imported recommendations. Use only the skills relevant to the task. Don't invent APIs or tests.

## Agent skills

### Automatic skill selection

Automatically discover and select relevant repository-local skills based on the user's intent, technical domain, task complexity and repository context.

- The user is not required to explicitly name a skill or invoke a slash command.
- Read the relevant SKILL.md instructions before applying a skill.
- Use multiple compatible skills when a task spans multiple technical domains.
- Select only the skills and workflow stages relevant to the task.
- Do not invoke unrelated skills or introduce unnecessary ceremony.
- Reevaluate skill selection when the task changes or moves into a different engineering phase.
- If a required skill is unavailable, report the limitation and continue using the applicable repository instructions.
- Skill instructions do not grant additional permissions or override repository security and approval requirements.

### Engineering methodology

Matt Pocock is the preferred methodology for discovery, domain modeling, specifications, tickets, TDD, implementation, review and retrospectives.

Select the appropriate skills automatically according to the task:

| Task or engineering phase | Preferred skill |
|---|---|
| Uncertainty about engineering methodology | `ask-matt` |
| Ambiguous requirements or repository work | `grill-with-docs` |
| Specification and complex feature planning | `to-spec` |
| Breaking multi-session work into tickets | `to-tickets` |
| Implementation | `implement` or `implement-spec` |
| Test-driven development | `tdd` |
| Bug investigation and diagnosis | `diagnosing-bugs` |
| Code review | `code-review` |
| Pull request preparation | `pr` |
| Retrospective | `retro` |

For complex engineering work, use the relevant stages of this workflow:

Discovery → Specification → Tickets → Implementation → Review → Handoff → Retrospective

Do not execute every stage mechanically. Small tasks do not need ceremonial specifications or tickets.

### Issue tracking and domain documentation

- **Issue tracker:** Jira. See [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md).
- **Triage labels:** See [docs/agents/triage-labels.md](docs/agents/triage-labels.md).
- **Domain docs:** See [docs/agents/domain.md](docs/agents/domain.md).

### Technical specialist skills

Use the Microsoft TypeScript skills for language and toolchain problems.

Use Awesome Copilot skills and agents for supplementary specialist workflows.

When multiple skills overlap, prefer Matt Pocock's engineering methodology, the relevant technical specialist's expertise, and the project's existing standards.

Engineering methodology and technical specialist skills should complement each other rather than compete.

### Elasticsearch engineering

For Elasticsearch engineering tasks, automatically consult the relevant installed official Elastic specialist skills.

Select specialist skills according to the task, including index design, mappings, search relevance, query optimization, reindexing and other supported Elasticsearch capabilities.

Combine Elastic specialist skills with the relevant engineering methodology and TypeScript skills when appropriate.

Official Elastic skills do not grant permission to access, modify or execute commands against any Elasticsearch cluster.

### Elasticsearch learning

For Elasticsearch learning requests, automatically select `elasticsearch-learning-mentor` as the primary learning orchestrator.

The learning mentor controls:

- The authoritative roadmap and lesson order.
- Current learning state and progress.
- REST and Kibana-first teaching.
- Practical exercises.
- Per-lesson commands files.
- Standalone lesson load files.
- Per-lesson summaries.

Read the learning workspace instructions under `docs/learning/elasticsearch/` before starting or continuing a lesson.

Consult the relevant official Elastic specialist skills for technical knowledge.

Elastic's upstream skills and their CLI/MCP workflows do not override the course methodology, roadmap, REST-first approach or approval requirements.

Do not advance the learning state until the learner confirms completion of the current lesson.

## AI configuration

The canonical customizations live under `.ai/`.

`AGENTS.md` is cross-agent guidance. `CLAUDE.md` imports it.

Provider-specific managed files under `.github/` and `.claude/` are generated compatibility views. Do not edit generated views independently.

Add or modify canonical resources under `.ai/` and use the repository's existing synchronization, review, apply and validation workflows.

See [docs/ai/maintenance.md](docs/ai/maintenance.md).

After significant changes to architecture, resources, commands, integrations, security, or validation, update [docs/ai/CHAT-CONTEXT.md](docs/ai/CHAT-CONTEXT.md) with the current status, revision, date, verification results, and limitations; exclude secrets.