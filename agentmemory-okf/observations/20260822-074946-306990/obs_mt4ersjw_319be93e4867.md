---
type: CommandRun
title: basic-memory status OK; hermes tools has no "call" subcommand
description: Attempted to invoke MCP search tool via CLI after waiting for watcher
resource: agentmemory://observation/obs_mt4ersjw_319be93e4867
tags: ["basic-memory CLI", "MCP tool invocation", "file watcher sync", "hermes CLI subcommands", "argparse invalid choice error", "commandrun"]
timestamp: 2026-08-22T13:22:53.897662+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 4
confidence: 1
---
# Summary

The basic-memory CLI reports no unprocessed changes for the "main" project, suggesting the file watcher had already synced. However, the attempt to query the MCP search tool through the CLI failed because the hermes tools interface only supports list/disable/enable/post-setup, not "call", so the search for the "dual" test note never executed.

## Facts
- Command slept 3s, then ran /Users/davec/.local/bin/basic-memory status
- Status output: project "main" shows "No changes"
- Attempted: hermes tools call memory basic-memory_search_notes --args '{"query": "dual", "project": "main"}'
- CLI errored: "hermes tools: error: argument tools_action: invalid choice: 'call'"
- Valid hermes tools actions are: list, disable, enable, post-setup (plus -h/--summary flags)
- Overall exit_code reported as 0 despite the argparse error

## Concepts
- basic-memory CLI
- MCP tool invocation
- file watcher sync
- hermes CLI subcommands
- argparse invalid choice error

## Files
- `/Users/davec/.local/bin/basic-memory`

_Importance: 4 · Confidence: 1_
