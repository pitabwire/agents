# skills

Canonical skill tree shared by Claude, OpenCode and other Agent Skills
harnesses. `~/.claude/skills` and `~/.config/opencode/skills` both symlink to
this repo, so a change here reaches every harness with no copies.

## Layout

- `<skill-id>/SKILL.md` - one directory per skill. The `name` frontmatter is
  the skill ID and must be unique across the tree.
- `<skill-id>/references/`, `scripts/`, `assets/` - optional supporting files,
  loaded only when the skill asks for them.
- `synced/` - installer-managed mirror (gitignored).
- `.system/` - system-managed skills, not edited by hand.

## Adding or changing a skill

1. Add or edit `skills/<skill-id>/SKILL.md`.
2. Give it valid `name` and `description` frontmatter; avoid an ID that already
   exists anywhere in the tree.
3. Verify both harnesses see it:
   `~/.config/opencode/scripts/skill-parity.sh`.
4. Commit and push; the symlinked harnesses pick it up on their next start.

## Graphify

The shared `graphify` skill is harness-neutral: its subagent step documents
the Claude Code `Agent` tool, OpenCode `@agent` mentions and generic `Task`
tools. Refresh it with `~/.config/graphify/update-graphify-skill.sh`, which
installs the upstream `agents` bundle and re-applies that dispatch section.
Do not run `graphify install --platform claude|opencode`; those overwrite the
shared copy with a single-harness variant.
