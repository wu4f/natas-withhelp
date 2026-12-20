# natas-withhelp

Reusable solutions to the OverTheWire [natas](https://overthewire.org/wargames/natas/) web-security wargame (`http://natasN.natas.labs.overthewire.org`).

## What's here

- `.agents/skills/natas-N/` — one self-contained [Agent Skill](https://agentskills.io) per level (`natas-0` through `natas-33`). Each `SKILL.md` explains the weakness and, given natasN's current credentials, reproduces the exploit and prints natasN+1's password. Skills derive the password live; they never hardcode it.
- `PASSWORDS.md` — a table of the current login password for each level. OverTheWire rotates passwords, so re-run the skills to refresh this file.

## How the skills work across agent harnesses

These folders follow the open Agent Skills format: a directory named after the skill, a `SKILL.md` with YAML frontmatter (`name` matching the folder, plus `description`), and optional bundled files such as `natas-33/solve.py`. Compatible harnesses discover skills by scanning well-known directories, then load a skill when its description matches the task.

Project-level discovery paths:

| Harness | Discovers this repo's skills from |
| --- | --- |
| Codex | `.agents/skills/` |
| Cursor | `.agents/skills/` (also `.cursor/skills/`) |
| GitHub Copilot / VS Code | `.agents/skills/` (also `.github/skills/`) |
| Gemini CLI | `.agents/skills/` (also `.gemini/skills/`) |
| Google Antigravity | `.agents/skills/` (local and remote sessions) |
| Claude Code | `.claude/skills/` |

The canonical copies live in `.agents/skills/`. Claude Code discovers project skills from `.claude/skills/`. Copy the skill directories into `.claude/skills/` or `~/.claude/skills/` when using that harness. A single canonical tree keeps Windows clones free of Git symlink issues.

## How to use

Run a level's skill with the current natasN username and password. It recovers the next level's password. Confirm by authenticating to natasN+1 (HTTP 200). Bundled scripts are referenced with paths relative to the skill directory.

These skills target only the natas wargame hosts (`natasN.natas.labs.overthewire.org`).
