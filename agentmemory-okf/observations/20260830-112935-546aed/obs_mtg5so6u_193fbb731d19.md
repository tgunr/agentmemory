---
type: file_write
title: Created skill: basic-memory-obsidian-backfill
description: Skill for safely backfilling Obsidian wikilinks from basic-memory without polluting its SQLite index
resource: agentmemory://observation/obs_mtg5so6u_193fbb731d19
tags: ["basic-memory", "Obsidian wikilinks", "file-watcher / WatchService", "SQLite relation table", "idempotent sentinel block", "git pathspec-from-file", "fswatch auto-cleaner", "file_write"]
timestamp: 2026-08-30T18:44:52.466391+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 7
confidence: 1
---
# Summary

A new skill was created documenting the safe procedure for backfilling Obsidian wikilinks from basic-memory's relation/tag data. It captures the critical trap (basic-memory's file-watcher auto-ingests wikilinks into SQLite on mtime change), the safe path using sentinel blocks plus post-backfill index cleaning, and operational tooling (clean_index.py, watch_and_clean.sh). Several advisory lint warnings about missing metadata fields were reported.

## Facts
- Skill created at /Users/davec/.hermes/skills/productivity/basic-memory-obsidian-backfill/SKILL.md
- Category: productivity
- basic-memory runs a WatchService file-watcher that re-parses [[wikilinks]] on any .md mtime change and inserts them into SQLite relation table (~/.basic-memory/memory.db)
- A prior unsafe backfill of 61 notes inflated relation count from 8 to 765
- Watcher has no config toggle to disable; auto-starts with MCP server which Hermes auto-respawns
- Safe path: watcher only re-ingests on file mtime change, not periodic re-scan; clean index after backfill and stop touching files to stay at true 8 relations
- Backfill uses idempotent sentinel block: <!-- bm-graph-links:start --> ... [[vault-relative/path/no-.md|Label]] ... <!-- bm-graph-links:end -->
- Wikilink targets use basic-memory's entity.file_path (vault-relative, strip trailing .md); basic-memory's own real relations (bare to_name) excluded from derived block
- Index cleaner script: ~/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py; keeps only 8 original relations by exact (relation_type, to_name) allowlist
- Live auto-cleaner: scripts/watch_and_clean.sh <vault_real_path> [db_path] — debounces fswatch events 3s, calls clean_index.py on .md change
- Git commits must use scoped pathspec (--pathspec-from-file) never git add -A, due to past incident where untracked credentials/symlinks were swept and later deleted by git revert
- Must grep real path /Users/davec/.startup/basic-memory not symlink /Users/davec/basic-memory (grep treats symlink arg as file → 0 matches)
- Lint warnings: missing version, author, license, metadata.hermes tags/related_skills, and missing "## When to Use" section

## Concepts
- basic-memory
- Obsidian wikilinks
- file-watcher / WatchService
- SQLite relation table
- idempotent sentinel block
- git pathspec-from-file
- fswatch auto-cleaner

## Files
- `/Users/davec/.hermes/skills/productivity/basic-memory-obsidian-backfill/SKILL.md`

_Importance: 7 · Confidence: 1_
