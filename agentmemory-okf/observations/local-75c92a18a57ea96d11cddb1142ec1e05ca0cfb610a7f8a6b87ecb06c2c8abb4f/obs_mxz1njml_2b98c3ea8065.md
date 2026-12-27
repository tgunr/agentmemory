---
type: CommandRun
title: Inspected Hermes kanban DB and per-profile configs
description: post_tool_call hook output for terminal command in ~/.hermes
resource: agentmemory://observation/obs_mxz1njml_2b98c3ea8065
tags: ["SQLite database", "kanban board", "MCP servers", "profile configuration", "heredoc script execution", "commandrun"]
timestamp: 2026-12-22T18:35:21.501533+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to list kanban boards, query the SQLite kanban database, and dump per-profile model/MCP/cron settings from ~/.hermes/profiles/*/config.yaml. The database contains 112 tasks across default, develop, and website boards. All four profiles were inspected, revealing different LLM models, MCP server lists, and cron directory counts. The command executed successfully with exit code 0 after auto-approval.

## Facts
- Listed kanban boards: default, develop, website
- SQLite DB at ~/.hermes/kanban.db has 112 tasks; tables include tasks, task_links, task_comments, task_events, task_runs, task_attachments, kanban_notify_subs
- Audited four profiles: ctc, default, free, systems
- ctc profile: model subquadratic/subq-savant-1.4 (kilocode), 19 MCP servers, 7 cron jobs
- default profile: model kilo-auto/free (kilocode), 24 MCP servers, 0 cron jobs
- free profile: model kilo-auto/free (custom:kilocode), 19 MCP servers, 7 cron jobs
- systems profile: model kilo-auto/efficient (kilo), 28 MCP servers, 17 cron jobs
- Command was flagged for heredoc script execution and auto-approved via saved 'always' approval

## Concepts
- SQLite database
- kanban board
- MCP servers
- profile configuration
- heredoc script execution

## Files
- `~/.hermes/kanban.db`
- `~/.hermes/kanban/boards/`
- `~/.hermes/profiles/ctc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/free/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
