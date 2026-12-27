---
type: CommandRun
title: Audited Hermes system prompt and tool inventory via SQLite
description: Python script queried ~/.hermes/state.db system_prompts table
resource: agentmemory://observation/obs_mxz2wilg_fe6c97fd91c0
tags: ["SQLite database inspection", "system prompt audit", "tool registry", "prompt groups", "hermes state database", "commandrun"]
timestamp: 2026-12-22T19:10:19.684840+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python heredoc script inspected the Hermes state database to audit the active system prompt. It confirmed six active prompt groups and that the tool_search description expanded from 7244 to 9620 characters, with 36 tools currently registered across kanban, memory, web, vision, and computer_use domains.

## Facts
- Connected to ~/.hermes/state.db and selected the latest prompt from system_prompts ordered by rowid desc
- Parsed the tool_search function description from the JSON prompt
- Active prompt groups: agentmemory, desktop_ui, docmost, personal_assistant, reminders_kanban, whiteboard
- tool_search description grew from 7244 to 9620 characters
- 36 tools are registered in the tools array
- Tool names include kanban_*, memory, web_search, web_extract, vision_analyze, computer_use, terminal, read_file, write_file, patch, and others
- Command was auto-approved via a saved 'always' approval after being flagged for script execution via heredoc

## Concepts
- SQLite database inspection
- system prompt audit
- tool registry
- prompt groups
- hermes state database

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
