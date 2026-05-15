# Codebase map (Practice 1)

This document is the single source of truth for how this repository is organized. AI agents should read this before proposing structural changes.

## Purpose

Demonstrate a minimal Python CLI that prints a greeting. The goal is not product features but a clean, navigable layout for AI-assisted work.

## High-level layout

| Path | Role |
|------|------|
| `src/` | Application code |
| `src/main.py` | Entry point (`python -m src.main`) |
| `docs/` | Human- and agent-oriented documentation |
| `docs/CODEBASE_MAP.md` | This architecture map |
| `docs/MCP_SETUP.md` | How core tools were connected via MCP (Practice 2) |
| `.cursor/rules/project-context.mdc` | Always-on pointer to this map and MCP docs |
| `.cursor/rules/github-issues-mcp.mdc` | Prefer GitHub MCP over `gh`/curl for issues & PRs in chat |

## Entry points

- **CLI**: `python3 -m src.main` runs `main()` in `src/main.py`.

## Module relationships

```
main.py
  └── (stdlib only) — no internal package imports yet
```

Future growth (if needed): split `cli` vs `domain` packages under `src/`.

## Conventions

- Prefer small modules and explicit entry points.
- Keep agent-facing docs in `docs/`; keep code in `src/`.

## For Cursor / AI

For detailed architecture, see **`docs/CODEBASE_MAP.md`**.
