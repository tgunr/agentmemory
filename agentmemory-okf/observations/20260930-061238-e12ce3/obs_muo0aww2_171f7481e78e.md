---
type: discovery
title: Session Librarian skill for organizing Hermes sessions
description: Retrieved skill metadata and procedure for finding, renaming, archiving, pruning session-library conversations.
resource: agentmemory://observation/obs_muo0aww2_171f7481e78e
tags: ["session library management", "session_search FTS5", "hermes sessions CLI", "safe destructive operations", "delegate_task parallel workstreams", "discovery"]
timestamp: 2026-09-30T11:12:57.599499+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 3
confidence: 1
---
# Summary

The agent retrieved the session-librarian skill, which defines conversational management of a user's Hermes session library. It emphasizes discovery through FTS5 search, explicit planning before any destructive or metadata-changing action, reversible archiving by default, and export backups before deletion.

## Facts
- Skill name is session-librarian, version 1.0.0, author Hermes Agent + Teknium, license MIT, platforms linux, macos, windows.
- Description: organize sessions by prompt with find, rename, archive, and prune; tags include Sessions, Organization, Cleanup, Library, Productivity; related skill is weekly-review-planning.
- It manages the user's session library conversationally and always shows a plan before mutating anything; inspired by Perplexity Computer's prompt-driven session management in Aug 2026.
- Discovery uses session_search(query=..., limit=5-10) with topic keywords, varying phrasing; metadata sweeps use hermes sessions list or stats via terminal, for example hermes sessions list --source telegram --limit 50.
- Session summaries use bookend_start goal, match window, and bookend_end resolution; dump a full session with session_search(session_id=...) only for deep decision detail; report each as a @session: link, one-line goal, and one-line outcome.
- Mutations require a plan table first: rename targets, archives, and deletion proposals with reasons such as duplicate of keeper, stale, or empty; wait for user go-ahead, except a single explicitly dictated rename.
- Prefer reversible archive over delete or prune; run destructive commands with --dry-run first, show output, then re-run with --yes after confirmation.
- Before deleting meaningful content, offer hermes sessions export --session-id <id> --format md as a backup.
- Commands include hermes sessions rename <session_id> <title...>, hermes sessions archive <filters>, hermes sessions delete or hermes sessions prune <filters>, and listing archived sessions with --include-archived.
- Reporting should cover renames applied, archived count and undo behavior, exports, and skipped items with reasons; archived sessions remain in the database and are listed with --include-archived.
- For parallel workstreams such as one session per ticket, do not drive live sessions; use delegate_task with one task per workstream.

## Concepts
- session library management
- session_search FTS5
- hermes sessions CLI
- safe destructive operations
- delegate_task parallel workstreams

_Importance: 3 · Confidence: 1_
