# My Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/lkv1988/my-skill)](https://www.skills.sh/lkv1988/my-skill)
[![Security audits](https://img.shields.io/badge/Security_audits-View_reports-blue.svg)](https://www.skills.sh/lkv1988/my-skill)

[简体中文](README.zh.md)

A personal collection of reusable agent skills, developed and refined through everyday work.

## Skills

| Skill | Name | Purpose |
| --- | --- | --- |
| [kirad](skills/kirad/SKILL.md) | Keep It Right, Avoid Dirty Code | Engineering guidance for design, development, testing, and problem fixing. |
| [e3](skills/e3/SKILL.md) | Explain it in 3 minutes | Explain something to a complete newcomer so they understand it within 3 minutes. |

## Structure

Each skill lives in `skills/<skill-name>/`, with `SKILL.md` as its entry point. Supporting files are added only when needed.

```text
skills/
└── <skill-name>/
    ├── SKILL.md
    ├── scripts/       # Optional automation
    ├── references/    # Optional supporting documentation
    └── assets/        # Optional templates and resources
```

Skills are kept in a flat directory structure. This README serves as the index as the collection grows.

## Using the Skills

Install skills from this collection with the [Skills CLI](https://github.com/vercel-labs/skills). Requires Node.js 22.20 or later and npm.

```bash
# Every skill in this collection
npx skills add lkv1988/my-skill

# A single skill, picked from the table above
npx skills add lkv1988/my-skill --skill <skill-name>
```

Follow the installer prompts to select your agent. Add `--global` to make the skills available across projects.

Read a skill's `SKILL.md` for its guidance and references.

## License

[MIT](LICENSE)
