---
type: Search
title: Search found prompt-time model router in hermes skills
description: Searched *.py under /Users/davec/.hermes for route|router.py patterns
resource: agentmemory://observation/obs_mrxd9kk1_251a185a089e
tags: ["prompt-time model routing", "model selection routing", "Kilo/Nous/Ollama providers", "CLI argument parsing", "regex keyword classification", "search"]
timestamp: 2026-07-23T10:26:38.542480+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 3
confidence: 1
---
# Summary

A search of the hermes skills directory revealed a prompt-time model routing script that classifies requests and routes to cheaper Kilo/Nous/Ollama backends. The discovery shows the router supports explicit tiers, a no-API mode, and graceful fallback when the provider connection fails. This is relevant for understanding model-selection behavior in the agent's skill setup.

## Facts
- Total 6 matches across *.py files under /Users/davec/.hermes
- Primary file: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py
- Described as a prompt-time router that classifies a request and suggests a cheap Kilo/Nous/Ollama path
- CLI usage: python3 router.py "your prompt" [--tier 1|2|3] [--no-api]
- Line 61 regex keyword pattern matches api|endpoint|route|controller|model|schema|migration|database|query
- Line 158 function returns {} on connection error so the router falls back to registry-only operation
- Lines 412-413 define argparse with a prompt positional argument for the router

## Concepts
- prompt-time model routing
- model selection routing
- Kilo/Nous/Ollama providers
- CLI argument parsing
- regex keyword classification

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 3 · Confidence: 1_
