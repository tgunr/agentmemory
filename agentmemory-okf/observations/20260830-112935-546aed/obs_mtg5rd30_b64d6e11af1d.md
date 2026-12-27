---
type: Observation
title: Skill create failed: description exceeds 60-char budget
description: Attempted to create productivity skill basic-memory-obsidian-backfill with a 266-char description.
resource: agentmemory://observation/obs_mtg5rd30_b64d6e11af1d
tags: ["wikilink backfill", "Obsidian graph view", "basic-memory", "SQLite relation index", "file watcher WatchService", "idempotent sentinel blocks", "fswatch auto-cleaner", "git pathspec scoping", "observation"]
timestamp: 2026-08-30T18:43:51.417191+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

Attempted to create a productivity skill for safely backfilling Obsidian wikilinks into basic-memory's markdown notes without polluting its SQLite relation index. The create failed only because the description was 266 chars, over the 60-char system-prompt budget; the full methodology belongs in the skill body. The underlying technique of sentinel blocks, index cleaning, and an fswatch auto-cleaner is preserved here.

## Facts
- skill_manage create for productivity skill basic-memory-obsidian-backfill failed: description was 266 chars, exceeding the 60-char system-prompt budget (one sentence, trigger first, ends with a period); the skill index truncates longer descriptions to 57 chars + '...', destroying routing signal.
- The skill body covers backfilling [[wikilinks]] into basic-memory's local markdown notes so Obsidian's graph view is navigable without polluting basic-memory's SQLite relation index.
- basic-memory stores plain local .md files with YAML frontmatter plus [[wikilinks]]; only ~9 of 183 notes had authored wikilinks and the relation table held only ~8 real edges, with the rest of the graph in a vector index.
- basic-memory's WatchService re-parses [[wikilinks]] on any vault .md mtime change and inserts them as real relations; a 61-note safe backfill inflated relation count from 8 to 765. There is no config toggle, and the MCP server auto-respawns so it cannot be kept down.
- The watcher triggers on file mtime change only, not periodic re-scan, so cleaning the index to the true 8 relations and stopping file writes keeps it at 8 indefinitely.
- Safe procedure uses an idempotent sentinel block with <!-- bm-graph-links:start --> ... <!-- bm-graph-links:end --> and vault-relative paths without .md as [[vault-relative/path|Label]]; basic-memory's own bare to_name relations are left untouched.
- After backfill, clean the index back to the true 8 relations, and commit with a scoped pathspec (git add --pathspec-from-file=file) rather than git add -A, which previously swept untracked credentials/symlinks and a later git revert deleted them from disk.
- Helpers: scripts/clean_index.py deletes every relation row except the 8 originals via an exact (relation_type, to_name) allowlist and no-ops if clean; BASIC_MEMORY_DB overrides the DB path. scripts/watch_and_clean.sh <vault_real_path> [db_path] debounces fswatch events 3s and calls cleaner on every .md change as a background daemon.
- Verification: every [[target]] in a sentinel block must resolve to vault_root/target.md (848/848 in the original run), relation count must be 8, and re-applying the backfill is idempotent by stripping and rewriting its own sentinel block.
- Pitfall: grep the real path /Users/davec/.startup/basic-memory, not the symlink /Users/davec/basic-memory.

## Concepts
- wikilink backfill
- Obsidian graph view
- basic-memory
- SQLite relation index
- file watcher WatchService
- idempotent sentinel blocks
- fswatch auto-cleaner
- git pathspec scoping

## Files
- `~/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py`
- `~/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`
- `~/.basic-memory/memory.db`

_Importance: 6 · Confidence: 1_
