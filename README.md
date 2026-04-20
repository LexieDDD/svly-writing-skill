# Solvely Writing Skill

This repository is the source of truth for Solvely's Claude Code UX writing skill. It stores the readable source files that define the skill so the team can review, iterate, and package updates together.

## What this project is

This project contains the Solvely Claude Code skill used for UI copy tasks such as rewriting CTAs, tightening error messages, standardizing terminology, and aligning copy with both Solvely brand voice and Material-inspired UX writing guidance.

The repository keeps source files in plain text for review and collaboration. Generated `.skill` files are build artifacts, not the main thing to review.

## Repository structure

- `SKILL.md` — skill entry file and frontmatter used by Claude Code
- `references/solvely-guidelines.md` — Solvely-specific writing rules
- `references/material-writing.md` — secondary general UX writing guidance
- `dist/` — local packaging output directory for generated `.skill` files
- `.gitignore` — excludes generated artifacts and local system files

Keep the repository root itself packageable so the official packager can run directly against it.

## Local usage

Claude Code loads local skills from `~/.claude/skills/`. To use this repository locally, sync the repo contents into `~/.claude/skills/solvely-writing/`.

Example:

```bash
mkdir -p ~/.claude/skills/solvely-writing
rsync -av --delete \
  /path/to/solvely-writing-skill/ \
  ~/.claude/skills/solvely-writing/ \
  --exclude dist --exclude .git
```

You can also copy the files manually if you prefer.

## How to invoke it

Manual slash-command usage:

```text
/solvely-writing Rewrite this CTA: Unlock more features with our premium plan
```

Natural-language usage can also auto-trigger the skill when the request clearly matches Solvely UI writing work, for example:

```text
把这个错误提示改得更像 Solvely，顺便参考 Material Design：Payment failed. Please try again later.
```

The frontmatter description in `SKILL.md` is intentionally descriptive so Claude Code can recognize when to use the skill automatically.

## Update workflow

Edit source files first:

1. Update `SKILL.md` or files under `references/`
2. Validate the repository with the official validator
3. Package the repository into a `.skill` artifact when needed
4. Sync the updated source back into `~/.claude/skills/solvely-writing/` for local use

## Validation

Use the official validator:

```bash
python /Users/yiding/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/skill-creator/scripts/quick_validate.py /Users/yiding/solvely-writing-skill
```

Note that `SKILL.md` frontmatter must remain compatible with the validator. It currently allows only these top-level keys:

- `name`
- `description`
- `license`
- `allowed-tools`
- `metadata`
- `compatibility`

## Packaging

Use the official packager to generate a release artifact:

```bash
python /Users/yiding/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/skill-creator/scripts/package_skill.py /Users/yiding/solvely-writing-skill /Users/yiding/solvely-writing-skill/dist
```

That produces:

- `dist/solvely-writing-skill.skill`

## Release convention

Treat this repository as the source repository.

- Commit and review the text source files
- Do not commit generated `.skill` files by default
- Use `.skill` files as release artifacts when sharing packaged versions

This keeps collaboration centered on readable diffs instead of zip artifacts.
