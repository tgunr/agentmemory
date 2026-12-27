---
type: Search
title: Search for "kilo" in Hermes config.yaml
description: Found 143 matches across config sections using kilocode provider
resource: agentmemory://observation/obs_muuvbzwk_a2ede75c25a7
tags: ["kilocode provider", "kilo-auto/free model", "Hermes config", "LLM provider configuration", "search"]
timestamp: 2026-10-05T06:28:13.310100+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

A grep search for "kilo" across the Hermes config.yaml surfaced 143 matches, showing that many agent subsystems (approval, compression, kanban decomposer, MCP, monitor, session search, skills hub, title generation) are configured to use the kilo-auto/free model via the kilocode provider. Most sections leave api_key and base_url blank with per-section timeouts, while compression points at a local endpoint. Results were truncated so additional matches may exist beyond the first 40.

## Facts
- Searched pattern "kilo" in /Users/davec/.hermes/config.yaml with 3 lines of context
- 143 total matches found (results truncated, lower-bound count)
- Multiple config sections use model: kilo-auto/free with provider: kilocode
- Affected sections include approval, compression, kanban_decomposer, mcp, monitor, session_search, skills_hub, title_generation
- Most sections have empty api_key and base_url with varying timeouts (20-60s)
- Compression section uses base_url: http://localhost:8001/v1 instead of empty

## Concepts
- kilocode provider
- kilo-auto/free model
- Hermes config
- LLM provider configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
