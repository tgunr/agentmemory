---
type: file_edit
title: Patched basic-memory skill with WatchService timing fact
description: Updated SKILL.md in the basic-memory skill to clarify safe Obsidian backfill and index cleanup.
resource: agentmemory://observation/obs_mtg38sr7_edb7be5d8208
tags: ["basic-memory MCP", "Obsidian vault indexing", "WatchService mtime detection", "index pollution", "static Obsidian backfill", "scripts/clean_bm_index.py", "scripts/graph_extract.py --derived", "force-graph renderer", "file_edit"]
timestamp: 2026-08-30T17:33:26.033160+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

A skill patch added an operational timing fact to the basic-memory documentation. It resolves the safe-path tension by explaining that mtime-based re-sync makes a static Obsidian backfill viable if the index is cleaned once and files are left untouched, with re-cleaning needed after later writes.

## Facts
- skill_manage patched the basic-memory skill's SKILL.md with one replacement, adding a Key timing fact section.
- The basic-memory WatchService re-syncs a note only when its mtime changes and does not periodically re-scan the whole vault.
- Recommended static Obsidian backfill: backfill files, run scripts/clean_bm_index.py once to clean the index to 8, then leave files untouched; the index stayed at 8 for 30s with the watcher live.
- Index pollution returns only on the next vault write, so re-clean after later edits; a polluted index is harmless to Obsidian because it reads files rather than the DB and is reversible from the script's backup.
- Existing guidance retained: stop basic-memory mcp processes or mcp_stdio_watchdog.py before editing files while the watcher runs, or visualize without editing using scripts/graph_extract.py --derived with a force-graph renderer; never edit files and leave the watcher running expecting a clean index.

## Concepts
- basic-memory MCP
- Obsidian vault indexing
- WatchService mtime detection
- index pollution
- static Obsidian backfill
- scripts/clean_bm_index.py
- scripts/graph_extract.py --derived
- force-graph renderer

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
