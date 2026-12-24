# AI Engineering Base

Reusable, repository-local AI engineering configuration for **GitHub Copilot** (VS Code and CLI) and **Claude Code**, with **TypeScript + pnpm** as the initial profile.

This repository provides a reusable AI engineering configuration template and a structured Elasticsearch learning workspace. It is not an application scaffold.

## Requirements

- Git, Node.js 24+ and pnpm for the template commands.
- Current GitHub Copilot or Claude Code installation and appropriate account/license.
- Docker and Docker Compose for the Elasticsearch learning environment.
- Network access to GitHub for upstream updates and to Elastic's registry for the first Docker image pull.
- Installation from the bundled AI configuration works offline.

## What's included

- Complete published Matt Pocock skill pack (27 engineering/productivity skills; excludes upstream experimental/misc folders).
- Official Microsoft TypeScript skill pack (6 skills).
- Curated Awesome Copilot engineering resources (16 skills, 7 agents, 3 scoped instructions).
- Five selected official Elastic Elasticsearch specialist skills.
- Local Elasticsearch learning mentor, structured curriculum, progress tracking, reusable Kibana setup and commands files, and per-lesson summaries.
- Elasticsearch learning prompts and scoped learning instructions.
- Local TypeScript/pnpm instructions, Jira planner agent and two Copilot prompts that are converted to Claude commands as skills.
- Shared root `AGENTS.md`, `CLAUDE.md` import and generated provider compatibility views.
- Jira Cloud MCP endpoint configuration.
- Advisory quality checks and a shared secret scanner with opt-in Git hooks.
- Source catalog and exact revision/file-hash locks. Source licenses in `docs/ai/licenses`.
- A dependency-free TypeScript installer, reviewer, updater and mirror verifier with tests.

The installed file-based pack is the source of truth. Do not install the same packs as native plugins globally or in the repository if this would cause duplicate skills.

## Start working

Open Copilot Chat or launch Claude Code from the repository root.

Describe your task naturally. You do not need to memorize skill names or manually invoke every skill.

Examples:

- Investigate and fix this bug.
- Help me design this feature.
- Implement this Jira story.
- Review my changes.
- Improve this TypeScript implementation.
- Design an Elasticsearch index.
- Improve Elasticsearch search relevance.
- Continue my Elasticsearch course.

The agent is instructed by `AGENTS.md` to automatically discover and select relevant skills based on the task, technical domain and complexity.

### Engineering methodology

Matt Pocock's skills provide the preferred engineering methodology:

Discovery → Specification → Tickets → Implementation → Review → Handoff → Retrospective

The agent selects the relevant stages rather than executing the entire workflow mechanically.

Microsoft TypeScript, Awesome Copilot and official Elastic skills provide supplementary technical expertise.

Skills can be combined when a task spans multiple technical domains.

Explicit skill invocation and slash commands remain available where supported by the AI client.

Skill instructions do not grant permission to execute destructive commands or change external systems. Check your organization's policies and trust prompts first.

## New projects — GitHub template

1. Extract or clone this repository and open its root in VS Code/WSL.
2. If maintaining your own base repository, initialize Git, commit the files and publish to your private GitHub repository. Mark it as a template in GitHub Settings if desired.
3. Create a repository from the template.
4. Adapt `AGENTS.md` to the actual project's packages, commands and conventions. This repository does not impose a backend, frontend, database, test runner or framework.
5. Install dependencies and verify the bundled configurations:

   ```bash
   pnpm install
   pnpm ai:verify
   pnpm ai:test
   ```

