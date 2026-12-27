---
type: CommandRun
title: Measured MCP tool block sizes in system prompt
description: Inspected ~/.hermes/state.db system_prompts with a Python/SQLite script
resource: agentmemory://observation/obs_mxz2bvja_fc130643892c
tags: ["MCP server tool blocks", "system prompt token budget", "SQLite sqlite3 queries", "regex parsing of prompt text", "chars//4 token estimation", "commandrun"]
timestamp: 2026-12-22T18:54:16.678117+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal script parsed the latest system prompt stored in ~/.hermes/state.db and estimated token costs for each MCP server tool block. Zen's block dominates at roughly 4112 tokens, while ollama_router was absent from the prompt, indicating a possible configuration or naming mismatch.

## Facts
- Queried the latest row from system_prompts (order by rowid desc limit 1) in ~/.hermes/state.db
- agentmemory: 54 tools, 2040 chars, about 510 tokens
- docmost: 11 tools, 563 chars, about 140 tokens
- redmine: 90 tools, 2762 chars, about 690 tokens
- zen: 20 tools, 16450 chars, about 4112 tokens
- ollama_router was NOT FOUND in the prompt text
- Total prompt length was 86748 chars
- Heredoc script execution was flagged but auto-approved by a previously saved 'always' approval; exit code 0

## Concepts
- MCP server tool blocks
- system prompt token budget
- SQLite sqlite3 queries
- regex parsing of prompt text
- chars//4 token estimation

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
