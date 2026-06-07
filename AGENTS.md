# AGENTS.md

This repository is a single AI-agent skill package.

## Project Shape

```text
SKILL.md                  # root skill instructions
manifest.json             # metadata and source boundary
references/               # source records, research notes, quality report
scripts/validate_skill.py # package validator
```

There is no application runtime or build system.

## Skill Identity

- Skill name: `yukino-yukinoshita`
- Install command: `npx skills add TTAWDTT/yukino-yukinoshita`
- Invocation form: `Use $yukino-yukinoshita ...`

## Rules

- Preserve the non-official disclaimer.
- Preserve role perspective and exit behavior.
- Do not add pirated source text, private scans, or full copyrighted passages.
- Keep source-date boundaries synchronized between `SKILL.md`, `manifest.json`, and `references/`.
- Run `python scripts/validate_skill.py` before committing.
