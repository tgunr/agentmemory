---
type: Search
title: AM → basic-memory distillation reference
description: Skill: okf-agentmemory-index, file: references/am-to-basic-memory.md
resource: agentmemory://observation/obs_mti6uket_5cd7dd3a9813
tags: ["AM → basic-memory distillation", "session summaries", "Obsidian vault", "REST API", "MCP daemon", "idempotency", "slug collision", "search"]
timestamp: 2026-09-01T04:49:52.849704+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

Viewed the skill reference for okf-agentmemory-index, which documents the nightly distillation of Agent Memory session summaries into the basic-memory Obsidian vault. It covers the REST API shape, data characteristics, the MCP daemon's note-rewriting pitfalls, idempotency canonicalization rules, slug-collision twin-note handling, and verification commands.

## Facts
- Stage 3 of ~/.hermes/scripts/nightly_okf_index.sh renders AM session summaries as Obsidian notes in ~/.startup/basic-memory/summary/agentmemory/
- Authoritative script: ~/.hermes/scripts/am_to_basic_memory.py (idempotent, supports --dry-run / --limit N / --force)
- Uses GET /agentmemory/sessions with Authorization: Bearer $SECRET; 1713 sessions total, ~56 with real summaries (dict shape {title, narrative, keyDecisions, concepts})
- Python guard: sm = s.get("summary"); use sm if isinstance(sm, dict) else {} — do NOT use "or {}"
- basic-memory MCP daemon normalizes notes: fixes tag indentation, adds permalink, strips underscores from am_session, resurrects deleted files
- Idempotency must canonicalize both fresh id and read-back am_session via re.sub(r"[^a-zA-Z0-9]", "", sid)
- Slug collision creates twin notes (slug file + sid file); cleanup deletes sid-named file, keeps slug version; key idempotency off frontmatter, not filenames
- Noise-title filter: Empty Session, System Hook, No Coding Activity, None

## Concepts
- AM → basic-memory distillation
- session summaries
- Obsidian vault
- REST API
- MCP daemon
- idempotency
- slug collision

## Files
- `references/am-to-basic-memory.md`

_Importance: 5 · Confidence: 1_
