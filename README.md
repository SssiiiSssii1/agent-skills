# Agent Skills

A curated collection of **22 reusable skills for AI coding agents**, in the portable
`SKILL.md` format. Drop a skill folder into your agent's skills directory and the agent
gains that workflow: test-driven development, systematic debugging, deep-module design,
NestJS expertise, and more.

Skills are plain Markdown instructions with optional supporting files (references,
scripts, templates) - no runtime, no lock-in. They work with OpenCode, Claude Code,
Codex, and any other agent that supports the `SKILL.md` convention.

## Why these skills are useful

- **They encode workflows, not trivia.** Each skill walks an agent through a proven
  process (write the failing test first, find the root cause before fixing, verify
  before claiming done) instead of hoping the model remembers it.
- **They're portable.** Plain Markdown in a folder - copy it anywhere.
- **They're focused.** The agent only loads a skill when it's relevant, so skills don't
  bloat every prompt.
- **They're battle-tested.** Sourced from well-known public skill collections
  (Superpowers, Matt Pocock's skills, the official NestJS agent skills) and used daily.

## Available skills

### Engineering workflow (Superpowers)

| Skill | What it does | Use it when |
| ----- | ------------ | ----------- |
| [`brainstorming`](skills/brainstorming/) | Interviews you to find what you actually want, then shapes the design with a visual companion | Before any creative work: a feature, a talk, a renovation |
| [`writing-plans`](skills/writing-plans/) | Turns a spec into a bite-sized, TDD-ordered implementation plan with exact files, names and tests | You have requirements for a multi-step task and are about to touch code |
| [`test-driven-development`](skills/test-driven-development/) | Red-green-refactor discipline: write the test, watch it fail, make it pass | Implementing any feature or bugfix |
| [`systematic-debugging`](skills/systematic-debugging/) | Root-cause tracing, defense in depth, condition-based waiting - never fix a symptom | Any bug, test failure or unexpected behavior |
| [`verification-before-completion`](skills/verification-before-completion/) | Forces running the verification commands and reading the output before saying "done" | About to claim work is complete or create a PR |
| [`requesting-code-review`](skills/requesting-code-review/) | Dispatches a reviewer subagent with precisely crafted context | Finishing a task or major feature |
| [`receiving-code-review`](skills/receiving-code-review/) | Technical rigor for review feedback: verify, don't perform agreement | You got review comments |
| [`using-git-worktrees`](skills/using-git-worktrees/) | Ensures work happens in an isolated workspace, native tools first, git fallback | Starting feature work that needs isolation |
| [`finishing-a-development-branch`](skills/finishing-a-development-branch/) | Verifies tests, detects the environment, presents integration options, cleans up | Implementation is done and tests pass |

### Design & thinking (Matt Pocock)

| Skill | What it does | Use it when |
| ----- | ------------ | ----------- |
| [`codebase-design`](skills/codebase-design/) | Shared vocabulary for deep modules: small interface, lots of behavior, clean seam | Designing a module's interface or finding deepening opportunities |
| [`domain-modeling`](skills/domain-modeling/) | Actively sharpens the domain model; writes GLOSSARY.md and ADRs as decisions crystallise | Discussing terminology, writing a glossary or an ADR |
| [`grilling`](skills/grilling/) | Interviews you relentlessly, one round of the design tree at a time, with recommended answers | You want to stress-test a plan or idea |
| [`grill-with-docs`](skills/grill-with-docs/) | Grilling + domain-modeling combined: interviews you and writes the docs as you go | You want docs produced from the grilling |
| [`pr`](skills/pr/) | A PR-body template that's fast to review, with a menu of visuals (trees, Mermaid, diffs) | Writing a pull request body |

### NestJS (official NestJS agent skills)

| Skill | What it does | Use it when |
| ----- | ------------ | ----------- |
| [`nestjs`](skills/nestjs/) | Framework basics: CLI project start, layout, module system, docs map, mistakes agents make | Creating or extending a NestJS app |
| [`nestjs-feature`](skills/nestjs-feature/) | Endpoints done right: modules/controllers/services, validation (Zod, class-validator), status codes, versioning, SSE | Adding or changing HTTP endpoints |
| [`nestjs-auth`](skills/nestjs-auth/) | First-party authentication/authorization: sessions, bearer tokens, API keys, `@Public()`, `@Can()` policies, timing-safe password checks | Adding auth to a NestJS app |
| [`nestjs-data`](skills/nestjs-data/) | Persistence with `@nestjs/drizzle` and `@nestjs/typeorm`: registration, injection, migrations, transactions, concurrent writes | Adding or changing a database layer |
| [`nestjs-testing`](skills/nestjs-testing/) | Unit, service and e2e tests: `Test.createTestingModule`, mocking guards, Supertest, test databases, Vitest/Jest | Writing, running or fixing tests |
| [`nestjs-production`](skills/nestjs-production/) | Production checklist: config validation, structured logs, observability, health checks, rate limiting, OpenAPI, graceful shutdown | Preparing an app for production |

### NestJS engineering judgment (original to this repository)

Distilled from Kamil Myśliwiec's documented design philosophy - see
[docs/ATTRIBUTION.md](docs/ATTRIBUTION.md) for sources and the
`[Direct]` / `[Inference]` labels kept in each skill. These two govern
*reasoning* (whether to add structure, how to migrate); the skills above
remain the source of concrete NestJS implementation guidance.

| Skill | What it does | Use it when |
| ----- | ------------ | ----------- |
| [`nestjs-architecture-decisions`](skills/nestjs-architecture-decisions/) | Decision workflow for significant NestJS choices: complexity ledger, deviation criteria, signals for when structure is justified | Adding a layer/abstraction, splitting modules, choosing scope/adapter/CQRS/microservices, or departing from a convention |
| [`nestjs-safe-evolution`](skills/nestjs-safe-evolution/) | Safe evolution of existing apps: installed-version inventory, source-to-target migration path, breaking-change analysis, incremental slices, deprecation | Upgrading NestJS/packages/tooling or changing a released contract |

## Requirements

- **An agent that supports skills** - OpenCode, Claude Code, Codex, or anything that
  reads `SKILL.md` files.
- **No runtime dependencies** for the skills themselves. Some skills reference tools you
  may already use: `git` (worktrees skill), `node`/`bash` (brainstorming's optional visual
  companion scripts), and the NestJS packages named in the NestJS skills' reference docs.

## Installation

### OpenCode (global)

```bash
git clone https://github.com/SssiiiSssii1/agent-skills.git
mkdir -p ~/.config/opencode/skills
cp -r agent-skills/skills/* ~/.config/opencode/skills/
```

### OpenCode (project-local)

```bash
mkdir -p .opencode/skills
cp -r /path/to/agent-skills/skills/* .opencode/skills/
```

### Other agents

Copy any skill folder into your agent's skills directory (e.g. `~/.claude/skills/` or
`.claude/skills/` for Claude Code, `~/.agents/skills/` for the cross-agent convention).

See [docs/installation.md](docs/installation.md) for details, per-skill installs and
verification steps.

## Usage

Once installed, the agent sees each skill's name and description and loads it when
relevant - or you invoke it explicitly:

- **OpenCode:** mention `@skill-id` in your prompt (e.g. `@test-driven-development`),
  or let the model call the skill tool.
- **Claude Code:** type `/` and pick the skill, or just describe the task.

Example prompts:

```text
@brainstorming I want a CLI that diffs two Excel files
@systematic-debugging my test suite hangs after the third integration test
@nestjs-feature add a PATCH /notes/:id endpoint with Zod validation
```

## Contributing

Add a skill in `skills/<skill-id>/SKILL.md`, keep it portable, and update
`docs/ATTRIBUTION.md` if it comes from upstream. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT - see [LICENSE](LICENSE). Individual skills keep their upstream copyright;
see [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md).
