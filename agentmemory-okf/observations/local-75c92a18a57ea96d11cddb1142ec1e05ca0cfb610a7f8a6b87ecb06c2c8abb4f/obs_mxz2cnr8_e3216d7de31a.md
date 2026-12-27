---
type: CommandRun
title: Inspect Hermes request tool schemas (36 tools, ~19.6k tokens)
description: Analyzed the most recent local session request dump to measure tool schema overhead in the prompt
resource: agentmemory://observation/obs_mxz2cnr8_e3216d7de31a
tags: ["Hermes agent session request dump", "tool schema token overhead", "context budget", "MCP tool naming conventions", "Python heredoc script execution", "commandrun"]
timestamp: 2026-12-22T18:54:53.252330+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

Ran a Python script over the latest Hermes session request dump to quantify prompt overhead from tool schemas. Results show all 36 tools are core/other with no MCP tools, contributing about 19.6k tokens of schema, while the system message alone is 33.4k chars. This informs context budget planning for the agent.

## Facts
- Parsed the most recently modified file matching /home/davec/.hermes/sessions/request_dump_local-75c92a18*.json using a Python heredoc script.
- Request body keys: model, messages, tools, reasoning_effort.
- 36 tools defined; all categorized as core/other, with no mcp__ or mcp_ prefixed (MCP router) tools present.
- Total tool schema size: 78,432 chars, estimated ~19,608 tokens at 4 chars/token.
- Messages total: 97; first three roles/sizes: system 33,367 chars, user 111, assistant 805.
- Command exited 0; it was flagged for heredoc script execution but auto-approved by a previously saved 'always' approval.

## Concepts
- Hermes agent session request dump
- tool schema token overhead
- context budget
- MCP tool naming conventions
- Python heredoc script execution

## Files
- `/home/davec/.hermes/sessions/request_dump_local-75c92a18*.json`

_Importance: 4 · Confidence: 1_
