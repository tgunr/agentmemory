---
type: CommandRun
title: Queried system prompt DB to enumerate deferred tool catalog
description: Ran Python heredoc against ~/.hermes/state.db to extract deferred tool list and MCP tool groups
resource: agentmemory://observation/obs_mxz2dile_1fc4216bc241
tags: ["SQLite database query", "system prompt retrieval", "deferred tool catalog", "MCP tools", "agent memory", "hermes state.db", "commandrun"]
timestamp: 2026-12-22T18:55:33.218669+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python heredoc was executed to query ~/.hermes/state.db and extract the latest system prompt's "Deferred tool catalog" section. The output enumerated available deferred tools and grouped MCP tool providers with their tool counts, providing a capability inventory for tool_call invocation via tool_describe/tool_call.

## Facts
- Command ran in ~/.hermes against SQLite database state.db, table system_prompts
- Deferred tools listed: browser_vault, manage_catalog, computer_use, cronjob_manage, image_generate, kanban_schedule, desktop_project, session_search, process_manage, todo_list, text_to_speech, video_analyze, video_generate, web_search_plus
- Agentmemory: 54 tools via mcp__agentmemory__ prefix (create, update, audit, etc.)
- Cloudflare: 3084 tools, names not listed; discover via tool_search
- Desktop UI: 8 tools; Docmost: 11 tools; Ollama-router: 6 tools; Personal assistant: 2 tools (pa, pa_call); Redmine: 90 tools; Reminders Kanban: 2 tools; Whiteboard: 4 tools; Zen: 20 tools
- Command flagged as script execution via heredoc, auto-approved by saved 'always' approval
- Exit code 0, status ok, duration 623 ms

## Concepts
- SQLite database query
- system prompt retrieval
- deferred tool catalog
- MCP tools
- agent memory
- hermes state.db

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
