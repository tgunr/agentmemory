---
type: CommandRun
title: Search Hermes config and logs for ollama-router/MCP references
description: grep across skills, shared skills, hooks, cron, and scripts; tail MCP lines from agent.log
resource: agentmemory://observation/obs_mxz2hoay_3e55eb72f9be
tags: ["grep search", "MCP server registration", "ollama-router", "commandrun"]
timestamp: 2026-12-22T18:58:47.242508+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A broad grep found no additional references to ollama-router, mcp__zen, zen-mcp, or mcp__ollama_router outside the profile-sync skill and the hub catalog. The command also requested recent MCP lines from the agent log, but that portion was not visible in the truncated output.

## Facts
- Command completed successfully after 20001 ms with no tool error.
- The only non-catalog match was skills/autonomous-ai-agents/hermes-profile-sync/SKILL.md:56, mentioning ollama-router switches to the global python path.
- skills/.hub/index-cache/clawhub_catalog_v1.json contributed noisy catalog entries containing unrelated search substrings.
- The captured output was truncated before showing the tail of ~/.hermes/logs/agent.log MCP registration lines.

## Concepts
- grep search
- MCP server registration
- ollama-router

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-profile-sync/SKILL.md`
- `~/.hermes/logs/agent.log`

_Importance: 4 · Confidence: 1_
