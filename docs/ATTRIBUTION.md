# Attribution

All skills in this repository come from upstream collections under the MIT license.
Content is preserved as published by the upstream authors, with the noted exceptions.

## Superpowers

- **Source:** https://github.com/obra/superpowers (skills/ directory)
- **Commit:** `22f0b463e7a5e579904dd6211a520321035526f7`
- **License:** MIT, Copyright (c) 2025 Jesse Vincent
- **Included skills:** brainstorming, finishing-a-development-branch,
  receiving-code-review, requesting-code-review, systematic-debugging,
  test-driven-development, using-git-worktrees, verification-before-completion,
  writing-plans
- **Modifications:** the upstream `superpowers:` prefix was removed from 9 cross-skill
  references so they resolve to plain skill IDs. No instructions, examples or
  supporting files were otherwise changed.

## Matt Pocock skills

- **Source:** https://github.com/mattpocock/skills
- **Commit:** `5863806dd4e15c63174bee4e7515a4256792ecfa`
- **License:** MIT, Copyright (c) 2026 Matt Pocock
- **Included skills:** codebase-design, domain-modeling, grilling, grill-with-docs, pr
- **Modifications:** none - content copied verbatim, including supporting reference
  files and `agents/openai.yaml` interface metadata.
- **Note:** `grill-with-docs` sets `disable-model-invocation: true` upstream, so agents
  may hide it from the model's advertised list while keeping it loadable by exact ID.
  Its dependencies (`grilling`, `domain-modeling`) are included.
- **Credit:** the `pr` skill's Summary section draws on Dex Horthy's `show-me` skill
  (see `skills/pr/CREDITS.md`).

## NestJS agent skills

- **Source:** https://github.com/nestjs/agent-skills
- **Package:** `@nestjs/skills` v0.1.4 (npm)
- **License:** MIT, Copyright (c) 2026-present Kamil Mysliwiec
- **Included skills:** nestjs, nestjs-auth, nestjs-data, nestjs-feature,
  nestjs-production, nestjs-testing
- **Modifications:** the installer metadata dotfile `.nestjs-skills` was removed from
  each skill directory. Skill content is unchanged.

## Excluded skills

Two skills available in the originating agent environment are **not** included:

- `opencode` - ships inside the OpenCode binary itself; not a standalone
  redistributable file.
- `report` - ships inside the OpenCode binary itself; not a standalone
  redistributable file.
