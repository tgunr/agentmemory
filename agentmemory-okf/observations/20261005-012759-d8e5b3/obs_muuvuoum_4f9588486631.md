---
type: CommandRun
title: Hermes config and MCP server overview gathered
description: Python execution inspected llama.cpp endpoints, config.yaml, and last optimize suggestion
resource: agentmemory://observation/obs_muuvuoum_4f9588486631
tags: ["MCP server configuration", "Hermes config.yaml overview", "auxiliary agents and model routing", "fallback providers", "optimize suggestion", "commandrun"]
timestamp: 2026-10-05T06:42:45.451976+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

An execute_code call inspected two llama.cpp :8080 model endpoints, both returning empty, then summarized /Users/davec/.hermes/config.yaml showing 17 MCP servers with only 3 enabled, plus auxiliary agents, fallback providers, and model settings. It also printed /Users/davec/.hermes/.optimize_last.json, recommending basic-memory and docmost servers for a memory graph explanation prompt routed via kilocode kilo-auto/efficient. This provides a snapshot of current Hermes MCP, routing, and optimization state.

## Facts
- llama.cpp model endpoints at pve.local:8080 and 10.1.2.1:8080 returned empty output
- MCP total 17 servers, 3 enabled: agentmemory, apple-mcp, iMCP
- 14 disabled MCP servers including basic-memory, browser-tools, hugging_face, ollama-router, stripe, zen
- 14 auxiliary agents configured, mostly kilocode kilo-auto/free; vision uses kilocode stepfun/step-3.7-flash:free
- fallback_providers: poolside/laguna-s-2.1:free (kilocode), stepfun/step-3.7-flash:free (kilocode), poolside/laguna-s-2.1:free (nous)
- model base_url https://api.kilo.ai/api/gateway, default kilo-auto/free, provider kilocode, api_mode chat_completions
- last optimize suggestion: prompt explain what the Hermes memory graph is, label basic-memory, confidence 0.6, servers basic-memory and docmost
- optimize route targets kilocode kilo-auto/efficient, tier 1, cost_signal low, reason Priority-list pick for general tier 2 scored 0.0 vs best 8.0

## Concepts
- MCP server configuration
- Hermes config.yaml overview
- auxiliary agents and model routing
- fallback providers
- optimize suggestion

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/.optimize_last.json`

_Importance: 5 · Confidence: 1_
