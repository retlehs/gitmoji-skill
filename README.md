# gitmoji-skill

An [agent skill](https://skills.sh) that tells AI coding agents to use [Gitmoji](https://gitmoji.dev/) in commit messages and pull request titles.

## Why?

- Commit history becomes easier to scan at a glance
- PR lists communicate the type of change before opening the PR
- The skill follows the official [Gitmoji specification](https://gitmoji.dev/specification) and Gitmoji list
- Agents preserve existing repository conventions while still adding the right Gitmoji

## What it does

- Prefixes commit subjects with one appropriate Gitmoji
- Prefixes PR titles with one appropriate Gitmoji
- Uses the official format: `<gitmoji> [scope?][:?] <message>`
- Chooses from common Gitmojis for features, fixes, docs, tests, CI, dependencies, security, and breaking changes

## Install

```bash
npx skills add retlehs/gitmoji-skill
```

Supports Claude Code, Cursor, Codex, and [30+ other agents](https://github.com/vercel-labs/skills#supported-agents).
