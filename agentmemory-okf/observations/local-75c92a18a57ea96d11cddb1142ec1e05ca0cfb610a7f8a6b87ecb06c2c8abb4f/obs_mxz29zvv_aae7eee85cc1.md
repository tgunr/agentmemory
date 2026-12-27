---
type: CommandRun
title: Queried Hermes state.db system_prompts table
description: Inspected system prompt schema and content via Python/SQLite
resource: agentmemory://observation/obs_mxz29zvv_aae7eee85cc1
tags: ["SQLite database inspection", "system prompt management", "MCP servers", "agentmemory tools", "Hermes state database", "commandrun"]
timestamp: 2026-12-22T18:52:49.003293+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A Python script inspected the system_prompts table in the Hermes state database, revealing the current system prompt contains 54 agentmemory MCP tools while an older prompt version did not reference them. This confirms the evolution of available tooling in the system prompt and documents the full list of MCP servers and agentmemory capabilities currently active.

## Facts
- Command ran python3 against ~/.hermes/state.db SQLite database
- system_prompts table columns: hash, prompt
- Most recent system prompt is 86,748 characters long
- agentmemory tools section starts at index 64,496 in latest prompt
- 54 agentmemory MCP tools listed (mcp__agentmemory__* prefix)
- Second most recent prompt is 31,671 characters with no agentmemory reference (idx -1)
- MCP servers include browser_vault, manage_catalog, computer_use, cronjob_manage, image_generate, kanban_schedule, desktop_project, session_search, process_manage, todo_list, text_to_speech, video_analyze, video_generate, web_search_plus
- Exit code 0, no errors; auto-approved by saved 'always' approval rule

## Concepts
- SQLite database inspection
- system prompt management
- MCP servers
- agentmemory tools
- Hermes state database

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
