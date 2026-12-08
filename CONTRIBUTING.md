# Contributing

Thanks for helping make agent workflows reusable.

## Adding a skill

1. Create `skills/<skill-id>/SKILL.md`. The ID must be lowercase kebab-case and match
   the directory name, e.g. `skills/flaky-test-triage/SKILL.md`.
2. Start with frontmatter:

   ```markdown
   ---
   name: Flaky Test Triage
   description: Find why a test is flaky and fix the cause. Use when a test passes and fails without code changes.
   ---
   ```

   The `description` is what agents advertise - write it as *what it does + when to
   use it*.
3. Put supporting files beside `SKILL.md` (`references/`, `scripts/`, `assets/`) and
   reference them with relative paths.
4. Keep it portable:
   - No absolute machine paths, usernames, secrets or personal data.
   - Don't assume a specific agent unless the skill is agent-specific.
   - List any tools a script needs at the top of the skill.
5. Test it: install the folder into a real agent and run it on a realistic task.

## Vendoring upstream skills

- Only include content you're allowed to redistribute (MIT/Apache-2.0/BSD-style; check
  the upstream LICENSE first).
- Keep upstream content verbatim where possible; if you must adapt it, document the
  change.
- Update `docs/ATTRIBUTION.md` with source URL, commit/version, license and copyright.
- Preserve upstream `LICENSE`/`CREDITS` files inside the skill when present.

## Style

- One skill = one workflow. If a skill needs two unrelated processes, split it.
- Prefer concrete steps ("run X, expect Y") over vague advice.
- Include examples of good/bad output where it helps.

## Submitting

1. Add or edit the skill.
2. Update the README table if you added a skill.
3. Open a PR describing the problem the skill solves and how you tested it.
