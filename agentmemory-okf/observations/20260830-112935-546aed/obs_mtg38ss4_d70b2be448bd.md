---
type: file_edit
title: Patched basic-memory SKILL.md with Obsidian link guidance
description: skill_manage action=patch on skill 'basic-memory'
resource: agentmemory://observation/obs_mtg38ss4_d70b2be448bd
tags: ["Obsidian wikilinks", "graph.json", "basic-memory skill", "SKILL.md patching", "file_edit"]
timestamp: 2026-08-30T17:33:26.064993+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

Inserted two caution sections into basic-memory's SKILL.md before the Git safety section, clarifying that graph.json is not link data and specifying correct Obsidian wikilink formatting and verification. This prevents incorrect introspection of graph.json and ensures backfilled wikilinks use valid path-based references.

## Facts
- Patched SKILL.md in skill 'basic-memory' with 1 replacement
- Added warning that basic-memory/.obsidian/graph.json is only graph-view settings, not on-disk link data
- Obsidian computes graph in-memory from [[wikilinks]]; verify backfill by resolving [[target]] against os.path.exists(vault/target + '.md'), expecting 0 broken
- Obsidian resolves [[vault-relative/path/no-extension|Label]] with path without .md extension; bare note names only resolve at vault root
- scripts/backfill_wikilinks.py emits path-based links and verifies targets exist
- Skip basic-memory's own bare to_name relations with NULL to_id to avoid re-duplicating prose

## Concepts
- Obsidian wikilinks
- graph.json
- basic-memory skill
- SKILL.md patching

## Files
- `basic-memory/SKILL.md`

_Importance: 5 · Confidence: 1_
