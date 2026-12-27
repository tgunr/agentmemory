---
type: CommandRun
title: Basic-memory watcher test: wikilink added, relation count is 9
description: Terminal command testing vault watcher indexing of a temp note with a wikilink
resource: agentmemory://observation/obs_mtg5t79s_b8e2e7afc425
tags: ["wikilink indexing", "vault watcher", "SQLite relation count", "commandrun"]
timestamp: 2026-08-30T18:45:17.196763+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A terminal command tested the basic-memory watcher by creating a temp note with a wikilink in the vault, waiting 5 seconds, then querying the SQLite database. The watcher log was empty, and the relation count settled at 9, indicating indexing activity occurred after the wikilink was added.

## Facts
- Watcher log /tmp/bm_watcher.log produced no output between markers
- Temp test note created at /Users/davec/.startup/basic-memory/_watcher_test.md containing wikilink [[config/keys/GitHub Tokens]]
- SQLite database at /Users/davec/.basic-memory/memory.db reports 9 relations after the change
- Command completed with exit code 0 and no error

## Concepts
- wikilink indexing
- vault watcher
- SQLite relation count

## Files
- `/tmp/bm_watcher.log`
- `/Users/davec/.startup/basic-memory/_watcher_test.md`
- `/Users/davec/.basic-memory/memory.db`

_Importance: 5 · Confidence: 1_
