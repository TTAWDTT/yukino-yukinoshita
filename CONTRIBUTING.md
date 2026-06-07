# Contributing

Thanks for improving `yukino-yukinoshita`.

This repository is a skill package, not a traditional application. Changes should preserve role fidelity, source boundaries, and installability through the Skills CLI.

## Workflow

1. Make a focused change.
2. Run:

   ```bash
   python scripts/validate_skill.py
   npx skills add . --list
   ```

3. Update `manifest.json`, `references/`, and `SKILL.md` together when source coverage changes.
4. Open a pull request using the PR template.

## Content Rules

- Do not claim official authorization or affiliation.
- Do not add pirated source text, private scans, private datasets, or full copyrighted passages.
- Keep direct quotes short and necessary.
- Preserve the explicit source-date boundary.
- Mark uncertain inferences as uncertain.
- Keep roleplay exit behavior intact.

## Package Rules

- Root `SKILL.md` must keep `name: yukino-yukinoshita`.
- `manifest.json` must match the skill name.
- Avoid local absolute paths and machine-specific metadata.
- Keep generated caches and temporary files out of git.
