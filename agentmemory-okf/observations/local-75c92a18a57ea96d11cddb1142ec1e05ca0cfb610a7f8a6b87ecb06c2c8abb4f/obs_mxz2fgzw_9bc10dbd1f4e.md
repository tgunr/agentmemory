---
type: CommandRun
title: Inspected Hermes tool_search prompt metadata
description: Queried the latest system_prompts row in /home/davec/.hermes/state.db
resource: agentmemory://observation/obs_mxz2fgzw_9bc10dbd1f4e
tags: ["Hermes tool_search", "on-demand tool discovery", "tool_describe and tool_call", "MCP Zen tools", "connected app connectors", "SQLite state.db system prompts", "commandrun"]
timestamp: 2026-12-22T18:57:04.460943+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

An inspection of the latest Hermes system prompt revealed the on-demand tool_search workflow and the full active tool catalog. This matters because it defines when to use search, describe, and invoke for tools, including connected app and Zen MCP tools. The command succeeded and the retrieved guidance should guide future tool selection.

## Facts
- Ran a Python sqlite3 query from /home/davec/.hermes against state.db to read the most recent system_prompts prompt and inspect the tool_search description.
- The tool_search description is 7244 characters and documents on-demand tool discovery.
- The active tool list includes one uploadAttachmentFromLocalFile tool, two reminders_kanban tools (reminders_kanban_ask and reminders_kanban_finish), four whiteboard tools (whiteboard_create, whiteboard_list, whiteboard_propose, whiteboard_read), and 20 mcp__zen__ tools including analyze, apilookup, challenge, chat, clink, codereview, consensus, debug, docgen, get_prompt, list_prompts, listmodels, planner, precommit, refactor, secaudit, testgen, thinkdeep, tracer, and version.
- The tool_search guidance says to search 3295 additional tools loaded on demand, using one keyword query per needed capability, then use tool_describe to load schemas and tool_call to invoke; tools already in the tool list need no search.
- Search results also cover connected app account tools hosted off-list and named connectors__<app>__<tool>; manage_connections checks or connects an account and installs MCP servers.
- The tool guidance states every listed tool exists and should not be treated as unavailable; go straight to tool_describe when the exact tool is seen.
- Command completed with exit code 0 and no error; it was flagged for heredoc script execution and auto-approved by a previously saved always approval.

## Concepts
- Hermes tool_search
- on-demand tool discovery
- tool_describe and tool_call
- MCP Zen tools
- connected app connectors
- SQLite state.db system prompts

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