6. Open Copilot Chat or launch Claude Code in the project.
7. Verify skill and agent discovery.
8. Authenticate the Jira connection only if authorized. See [Jira](docs/ai/maintenance.md#jira).
9. Review the shared engineering methodology in `AGENTS.md`.

The shared Jira, triage and domain files have been preconfigured. Adapt them before use rather than rerunning the setup skill unnecessarily.

## Existing projects — safe installer

On your machine, keep the base repository outside the existing project.

Run these commands from the **base repository**, replacing the target path with a directory that already exists:

```bash
node scripts/ai/manage.mts install --target /path/to/existing-repo
# Review existing-repo/.ai-stage/plan.json and .ai-stage/payload/
node scripts/ai/manage.mts apply --target /path/to/existing-repo
```

The installer stages all included AI assets and scripts, leaving application source, package.json, lockfiles, README and existing project-specific instruction/MCP/settings files intact.

Existing project-specific files are listed as preserved. Follow the [merge guide](docs/ai/maintenance.md#existing-repository-merge-guide).

Other conflicting files cause the plan to refuse to overwrite; resolve them manually.

Add `.ai-stage/` to your existing `.gitignore` or local Git exclusion.

A first install stages files only; nothing is activated until apply.

From the target repository:

```bash
node scripts/ai/manage.mts verify
node --test scripts/ai/manage.test.mts scripts/ai/secrets.test.mts
```

You can optionally add the template's `ai:*` scripts to your existing package.json yourself.

If you have existing customizations under `.ai/`, run sync and review/apply the new mirrors before verifying.

Existing `.claude`-only customizations are left untouched unless they collide with generated paths.

## Shared AI core

The `.ai/` directory is the canonical source of provider-neutral AI resources.

```text
.ai/
├── skills/
├── agents/
├── instructions/
└── prompts/
```

Edit or add resources in these canonical directories.

Synchronize changes using:

```bash
pnpm ai:sync
# Review the staged changes.
pnpm ai:apply
pnpm ai:verify
pnpm ai:test
```

The native GitHub Copilot and Claude Code directories contain generated compatibility views for resource discovery.

Do not edit managed copies independently.

Agent source metadata retains Copilot tool names. The adapter maps catalog-listed agents to Claude tools.

New agents require explicit tool review.

Native hooks and MCP settings remain client-specific.

The root `AGENTS.md` defines shared engineering rules and automatic skill-selection policies. `CLAUDE.md` imports these shared instructions.

## Update with review

```bash
pnpm ai:plan
# Inspect .ai-stage/plan.json, payload and proposed upstream lock.
pnpm ai:apply
pnpm ai:verify
pnpm ai:test
```

- `ai:plan` retrieves catalog upstream repositories and stages exact proposed changes.
- `ai:apply` applies the reviewed changes.
- `ai:verify` verifies the installed configuration and managed mirrors.
- `ai:test` runs the AI tooling tests.

Do not apply changes before reviewing the staged plan.

On an installed existing repository without package script aliases, use:

```bash
node scripts/ai/manage.mts plan
node scripts/ai/manage.mts apply
node scripts/ai/manage.mts verify
```

To discard a proposed plan:

```bash
node scripts/ai/manage.mts discard
```

See [maintenance documentation](docs/ai/maintenance.md) for reviewing diffs, reproducibility, safe hooks and adding technologies later.

## Elasticsearch learning workspace

The repository includes a structured, AI-assisted Elasticsearch course covering fundamentals, index design, Query DSL, search relevance and advanced topics according to the authoritative course roadmap.

The local `elasticsearch-learning-mentor` skill controls the curriculum and learning methodology.

Official Elastic specialist skills provide technical knowledge.

The official skills and local mentor are already managed through the repository's AI configuration pipeline. Learners do not need to install them separately.

### Getting started

1. Clone the repository or create your own repository from the learning template.
2. Open the repository root in VS Code or WSL.
3. Install dependencies:

   ```bash
   pnpm install
   ```

4. Verify the AI configuration:

   ```bash
   pnpm ai:verify
   pnpm ai:test
   ```

5. Start Elasticsearch and Kibana using Docker Compose. See the [learning workspace setup](docs/learning/elasticsearch/README.md#local-elasticsearch-and-kibana) for commands and safety notes.
6. Open Copilot Chat or Claude Code.
7. Ask the agent to start or continue the Elasticsearch course.

For a new learner:

```text
Start my Elasticsearch course from Step 1.
```

For an existing learner:

```text
Continue my Elasticsearch course.
```

### Local Elasticsearch and Kibana

Manage the local stack from the repository root:

```bash
pnpm run docker:start
pnpm run docker:stop
pnpm run docker:restart
```

Start runs Docker Compose in the background. Stop removes the containers and network but preserves the Elasticsearch data volume. Restart runs the stop script, then runs the start script only if stopping succeeds.

| Service | Address |
|---|---|
| Elasticsearch | http://localhost:8200 |
| Kibana | http://localhost:4009 |

Use Kibana Dev Tools for REST API and Query DSL exercises.

The course teaches Elasticsearch through REST and Kibana before introducing the corresponding Node.js implementation.

### Learning workspace structure

```text
docs/learning/elasticsearch/
├── README.md
├── ROADMAP.md
├── STATE.md
├── PROGRESS.md
├── LEARNING-RULES.md
├── ELASTIC-SKILLS.md
├── kibana/
│   ├── commands/
│   └── load/
└── summaries/
```

| Resource | Responsibility |
|---|---|
| `ROADMAP.md` | Authoritative curriculum and lesson order |
| `STATE.md` | Current personal learning position |
| `PROGRESS.md` | Personal learning progress and completed lessons |
| `LEARNING-RULES.md` | Teaching methodology and course requirements |
| `ELASTIC-SKILLS.md` | Official Elastic specialist skills and responsibilities |
| `kibana/commands/` | Commands demonstrated and practiced during each lesson |
| `kibana/load/` | Standalone setup files for each lesson |
| `summaries/` | Individual lesson summaries and explanations |

Every prepared lesson has a corresponding commands file, load file and summary.

### Learning workflow

The learning mentor follows this workflow:

1. Read the authoritative roadmap and current learning state.
2. Identify the current lesson.
3. Consult relevant official Elastic specialist skills.
4. Prepare or restore the local Elasticsearch practice environment.
5. Explain the current concept.
6. Demonstrate REST API and Query DSL commands in Kibana.
7. Provide practical exercises.
8. Maintain the lesson commands, load file and summary.
9. Update the learning state and progress only after the learner confirms completion.

The mentor must not invent, reorder or skip roadmap steps without explicit approval.

### Kibana commands and load files

The two Kibana directories have different responsibilities:

- `commands/` contains the commands used during each lesson.
- `load/` contains standalone setup commands that restore Elasticsearch to the starting state required for a particular lesson.

Each load file must be repeatable and independent of previous lessons.

This allows learners to repeat earlier lessons, restore their environment after recreating Docker containers, or continue learning on another computer.

**Warning:** Load files may delete and recreate local practice indices. Never execute them against production or shared Elasticsearch environments.

### Copilot learning prompts

| Prompt | Purpose |
|---|---|
| `/es-next-lesson` | Continue the course according to the current learning state |
| `/es-practice` | Practice the current lesson |
| `/es-explain-query` | Explain an Elasticsearch query |

Natural-language requests can also be used instead of slash commands.

The agent is instructed to select the learning mentor automatically when the user's intent is Elasticsearch learning.

### Continue learning on another computer

Learning progress is stored in repository files rather than depending on AI chat history.

Before switching computers, review, commit and push your learning changes, including `STATE.md` and `PROGRESS.md`.

On the other computer:

```bash
git pull
pnpm install
```

Start the local Elasticsearch and Kibana environment.

Restore the current lesson using its Kibana load file if necessary.

Ask the learning mentor to continue the course.

The curriculum and recorded learning progress remain consistent across computers and supported AI providers.

### Sharing the course with a team

The curriculum, skills, learning rules, Kibana files and summaries are reusable by multiple learners.

For independent learning progress, distribute the course as a GitHub template repository with `STATE.md` and `PROGRESS.md` initialized for a new learner at Step 1.

Each learner should create their own repository from the template, allowing them to commit and synchronize their personal progress without affecting other learners.

Do not commit multiple learners' personal progress to the same shared branch.

Learners do not need to repeat the official Elastic skills integration process.

### Maintaining the learning workspace

The local learning mentor is maintained under `.ai/skills/`.

Official Elastic specialist skills are managed through the existing upstream catalog and lock mechanism.

Updates to upstream Elastic skills must not automatically modify the authoritative learning roadmap or personal learning progress.

Learning documents under `docs/learning/elasticsearch/` remain independent of provider-specific generated files.

## Secret scanning

Scan changes:

```bash
pnpm security:scan
```

Scan the entire working tree:

```bash
pnpm security:scan --all
```

To opt in to blocking Git hooks, review the [security scanning guide](docs/ai/maintenance.md#secret-scanning), then run:

```bash
pnpm security:install-hooks
```

The installer refuses to overwrite existing hooks or a configured `core.hooksPath`.

The scanner is a local, pattern-based safety net, not a substitute for server-side secret protection.

The existing Copilot and Claude session hooks remain advisory.

## Maintenance and documentation

| Resource | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Shared agent instructions and automatic skill selection |
| [CLAUDE.md](CLAUDE.md) | Claude Code integration |
| [AI maintenance](docs/ai/maintenance.md) | Installation, synchronization, updates and security |
| [AI context](docs/ai/CHAT-CONTEXT.md) | Current architecture, configuration and verification status |
| [Issue tracker](docs/agents/issue-tracker.md) | Jira workflow |
| [Triage labels](docs/agents/triage-labels.md) | Issue classification |
| [Domain documentation](docs/agents/domain.md) | Domain modeling conventions |
| [Elasticsearch learning](docs/learning/elasticsearch/README.md) | Elasticsearch learning workspace |

After significant AI architecture or configuration changes, maintain `docs/ai/CHAT-CONTEXT.md` with the current status, revision, date, verification results and known limitations.