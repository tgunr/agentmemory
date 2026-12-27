---
type: Fact
title: # Initialize session librarian

source: hermes
session_id: local-487a5a9b8a78618
description: # Initialize session librarian

source: hermes
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
resource: hermes://session/local-487a5a9b8a78618f29965e3a4117ef796714e
resource: agentmemory://memory/mem_my1crn2s_fa64f2c96f0c
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-24T09:45:12.843Z
source: agentmemory
strength: 7
---
# Content

# Initialize session librarian

source: hermes
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
resource: hermes://session/local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45

# Conversation

- **Session ID:** `local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-21T23:40:03Z
- **Ended:** 2026-12-22T07:57:03Z
- **Messages:** 456
- **CWD:** `/Users/davec`
- **Tokens:** 228602 in / 36273 out
- **Est. cost:** $0.0915

---

### 👤 User — 2026-12-21T23:42:27Z

[IMPORTANT: The user has invoked the "session-librarian" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: session-librarian
description: "Organize sessions by prompt: find, rename, archive, prune."
version: 1.0.0
author: Hermes Agent + Teknium
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Sessions, Organization, Cleanup, Library, Productivity]
    category: productivity
    related_skills: [weekly-review-planning]
---

# Session Librarian

Manage the user's session library conversationally: find past sessions about a
topic, summarize what they decided, rename them meaningfully, split work into
parallel sessions, and propose stale ones for archive or deletion — all from a
plain-language request like *"find my sessions about Q3 pricing, keep the
useful ones, and clean up the duplicates."*

Inspired by Perplexity Computer's prompt-driven session management (Aug 2026):
the agent starts, organizes, and cleans up the user's own session library, and
always shows the plan before touching anything.

## When to Use

- "What sessions do I have about X?" / "What did we decide about X?"
- "Rename these sessions to something meaningful."
- "Clean up my session library" / "archive the stale ones."
- "Fork that session into a follow-up focused on Y."
- "Split this into one session per ticket" (see Parallel workstreams below).

## The Two Surfaces

| Task | Surface |
|---|---|
| Find sessions by topic, read content, summarize decisions | `session_search` tool (FTS5 over the message store) |
| List/filter by metadata (age, source, cost, tokens, workspace) | `hermes sessions list` / `stats` via terminal |
| Rename | `hermes sessions rename <session_id> <title...>` |
| Bulk soft-hide (reversible) | `hermes sessions archive <filters>` |
| Delete (destructive) | `hermes sessions delete` / `hermes sessions prune <filters>` |
| Export before deleting anything valuable | `hermes sessions export --session-id <id> --format md` |
| Continue work in a new place | `/branch` (fork current session) or start a fresh session and cite the summary |

## Procedure

① **Discover.** Use `session_search(query=..., limit=5-10)` with topic
keywords; vary phrasing (feature name, symptom, project name). For metadata
sweeps ("sessions older than 60 days from telegram"), use
`hermes sessions list --source telegram --limit 50` instead.

② **Summarize per session.** The discovery result's `bookend_start` (goal),
match window, and `bookend_end` (resolution) usually suffice — only dump a
full session (`session_search(session_id=...)`) when the user asks for
decisions in depth. Report each as: link (`@session:` form) — one-line goal —
one-line outcome.

③ **Plan before acting (MANDATORY for anything that mutates).** Present a
plan table first: which sessions get renamed to what, which get archived,
which are proposed for deletion and why (duplicate of which keeper, stale,
empty). Wait for the user's go-ahead. Exception: a single rename the user
explicitly dictated can be done directly.

④ **Act with the safest primitive.**
- Prefer `archive` (reversible soft-hide) over `delete`/`prune`.
- Always run destructive commands with `--dry-run` first and show the output,
  then re-run with `--yes` after confirmation.
- Before deleting anything with meaningful content, offer
  `hermes sessions export --format md` as a backup.

⑤ **Report.** Renames applied, sessions archived (count + how to undo:
archived sessions remain in the DB and are listed with `--include-archived`),
anything exported, anything skipped and
