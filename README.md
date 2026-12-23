# AI Engineering Base

Reusable, repository-local AI engineering configuration for **GitHub Copilot** (VS Code and CLI) and **Claude Code**, with **TypeScript + pnpm** as the initial profile.

This repository provides a reusable AI engineering configuration template and a structured Elasticsearch learning workspace. It is not an application scaffold.

## Requirements

- Git, Node.js 24+ and pnpm for the template commands.
- Current GitHub Copilot or Claude Code installation and appropriate account/license.
- Docker and Docker Compose for the Elasticsearch learning environment.
- Network access to GitHub for upstream updates and to Elastic's registry for the first Docker image pull; installation from this bundled template works offline.

## Elasticsearch learning workspace

The repository includes a structured, AI-assisted Elasticsearch course covering Elasticsearch fundamentals, index design, Query DSL, search relevance, and more advanced topics according to the course roadmap.

The local Elasticsearch learning mentor controls the curriculum, while the official Elastic specialist skills provide technical expertise.

### Getting started

1. Clone the repository and open its root in VS Code or WSL.
2. Install dependencies:

   ```bash
   pnpm install
   ```

3. Start the local Elasticsearch and Kibana stack using Docker Compose. See the [learning workspace setup](docs/learning/elasticsearch/README.md#local-elasticsearch-and-kibana) for commands and safety notes.
4. Verify the AI configuration:

   ```bash
   pnpm ai:verify
   pnpm ai:test
   ```

5. Open Copilot Chat and enter:

   ```text
   Start my Elasticsearch course from Step 1.
   ```

   If you have already started the course, enter:

   ```text
   Continue my Elasticsearch course.
   ```

The official Elastic skills and local learning mentor are managed through the repository's existing AI configuration pipeline. Learners do not need to install the same skills separately.

### Local learning environment

| Service | Address |
|---|---|
| Elasticsearch | http://localhost:8200 |
| Kibana | http://localhost:4009 |

Use Kibana Dev Tools for the REST API and Query DSL exercises.

The course teaches Elasticsearch concepts through REST and Kibana before introducing their Node.js equivalents.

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
| `ELASTIC-SKILLS.md` | Official Elastic specialist skills and their responsibilities |
| `kibana/commands/` | Commands demonstrated and practiced during each lesson |
| `kibana/load/` | Standalone setup files that restore the starting environment for each lesson |
| `summaries/` | Individual lesson summaries and explanations |

Every lesson maintains a dedicated commands file, load file and summary.

### Learning workflow

The Elasticsearch learning mentor follows this workflow:

1. Read the authoritative roadmap and current learning state.
2. Identify the current lesson.
3. Consult the relevant official Elastic specialist skills.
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

### Continue learning on another computer

Learning progress is stored in repository files rather than depending on AI chat history.

Before switching computers, review, commit and push your learning changes, including `STATE.md` and `PROGRESS.md`.

On the other computer:

```bash
git pull
pnpm install
```

Start the local Elasticsearch and Kibana environment, restore the current lesson using its Kibana load file if necessary, and ask the learning mentor to continue the course.

The curriculum and learning progress remain consistent across computers and supported AI providers.

### Sharing the course with a team

The curriculum, skills, learning rules, Kibana files and summaries are reusable by multiple learners.

For independent learning progress, distribute the course as a GitHub template repository with `STATE.md` and `PROGRESS.md` initialized for a new learner at Step 1.

Each learner should create their own repository from the template, allowing them to commit and synchronize their personal progress without affecting other learners.

Do not commit multiple learners' personal progress to the same shared branch.

## New projects — GitHub template

1. Extract the archive and open this directory in VS Code/WSL.
2. Initialize Git, commit the files, and publish to **your** private GitHub repository. Mark it as a template in GitHub Settings if desired.
3. Create a repository from that template. Adapt `AGENTS.md` to its actual packages, commands and conventions. This repository does not impose a backend, frontend, database, test runner or framework.
4. Verify the bundled configurations:

   ```bash
   pnpm ai:verify
   pnpm ai:test
   ```

5. Open Copilot Chat or launch Claude Code in the project. Verify skill/agent discovery and authenticate the Jira connection only if authorized (see [Jira](docs/ai/maintenance.md#jira)).
6. Read the included Matt Pocock workflow in `AGENTS.md`. The shared Jira/triage/domain files have been preconfigured; adapt them before use rather than rerunning the setup skill unnecessarily.

## Existing projects — safe installer

On your machine, keep the extracted base repository outside the existing project. Run these commands from the **base repository**, replacing the target path (a directory that already exists):

```bash
node scripts/ai/manage.mts install --target /path/to/existing-repo
# Review existing-repo/.ai-stage/plan.json and .ai-stage/payload/
node scripts/ai/manage.mts apply --target /path/to/existing-repo
```

The installer stages all included AI assets and scripts, leaves application source, `package.json`, lockfiles, README and existing project-specific instruction/MCP/settings files intact. Existing project-specific files are listed as preserved; follow the [merge guide](docs/ai/maintenance.md#existing-repository-merge-guide).

Other conflicting files cause the plan to refuse to overwrite; resolve them manually. Add `.ai-stage/` to your existing `.gitignore` (or local Git exclusion). A first install stages files only; nothing is activated until apply.

From the target repo:

```bash
node scripts/ai/manage.mts verify
node --test scripts/ai/manage.test.mts scripts/ai/secrets.test.mts
```

You can optionally add the template's `ai:*` scripts to your existing `package.json` yourself.

If you have existing customizations under `.ai`, run sync and review/apply the new mirrors before verifying. Existing `.claude`-only customizations are left untouched unless they collide with generated paths.

## Update with review

```bash
pnpm ai:plan   # clone catalog upstream repositories; stage exact changes
# Inspect .ai-stage/plan.json, payload, and proposed upstream lock.
pnpm ai:apply  # explicit confirmation; don't run until reviewed
pnpm ai:verify
pnpm ai:test
```

On an installed existing repository without package script aliases, use `node scripts/ai/manage.mts plan`, `apply` and `verify`.

See [maintenance documentation](docs/ai/maintenance.md) for reviewing diffs, reproducibility, safe hooks and adding technologies later.

If you decide against the plan, run `node scripts/ai/manage.mts discard`.

Updates to upstream Elastic skills must not automatically modify the learning roadmap or personal learning progress.

## What's included

- Complete published Matt Pocock skill pack (27 engineering/productivity skills; excludes upstream experimental/misc folders).
- Official Microsoft TypeScript skill pack (6 skills).
- Curated Awesome Copilot engineering resources (16 skills, 7 agents, 3 scoped instructions).
- Five selected official Elastic Elasticsearch specialist skills.
- Local Elasticsearch learning mentor, structured curriculum, progress tracking, reusable Kibana setup and commands files, and per-lesson summaries.
- Elasticsearch learning prompts and scoped learning instructions.
- Local TypeScript/pnpm instructions, Jira planner agent and two Copilot prompts that are converted to Claude commands as skills.
- Shared root `AGENTS.md`, `CLAUDE.md` import, generated Claude compatibility views, Jira Cloud MCP endpoint configuration, advisory quality checks, and a shared secret scanner with opt-in Git hooks.
- Source catalog and exact revision/file-hash locks. Source licenses in `docs/ai/licenses`.
- A dependency-free TypeScript installer, reviewer, updater and mirror verifier with tests.

The installed file-based pack is the source of truth; do not install the same packs as native plugins globally or in the repo if this would cause duplicate skills.

## Start working

For a complex change, use `/ask-matt` or `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` (or `/implement-spec`) → `/code-review` → `/pr` → `/retro`.

Use `/tdd` and `/diagnosing-bugs` where appropriate. Small tasks can use normal chat.

For TypeScript-specific hardening or migration, use the appropriate `typescript-*` skill.

For Elasticsearch learning, use `/es-next-lesson` or ask the Elasticsearch learning mentor to continue the course.

Do not use the published skill instructions as permission to execute commands or change external systems. Check your organization's policies and trust prompts first.

## V2 shared core

Edit or add resources in:

```text
.ai/
├── skills/
├── agents/
├── instructions/
└── prompts/
```

Run:

```bash
pnpm ai:sync
# Review the staged changes.
pnpm ai:apply
pnpm ai:verify
pnpm ai:test
```

Both native client directories are generated for discovery; do not edit managed copies.

Agent source metadata retains Copilot tool names; the adapter maps catalog-listed agents to Claude tools. New agents require explicit tool review.

Native hooks and MCP settings remain client-specific.

Existing V1 installations require manual migration; do not overwrite them with this installer.

The Elasticsearch learning mentor is maintained as a canonical local skill under `.ai/skills/`. Official Elastic specialist skills are managed through the existing upstream catalog and lock mechanism.

The learning documents under `docs/learning/elasticsearch/` remain independent of provider-specific generated files.

## Secret scanning

Run:

```bash
pnpm security:scan
```

Or scan the entire working tree:

```bash
pnpm security:scan --all
```

To opt in to blocking Git hooks, review the [security scanning guide](docs/ai/maintenance.md#secret-scanning), then run:

```bash
pnpm security:install-hooks
```

The installer refuses to overwrite existing hooks or a configured `core.hooksPath`.

The scanner is a local, pattern-based safety net, not a substitute for server-side secret protection. The existing Copilot and Claude session hooks remain advisory.