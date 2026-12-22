---
type: file_write
title: Wrote AM→basic-memory distillation documentation
description: skill_manage wrote references/am-to-basic-memory.md for okf-agentmemory-index
resource: agentmemory://observation/obs_mtg15tgw_22711dd5876b
tags: ["AM REST API", "basic-memory MCP daemon", "idempotency", "slug collision", "frontmatter canonicalization", "file_write"]
timestamp: 2026-08-30T16:35:07.756405+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

Documentation was written describing the AM to basic-memory nightly distillation stage, covering the AM sessions API, data characteristics, the basic-memory MCP daemon's note-normalization pitfalls, idempotency canonicalization rules, and slug-collision twin-note handling. This matters because the daemon mutates notes and can cause infinite re-writes if idempotency keys off filenames instead of frontmatter.

## Facts
- File written: references/am-to-basic-memory.md in skill okf-agentmemory-index
- Full path: /Users/davec/.hermes/skills/software-development/okf-agentmemory-index/references/am-to-basic-memory.md
- Documents nightly stage 3 pipeline: AM session summaries rendered as Obsidian notes via ~/.hermes/scripts/am_to_basic_memory.py
- AM REST API: GET /agentmemory/sessions with Bearer auth; ~1713 sessions, only ~56 with real summary dicts
- basic-memory MCP daemon rewrites notes: tag indentation, permalink addition, am_session underscore stripping, resurrects deleted files
- Idempotency requires canonicalizing IDs both sides via re.sub(r"[^a-zA-Z0-9]", "", sid) on fresh id and frontmatter am_session
- Slug collisions produce twin notes (slug file + sid file); cleanup deletes sid-named file, keeps slug version

## Concepts
- AM REST API
- basic-memory MCP daemon
- idempotency
- slug collision
- frontmatter canonicalization

## Files
- `references/am-to-basic-memory.md`

_Importance: 4 · Confidence: 1_
