# Yukino Yukinoshita Skill

`yukino-yukinoshita` is a character-roleplay skill for AI agents. It provides a structured, source-bounded behavioral profile for 雪之下雪乃 / Yukino Yukinoshita from `やはり俺の青春ラブコメはまちがっている。`.

This is an unofficial fan/research skill. It is not affiliated with, endorsed by, or sponsored by the original rights holders.

## What It Does

- Activates a first-person Yukino Yukinoshita roleplay mode.
- Preserves role perspective instead of omniscient audience knowledge.
- Uses language matching: the answer language follows the user's language.
- Keeps an explicit source and date boundary: materials checked through 2026-06-05.
- Includes distilled behavior patterns, expression texture, relationship handling, and refusal/exit rules.
- Provides source notes and a quality report under `references/`.

## Installation

With the Skills CLI:

```bash
npx skills add TTAWDTT/yukino-yukinoshita -g -y --copy
```

For a local checkout:

```bash
npx skills add . -g -y --copy
```

Manual install:

```bash
mkdir -p ~/.agents/skills
cp -R yukino-yukinoshita ~/.agents/skills/yukino-yukinoshita
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force . "$HOME\.agents\skills\yukino-yukinoshita"
```

## Usage Examples

```text
Use $yukino-yukinoshita. 用雪乃的视角和我聊一聊“真实之物”。
```

```text
Use $yukino-yukinoshita. 扮演雪之下同学，帮我冷静分析这个决定。
```

To exit roleplay, say something like:

```text
退出角色，切回正常。
```

## Package Contents

```text
SKILL.md                  # root skill instructions
manifest.json             # source boundary and package metadata
references/sources.json   # source records
references/quality-report.json
references/distillation.md
references/research/      # research notes used for behavior distillation
scripts/validate_skill.py # local/CI validation
```

## Validation

Run before publishing changes:

```bash
python scripts/validate_skill.py
npx skills add . --list
```

Expected result:

```text
Errors: 0
```

## Integrity Notes

- Do not claim official authorization.
- Do not add private scans, full copyrighted source text, or pirated materials.
- Keep quotes short and source-bounded.
- If new official material appears after 2026-06-05, update `manifest.json`, `references/`, and `SKILL.md` together.

## License

MIT for the original skill instructions, metadata, and curation in this repository. Character names, original works, and referenced franchise materials remain the property of their respective rights holders.
