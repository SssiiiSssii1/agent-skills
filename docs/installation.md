# Installation

These skills use the portable `SKILL.md` directory format:

```text
<skill-id>/
├── SKILL.md          # required - instructions + frontmatter
├── references/       # optional - supporting docs the skill points at
├── scripts/          # optional - helper scripts
└── assets/           # optional - templates and other files
```

A skill's ID is its directory name (e.g. `skills/test-driven-development/` → ID
`test-driven-development`). Copy the whole folder - supporting files are referenced
relative to `SKILL.md`.

## OpenCode

OpenCode discovers skills automatically from these locations:

| Scope | Path |
| ----- | ---- |
| Global | `~/.config/opencode/skills/` |
| Project | `.opencode/skills/` |
| Compatibility (global) | `~/.claude/skills/`, `~/.agents/skills/` |
| Compatibility (project) | `.claude/skills/`, `.agents/skills/` |

Grouping directories are fine: `~/.config/opencode/skills/anything/<skill-id>/SKILL.md`
works as long as the file is named exactly `SKILL.md`.

### Install everything

```bash
git clone https://github.com/SssiiiSssii1/agent-skills.git
mkdir -p ~/.config/opencode/skills
cp -r agent-skills/skills/* ~/.config/opencode/skills/
```

### Install a single skill

```bash
cp -r agent-skills/skills/systematic-debugging ~/.config/opencode/skills/
```

### Project-local install

```bash
mkdir -p .opencode/skills
cp -r /path/to/agent-skills/skills/* .opencode/skills/
```

Project skills override global ones with the same ID.

### Verify

Start OpenCode and check that the skill is advertised (or ask the agent to list its
skills). You can load one explicitly by mentioning `@skill-id` in a prompt.

## Claude Code

```bash
# global
mkdir -p ~/.claude/skills
cp -r agent-skills/skills/* ~/.claude/skills/

# or project-local
mkdir -p .claude/skills
cp -r /path/to/agent-skills/skills/* .claude/skills/
```

Invoke with `/` in the prompt, or just describe the task - Claude advertises skills by
their `description`.

## Other agents (Codex, Cursor, generic)

Anything that understands the `SKILL.md` convention can consume these. Copy the folders
into whatever directory your agent scans (for the cross-agent convention, that is
usually `~/.agents/skills/` or `.agents/skills/`):

```bash
mkdir -p ~/.agents/skills
cp -r agent-skills/skills/* ~/.agents/skills/
```

If your agent doesn't support skills yet, you can still paste a `SKILL.md` into the
conversation as context - the content is plain Markdown instructions.

## Updating

```bash
cd agent-skills
git pull
cp -r skills/* ~/.config/opencode/skills/
```

## Troubleshooting

- **Skill not advertised:** check the file is named exactly `SKILL.md` and has a
  `description` in its frontmatter.
- **Wrong skill loads:** IDs are case-sensitive and derived from directory names - a
  duplicate ID elsewhere in a higher-precedence source wins.
- **Supporting files not found:** keep the skill's internal folder structure intact;
  paths in `SKILL.md` are relative to the skill directory.
