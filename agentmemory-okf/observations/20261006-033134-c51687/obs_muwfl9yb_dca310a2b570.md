---
type: file_edit
title: Memory entry replaced with Hermes project DB details
description: post_tool_call hook on memory tool, action replace
resource: agentmemory://observation/obs_muwfl9yb_dca310a2b570
tags: ["memory entry replacement", "Hermes desktop projects", "sqlite database", "stale .pyc mtime", "hermes_cli/quick_command_args.py", "file_edit"]
timestamp: 2026-10-06T08:43:04.736925+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

A memory entry was replaced via the memory tool, bringing usage to 96% (3,973/4,096 chars) across 14 entries. The edit added that Hermes desktop projects are stored in ~/.hermes/projects.db (sqlite) and that the desktop_project tool lacks rename, requiring direct database edits to name and slug. The existing fact about CODE patch requiring restart due to stale .pyc mtime was preserved.

## Facts
- Memory entry replaced successfully; target memory, success true, entry_count 14
- Memory usage 96% — 3,973/4,096 chars
- New text added: Hermes desktop Projects live in ~/.hermes/projects.db (sqlite); desktop_project tool has no rename — edit name+slug in DB, verify with list
- Retained fact: CODE patch ⇒ restart needed (stale .pyc mtime proves it)
- Replaced entry referenced hermes_cli/quick_command_args.py and hermes-agent 09e6f93390

## Concepts
- memory entry replacement
- Hermes desktop projects
- sqlite database
- stale .pyc mtime
- hermes_cli/quick_command_args.py

## Files
- `~/.hermes/projects.db`
- `hermes_cli/quick_command_args.py`

_Importance: 5 · Confidence: 1_
