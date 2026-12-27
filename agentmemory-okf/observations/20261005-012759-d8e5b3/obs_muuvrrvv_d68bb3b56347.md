---
type: CommandRun
title: Router model fetch attribute mismatch
description: Live Ollama model lookup failed due to wrong function name
resource: agentmemory://observation/obs_muuvrrvv_d68bb3b56347
tags: ["model-selection-routing", "Ollama models", "Python module attribute error", "commandrun"]
timestamp: 2026-10-05T06:40:29.416309+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

The agent ran a live test of the model-selection router's Ollama model fetching. The test failed because the public function name used was incorrect; the module appears to expose _fetch_ollama_models instead.

## Facts
- Executed Python code that inserted /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts into sys.path and imported router.
- Called router.fetch_ollama_models() while testing live Ollama models.
- Raised AttributeError: module 'router' has no attribute 'fetch_ollama_models'; suggested _fetch_ollama_models.
- Command exited with code 0 and returned no live model count because the Python error prevented printing it.

## Concepts
- model-selection-routing
- Ollama models
- Python module attribute error

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 3 · Confidence: 1_
