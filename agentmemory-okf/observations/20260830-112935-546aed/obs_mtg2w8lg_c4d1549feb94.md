---
type: CommandRun
title: Backfill wiki-link validation found 860 unresolved links (likely false positives)
description: Post-backlink-resolution check in the basic-memory Obsidian vault
resource: agentmemory://observation/obs_mtg2w8lg_c4d1549feb94
tags: ["Obsidian wiki links", "broken link validation", "basic-memory vault", "SQLite relation count", "backfill graph links", "commandrun"]
timestamp: 2026-08-30T17:23:40.029413+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A validation script ran after the backfill to verify that graph links written into Obsidian notes resolve to real .md files. It found all 860 links unresolved, but the naive vault-root-only resolver and regex over code blocks produce many false positives. A smarter resolver is needed before treating the links as broken.

## Facts
- Script walked /Users/davec/.startup/basic-memory, skipped .obsidian directories, and scanned .md files containing the marker bm-graph-links:start.
- Parsed 860 wiki-style [[target]] links and checked resolution by joining the target with the vault root plus .md.
- Result: 0 of 860 links resolved; 860 were reported as unresolved and could appear broken in Obsidian.
- Many flagged links are likely false positives: bare targets such as GitHub Tokens exist at config/keys/GitHub Tokens.md, requiring recursive lookup rather than root-only resolution.
- Regex also captured non-links from code, e.g. memory:MEMORY_ID and shell snippets from buildbotics/link_subroutines.sh.
- SQLite check confirmed the index still has 8 relations in /Users/davec/.basic-memory/memory.db.

## Concepts
- Obsidian wiki links
- broken link validation
- basic-memory vault
- SQLite relation count
- backfill graph links

## Files
- `/Users/davec/.startup/basic-memory`
- `/Users/davec/.basic-memory/memory.db`
- `config/keys/API Keys and Tokens Index.md`
- `reference/Project Memory Retrieval Protocol.md`
- `reference/Project Memory Taxonomy Schema.md`

_Importance: 5 · Confidence: 1_
