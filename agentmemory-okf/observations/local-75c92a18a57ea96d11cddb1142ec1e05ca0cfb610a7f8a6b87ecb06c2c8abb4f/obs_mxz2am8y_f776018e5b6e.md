---
type: CommandRun
title: Inspect system prompt MCP tool references in state.db
description: Python script queried ~/.hermes/state.db to analyze latest system prompt coverage
resource: agentmemory://observation/obs_mxz2am8y_f776018e5b6e
tags: ["MCP tool references", "system prompt analysis", "SQLite state inspection", "deferred tool catalog", "tool_describe/tool_call pattern", "commandrun"]
timestamp: 2026-12-22T18:53:17.986477+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A Python heredoc script connected to ~/.hermes/state.db, extracted the most recent system prompt from system_prompts, and scanned it for MCP tool references. It found heavy coverage across five MCP servers, dominated by redmine (90 references) and agentmemory (54), plus a Deferred tool catalog section naming 13 additional tools invoked via tool_describe/tool_call. The command completed successfully and was auto-approved by a previously saved user approval.

## Facts
- Latest system prompt is 86,748 characters (~21,687 tokens)
- MCP tool references per server: agentmemory (54), docmost (11), ollama_router (6), redmine (90), zen (20)
- No router-style mcp_ prefix matches found
- Deferred tool catalog lists 13 tools: browser_vault, manage_catalog, computer_use, cronjob_manage, image_generate, kanban_schedule, desktop_project, session_search, process_manage, todo_list, text_to_speech, video_analyze, video_generate, web_search_plus
- Command ran in 1153 ms, exit code 0, no error
- Execution was auto-approved under a saved 'always' approval rule for heredoc script execution

## Concepts
- MCP tool references
- system prompt analysis
- SQLite state inspection
- deferred tool catalog
- tool_describe/tool_call pattern

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
