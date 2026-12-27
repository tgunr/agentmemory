---
type: CommandRun
title: Classified coding query for context7 MCP server
description: Ran the autonomous-ai-agents classify script on a query about Hermes for coding.
resource: agentmemory://observation/obs_mtf2gc21_5ef4fe50c8e8
tags: ["MCP server configuration", "classification suggestion", "context7", "autonomous AI agents", "commandrun"]
timestamp: 2026-08-30T00:23:31.844317+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

The terminal command ran the project's classifier against a coding-usage query. It recommended enabling the context7 MCP server as a suggestion, not an automatic configuration change.

## Facts
- Command changed to ~/.hermes/skills/autonomous-ai-agents/classify and ran python3 scripts/classify.py with input "recommended usage of hermes for coding".
- Classification returned label context7 with confidence 0.90 and suggested server context7.
- Result is a suggestion only; applying it would set enabled true for context7 and enabled false for all other mcp_servers in config.yaml.
- Command exited with code 0 and produced no error output.

## Concepts
- MCP server configuration
- classification suggestion
- context7
- autonomous AI agents

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 3 · Confidence: 1_
