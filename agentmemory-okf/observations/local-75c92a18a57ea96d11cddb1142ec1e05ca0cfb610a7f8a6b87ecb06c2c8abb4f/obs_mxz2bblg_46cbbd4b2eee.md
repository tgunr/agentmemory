---
type: CommandRun
title: Inspected MCP schema cache against latest system prompt
description: Terminal check of MCP tool schema cache and system prompt inclusion
resource: agentmemory://observation/obs_mxz2bblg_46cbbd4b2eee
tags: ["MCP server tool schemas", "schema cache inspection", "system prompt tool exposure", "SQLite query", "Python heredoc", "context budget", "commandrun"]
timestamp: 2026-12-22T18:53:50.836686+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The command compared MCP schema cache entries against the latest system prompt to identify which server tool definitions were exposed. It found 12 MCP server entries, with cloudflare by far the largest at 3082 tools and 6453923 schema chars, while several servers were not included in the prompt. The successful run helps assess prompt and context budget plus tool exposure.

## Facts
- Command ran in ~/.hermes with a Python heredoc, loaded cache/mcp_schema_cache.json and state.db, and selected the latest prompt from system_prompts.
- Command exited 0 with no error and duration 590 ms.
- Command output was flagged as script execution via heredoc and auto-approved by a user-saved always approval.
- agentmemory: cache_tools=54, tool_schema_chars=29234, in_prompt=True.
- context7: cache_tools=2, tool_schema_chars=5684, in_prompt=False.
- deepwiki: cache_tools=3, tool_schema_chars=521, in_prompt=False.
- sequential-thinking: cache_tools=1, tool_schema_chars=2348, in_prompt=False.
- macos-community: cache_tools=2, tool_schema_chars=310, in_prompt=False.
- redmine: cache_tools=90, tool_schema_chars=70508, in_prompt=True.
- desktop-commander: cache_tools=13, tool_schema_chars=21877, in_prompt=False.
- docmost: cache_tools=11, tool_schema_chars=4002, in_prompt=True.
- flow: cache_tools=14, tool_schema_chars=13046, in_prompt=True.
- cloudflare: cache_tools=3082, tool_schema_chars=6453923, in_prompt=True.
- zen: cache_tools=18, tool_schema_chars=60587, in_prompt=True.
- ollama-router: cache_tools=2, tool_schema_chars=737, in_prompt=True.

## Concepts
- MCP server tool schemas
- schema cache inspection
- system prompt tool exposure
- SQLite query
- Python heredoc
- context budget

## Files
- `~/.hermes/cache/mcp_schema_cache.json`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
