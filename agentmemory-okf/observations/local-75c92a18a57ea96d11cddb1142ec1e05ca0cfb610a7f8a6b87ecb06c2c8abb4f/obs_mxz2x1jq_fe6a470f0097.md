---
type: discovery
title: System prompt tool descriptions diffed between versions 1669 and 1670
description: Ran Python against ~/.hermes/state.db to compare system_prompts rows
resource: agentmemory://observation/obs_mxz2x1jq_fe6a470f0097
tags: ["SQLite database diff", "system prompt versioning", "tool schema descriptions", "Hermes state management", "tool_search", "tool_describe", "tool_call", "discovery"]
timestamp: 2026-12-22T19:10:44.246749+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python script connected to ~/.hermes/state.db and diffed the system_prompts table between versions 1669 and 1670. The tool_search description now advertises 3179 instead of 3295 additional tools, while new verbose descriptions were added for individual tools. Total tools payload shrank from 86684 to 81074 bytes despite added per-tool descriptions.

## Facts
- Compared rowid 1669 (old, 86748 bytes) vs rowid 1670 (new, 81138 bytes) in SQLite table system_prompts
- tool_search description changed from 'Search 3295 additional tools' to 'Search 3179 additional tools' (116 fewer)
- tool_describe (496 chars) and tool_call (713 chars) unchanged between versions
- New version added detailed per-tool descriptions for 14 tools: browser_vault, manage_catalog, computer_use, cronjob_manage, image_generate, kanban_schedule, desktop_project, session_search, process_manage, todo_list, text_to_speech, video_analyze, video_generate, web_search_plus
- Total tools JSON bytes: before 86684, after 81074
- Diff output truncated at 'mcp_' section

## Concepts
- SQLite database diff
- system prompt versioning
- tool schema descriptions
- Hermes state management
- tool_search
- tool_describe
- tool_call

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
