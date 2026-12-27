---
type: CommandRun
title: Inspected _cmd_promote implementation in hermes_cli/kanban.py
description: Searched for promote command definition and registration in Kanban CLI
resource: agentmemory://observation/obs_mxyks4wp_eb8f3de0b4ea
tags: ["Kanban CLI command implementation", "CLI dry-run pattern", "delegated child CLI mutations", "commandrun"]
timestamp: 2026-12-22T10:43:02.233653+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal grep located the _cmd_promote function and its command registration in the Hermes Kanban CLI. The implementation handles bulk task promotion with optional dry-run mode, JSON output, and delegates to kb.promote_task. The promote action is also listed among delegated child denied actions, triggering fenced-path checks for child CLI mutations.

## Facts
- Command ran: grep -n "def _cmd_promote\|\\\"promote\\\"" -A 25 hermes_cli/kanban.py | head -60
- _cmd_promote defined at line 1099 in hermes_cli/kanban.py
- _cmd_promote reads reason via _joined_words, author via _profile_author, IDs via _bulk_ids, and dry_run flag
- Calls kb.promote_task(conn, tid, actor=author, reason=reason, dry_run=dry_run) for each task ID
- Supports JSON output (single flat object for one ID, list for bulk) and human-readable "Promoted"/"Would promote" messages
- Promote command registered in dispatch map at line 1361: "\\\"promote\\\": _cmd_promote"
- _DELEGATED_CHILD_DENIED_ACTIONS includes "promote"; _is_delegated_child_cli_mutation checks fenced kanban paths for denied actions
- Exit code 0, no error; output truncated after turn_id

## Concepts
- Kanban CLI command implementation
- CLI dry-run pattern
- delegated child CLI mutations

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban.py`

_Importance: 3 · Confidence: 1_
