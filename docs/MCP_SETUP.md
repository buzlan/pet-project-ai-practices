# MCP setup (Practice 2)

Manual expectation: connect a **small set of high-value tools** so you can retrieve work context **without leaving the IDE**. Prefer official MCP servers; use **read-only** access unless there is an approved need.

## What was done on this pet project

This repo has no corporate Jira/Linear. Two practical options that match the manual’s “find work / open item / discussion” pattern:

### Option A — GitHub (recommended for a pet repo)

1. Cursor → **Settings** → **Tools & MCP** → **New MCP Server** (or add from marketplace if GitHub appears there).
2. Use GitHub’s **remote MCP** flow (OAuth where offered).
3. Verify in chat: ask the agent to **list issues** or **summarize issue #N** for this repository.

Capabilities aligned with the manual:

| Capability | GitHub MCP (typical) |
|------------|----------------------|
| Search/list work | List/search issues |
| Open one item | Get issue details |
| Discussion | Read issue comments |

### Option B — Your real tracker

If your company uses **Jira**, **Linear**, or **Asana**, add the **official** MCP server from the manual and authenticate per org policy.

## Acceptance check (Practice 2)

You can retrieve **task/issue title, description, and comments** from the IDE via MCP **without copying links into the prompt manually every time**.

## Security note

Do not enable MCP servers or tokens that violate client or employer policy. Pet projects still benefit from OAuth + minimal scopes.
