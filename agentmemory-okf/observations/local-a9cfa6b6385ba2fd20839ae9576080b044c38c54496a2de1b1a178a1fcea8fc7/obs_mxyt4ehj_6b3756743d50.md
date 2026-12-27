---
type: CommandRun
title: Terminal search located Hermes kanban database and agent files
description: Sudo find command searched for temp files and listed ~/.hermes/kanban artifacts and /tmp logs
resource: agentmemory://observation/obs_mxyt4ehj_6b3756743d50
tags: ["kanban database", "hermes agent", "terminal command execution", "file system search", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T14:36:31.447167+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A privileged terminal command searched the filesystem for temporary pattern matches and inventoried Hermes kanban-related files. The search confirmed the kanban SQLite database at /home/davec/.hermes/kanban.db, its lock files, the kanban data directory, cached JSON exports, and multiple Python agent modules implementing kanban state, watchers, and CLI tooling. The command also enumerated debug and operational logs in /tmp, providing context for system troubleshooting.

## Facts
- Command ran via terminal tool with exit_code 0 and status ok, duration 2030 ms
- Kanban database found at /home/davec/.hermes/kanban.db with dispatch and init lock files
- Kanban directory structure exists at /home/davec/.hermes/kanban containing attachments, boards, logs, scratch-am-migrate-20261219, and workspaces
- Cached kanban JSON files found under /home/davec/.hermes/cache/pruned/ dated 2026-12-19
- Hermes agent kanban-related Python files located under /home/davec/.hermes/hermes-agent/ including kanban_stop.py, kanban_turn_recovery.py, gateway watchers, and hermes_cli/kanban_db_graph.py
- Multiple /tmp log and text files listed, including allzfs.txt, cc-mock-api.log, dest-check.log, mini_paths.txt, and mock-hermes.log
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- kanban database
- hermes agent
- terminal command execution
- file system search
- sudo privilege escalation

## Files
- `/home/davec/.hermes/kanban.db`
- `/home/davec/.hermes/kanban.db.dispatch.lock`
- `/home/davec/.hermes/kanban.db.init.lock`
- `/home/davec/.hermes/kanban/attachments`
- `/home/davec/.hermes/kanban/boards`
- `/home/davec/.hermes/kanban/logs`
- `/home/davec/.hermes/kanban/scratch-am-migrate-20261219`
- `/home/davec/.hermes/kanban/workspaces`
- `/home/davec/.hermes/hermes-agent/agent/kanban_stop.py`
- `/home/davec/.hermes/hermes-agent/agent/kanban_turn_recovery.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_kanban.py`
- `/home/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`
- `/home/davec/.hermes/hermes-agent/gateway/kanban_watchers_notifier.py`
- `/home/davec/.hermes/hermes-agent/gateway/kanban_watchers.py`
- `/home/davec/.hermes/hermes-agent/gateway/kanban_watchers_common.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_graph.py`
- `/tmp/allzfs.txt`
- `/tmp/cc-mock-api.log`
- `/tmp/dest-check.log`
- `/tmp/mini_paths.txt`
- `/tmp/mock-hermes.log`

_Importance: 5 · Confidence: 1_
