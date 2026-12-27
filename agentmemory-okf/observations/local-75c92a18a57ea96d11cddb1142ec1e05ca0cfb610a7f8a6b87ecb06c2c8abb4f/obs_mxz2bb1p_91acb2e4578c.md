---
type: CommandRun
title: Inspect system prompt MCP tool catalog sections
description: Extracted and analyzed latest prompt from ~/.hermes/state.db
resource: agentmemory://observation/obs_mxz2bb1p_91acb2e4578c
tags: ["sqlite3", "system prompt inspection", "MCP tool catalog", "heredoc script execution", "commandrun"]
timestamp: 2026-12-22T18:53:50.125208+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A python3 heredoc script inspected the latest system prompt stored in ~/.hermes/state.db to catalog available MCP tool sections. It found that agentmemory, docmost, redmine, zen, and ollama_router were not listed in the prompt despite expecting them, while cloudflare reports 3084 tools with names not listed. The catalog section between agentmemory tools (54) and desktop_ui tools spans 2117 characters.

## Facts
- Connected to ~/.hermes/state.db sqlite database via python3 heredoc script
- Extracted latest system_prompts.prompt row ordered by rowid desc
- Catalog section between "agentmemory tools (54)" and "desktop_ui tools" is 2117 chars
- agentmemory, docmost, redmine, zen, ollama_router not found as listed tool sections in prompt
- Found "cloudflare (3084 tools — names not listed; discover via `tool_search`)" followed by desktop_ui tools (8)
- desktop_ui lists tools including annotate_preview, close_terminal, desktop_preview, drive_preview
- Command ran 741ms, exit code 0, flagged for script execution via heredoc and auto-approved by saved 'always' approval

## Concepts
- sqlite3
- system prompt inspection
- MCP tool catalog
- heredoc script execution

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
