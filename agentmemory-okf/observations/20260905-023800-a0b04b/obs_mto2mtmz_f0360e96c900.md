---
type: Search
title: Search for kilo-auto and model automation patterns
description: Searching markdown files in .hermes directory
resource: agentmemory://observation/obs_mto2mtmz_f0360e96c900
tags: ["Kilo AI Gateway", "model auto-discovery", "Cloudflare WAF bypass", "model benchmarking", "search"]
timestamp: 2026-09-05T07:38:30.153033+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 4
confidence: 1
---
# Summary

Searched for references to "kilo-auto" and model automation across documentation files. Found configuration details for the BTT MCP server and benchmarking procedures for the Kilo AI gateway.

## Facts
- The "kilo-auto/balanced" model is used by the "BetterTouchTool AI Config Assistant" via the Kilo AI API gateway (https://api.kilo.ai/api/gateway).
- The "free-model-benchmark" skill uses the "kilo" provider which allows anonymous access (200 req/hr per IP) but requires a Safari User-Agent to bypass Cloudflare WAF.
- Kilo AI automatically excludes certain models (music, safety, omni, and dynamic routers like kilo-auto/free) during benchmarking to ensure deterministic results.

## Concepts
- Kilo AI Gateway
- model auto-discovery
- Cloudflare WAF bypass
- model benchmarking

## Files
- `/Users/davec/.hermes/skills/mcp/mcp-troubleshooting/references/btt-mcp-server.md`
- `/Users/davec/.hermes/skills/mlops/free-model-benchmark/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/SKILL.md`

_Importance: 4 · Confidence: 1_
