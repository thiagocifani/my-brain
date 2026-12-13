# my-brain

How I build software, written as skills that Claude loads when the task calls for them.

## Install

In Claude Code:

```
/plugin marketplace add thiagocifani/my-brain
/plugin install brain@my-brain
```

## Skills

| Skill | Covers |
|---|---|
| `saas-architecture` | Stack (Rails or Rust, Inertia.js, React, shadcn, Tailwind, Postgres) and clean architecture with service objects |
| `ticket-to-pr` | Linear ticket to GitHub PR: size limit, PR format, CI, data cleaner check |
| `testing` | TDD, unit, integration and browser tests |
| `simple-code` | Small methods, refactoring, code smells, lint |

## Adding knowledge

Add a folder under `brain/skills/<name>/` with a `SKILL.md`. The `description` in its frontmatter decides when Claude loads it, so state both what it covers and when to use it. Bump `version` in `brain/.claude-plugin/plugin.json` and push.
