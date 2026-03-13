# The AGENTS.md Pattern

**Date:** 2026-03-13
**Tags:** agent-instructions, portability, claude-code
**Related:** [auto-note DECISIONS.md](https://github.com/kpgreene131/auto-note)

## Context

Most AI coding tools have their own instruction file — Claude Code uses `CLAUDE.md`, Cursor uses `.cursorrules`, etc. This means agent instructions are locked to a single tool. If you want to use multiple tools or switch tools, you're maintaining duplicate configs.

## Key Findings

**The pattern:** Put all universal agent rules in a shared `AGENTS.md` file, then have each tool's config file reference it.

For Claude Code, `CLAUDE.md` supports `@import` to inline another file:

```markdown
# CLAUDE.md
@import AGENTS.md

## Claude-Specific
- Tool-specific skills, slash commands, etc.
```

This separates concerns:
- **AGENTS.md** — process rules, code style, git conventions, workflow, external doc URLs. Anything any agent should follow.
- **CLAUDE.md / .cursorrules / etc.** — tool-specific features like slash commands, skills, MCP configs.

**What stays in the tool-specific file:**
- Slash commands and skills (e.g., `/kysely-docs` is Claude Code-only)
- Tool-specific syntax or features
- Anything that other tools wouldn't understand

**What goes in AGENTS.md:**
- Process rules (spec-first workflow, ADR requirements)
- Code style conventions
- Git commit conventions
- Workflow steps
- External documentation URLs (raw fetch URLs, not slash commands)

## Open Questions

- How do other tools handle file imports? Does Cursor support `@import` or equivalent?
- Can slash commands / skills be made portable, or are they fundamentally tool-specific?
- Is there an emerging community standard for `AGENTS.md`?
- What about MCP server configs — those are currently per-tool but the protocol itself is cross-tool.
