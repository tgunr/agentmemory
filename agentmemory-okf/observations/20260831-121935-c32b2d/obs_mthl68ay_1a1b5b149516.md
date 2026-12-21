---
type: CommandRun
title: AgentMemory CLI and markdown indexing inspection
description: Inspected agentmemory command behavior and markdown ingestion script
resource: agentmemory://observation/obs_mthl68ay_1a1b5b149516
tags: ["AgentMemory API", "semantic memory search", "session_id scoping", "idempotent upsert", "content hashing", "markdown frontmatter", "CLI", "commandrun"]
timestamp: 2026-08-31T18:43:05.477660+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

Inspected the AgentMemory CLI and markdown ingestion scripts to understand search behavior and duplicate prevention. The key design is strict session_id lookup plus content-hash-based idempotent indexing.

## Facts
- am.py provides search and recall subcommands plus helpers for grep, remember, and status; search and remember POST to /agentmemory/search and /agentmemory/remember, while status GETs /agentmemory/livez.
- cmd_grep looks for the exact session_id token recorded in conversation facts; AgentMemory semantic search is scoped to that session_id field and intentionally does not fall back to fuzzy bare-id search.
- Secret handling checks AGENTMEMORY_SECRET or ~/.agentmemory/.env; okf_to_agentmemory.py exits with an error when no secret is found.
- okf_to_agentmemory.py CLI options include --url, --secret, --state, --limit where 0 means all documents, --dry-run, and --sleep with a default of 0.15 seconds between writes.
- It indexes sorted .md files in the bundle except index.md, parses frontmatter, skips documents with empty bodies, and builds memory payloads via build_memory.
- Idempotency uses a JSON state file mapping filename to MD5 of payload content; unchanged files are skipped and new_state is written so repeated or nightly runs do not duplicate AgentMemory memories.
- Content hashing is used instead of mtime because the consolidator rewrites the bundle on every run, which would otherwise cause drift and duplicate memories.

## Concepts
- AgentMemory API
- semantic memory search
- session_id scoping
- idempotent upsert
- content hashing
- markdown frontmatter
- CLI

## Files
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 4 · Confidence: 1_
