---
type: CommandRun
title: Restart launchd watcher and verify end-to-end clean after change
description: Old session watcher stopped; launchd now owns watcher; test file processed successfully
resource: agentmemory://observation/obs_mtkb0rjd_a18e3d811633
tags: ["launchd service management", "basic-memory obsidian backfill watcher", "index cleanup after file change", "commandrun"]
timestamp: 2026-09-02T16:22:12.837290+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

The old session-launched watcher was replaced by the launchd-managed watcher, and an end-to-end test confirmed it detects file changes and runs the clean-index step successfully.

## Facts
- Stopped the old session-launched watcher via launchctl bootout for ai.hermes.basic-memory-obsidian-backfill.
- Bootstrapped the launchd watcher from ~/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist.
- Watcher database is /Users/davec/.basic-memory/memory.db and cleaner script is /Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py.
- Created test file /Users/davec/.startup/basic-memory/_watcher_test.md containing a wikilink to config/keys/GitHub Tokens.
- After the watcher processed the change, relation count was 8.
- Watcher log recorded "11:22:09 cleaned after change: /Users/davec/.startup/basic-memory/_watcher_test.md".
- Test file was removed after verification.

## Concepts
- launchd service management
- basic-memory obsidian backfill watcher
- index cleanup after file change

## Files
- `~/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist`
- `~/Library/Logs/basic-memory-obsidian-backfill/watch.log`
- `/Users/davec/.basic-memory/memory.db`
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py`
- `/Users/davec/.startup/basic-memory/_watcher_test.md`

_Importance: 6 · Confidence: 1_
