---
type: CommandRun
title: Token Usage Audit Results
description: Analyzing token overhead and distribution per request
resource: agentmemory://observation/obs_muqkvnz2_67256b094c14
tags: ["token usage optimization", "prompt engineering overhead", "tool schema bloat", "system prompt analysis", "commandrun"]
timestamp: 2026-10-02T06:24:30.492500+00:00
source: agentmemory
session_id: 20261002_012002_5c93fd
importance: 7
confidence: 1
---
# Summary

Ran a token audit script to identify inefficiencies in the agent's request lifecycle. The data reveals a significant fixed overhead primarily driven by tool schemas and large skill descriptions in the system prompt.

## Facts
- Average total tokens per request: 56,730
- Fixed overhead: 33,144 tokens (58% of total)
- Largest overhead component: tool schemas (21,374 tok)
- Largest system prompt section: ## Skills (6,862 tok)
- Most frequently called tool: terminal (3,790 calls)

## Concepts
- token usage optimization
- prompt engineering overhead
- tool schema bloat
- system prompt analysis

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 7 · Confidence: 1_
