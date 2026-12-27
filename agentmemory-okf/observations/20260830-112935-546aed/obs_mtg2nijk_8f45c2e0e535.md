---
type: discovery
title: basic-memory skill: markdown vault + SQLite graph pitfalls
description: Skill documentation for operating basic-memory MCP knowledge files safely
resource: agentmemory://observation/obs_mtg2nijk_8f45c2e0e535
tags: ["basic-memory MCP", "markdown knowledge vault", "SQLite index", "file-watcher re-indexing", "wikilink pollution", "graph extraction", "derived shared-tag layer", "build_context traversal", "discovery"]
timestamp: 2026-08-30T17:16:53.021171+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

The basic-memory skill documents a local markdown knowledge vault backed by a SQLite index that a file-watcher regenerates. It warns that writing wikilinks pollutes the relation table (8 to 802 in one case) and breaks build_context traversal. Recommended safe approaches are stopping the watcher temporarily or generating a derived graph view without editing files.

## Facts
- basic-memory stores knowledge as plain local markdown files plus a local SQLite index; humans and AI read/write the same .md files, with no conversion or server required.
- The vault path comes from the project path in ~/.config/basic-memory/config.json (default project main); example /Users/davec/basic-memory is a symlink to /Users/davec/.startup/basic-memory.
- Config contains projects, default_project, database_backend, database_url; the SQLite index is at database_url if set, else ~/.basic-memory/memory.db (live) or ~/.config/basic-memory/memory.db; the live copy is written by the MCP watcher and the smaller copy may hold a cleaner earlier state.
- The index is regenerated from .md files by a file-watcher; basic-memory's relation table holds only authored relations (often <10 across 100+ notes), while most connection comes from frontmatter tags, folder hierarchy, and an observation table.
- Use scripts/graph_extract.py (read-only SELECTs) to dump nodes/edges/observations to JSON, optionally with a derived shared-tag layer; see references/sqlite-schema.md; typical real vault stats are ~188 note entities, 8 real relations, and ~21 observations.
- Editing pitfall: writing [[wikilinks]] into a note makes the watcher parse them and insert them into the relation table as authored relations; backfilling ~850 wikilinks into 61 notes pushed the relation count from 8 to 802, polluting the real graph and build_context traversal.
- Safe paths for links: (1) stop the basic-memory MCP watcher (kill basic-memory mcp processes or mcp_stdio_watchdog.py), edit files, let Obsidian read them, then decide whether to keep; this is only safe if temporary; (2) visualize without editing files via scripts/graph_extract.py --derived plus a force-graph renderer; never edit files and leave the watcher running expecting a clean index.
- Recovery: first revert or remove wikilink blocks from disk so the watcher cannot re-add them, then re-poll the DB after a few seconds to confirm the count stopped climbing; original relations have a recognizable signature such as relation_type='**' to known token notes and relation_type='links_to' to memory:MEMORY_ID; back up the DB, then DELETE FROM relation WHERE NOT (keep-set).

## Concepts
- basic-memory MCP
- markdown knowledge vault
- SQLite index
- file-watcher re-indexing
- wikilink pollution
- graph extraction
- derived shared-tag layer
- build_context traversal
- Obsidian

## Files
- `~/.config/basic-memory/config.json`
- `/Users/davec/basic-memory`
- `/Users/davec/.startup/basic-memory`
- `~/.basic-memory/memory.db`
- `~/.config/basic-memory/memory.db`
- `scripts/graph_extract.py`
- `references/sqlite-schema.md`

_Importance: 6 · Confidence: 1_
