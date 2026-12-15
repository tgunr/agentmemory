---
type: FileRead
title: Read router.py script
description: Analyzing the model selection and routing logic
resource: agentmemory://observation/obs_mrylfj2k_5e89a438ad41
tags: ["model routing", "difficulty classification", "Ollama API", "tier-based escalation", "regex pattern matching", "fileread"]
timestamp: 2026-07-24T07:02:59.628075+00:00
source: agentmemory
session_id: 20260723_164525_968008
importance: 5
confidence: 1
---
# Summary

The user read the `router.py` script to understand how the system selects different LLM tiers. The script uses a combination of a static YAML registry and live Ollama API metadata to score models against prompt complexity signals.

## Facts
- The script is a prompt-time router designed to classify requests and suggest model paths (Kilo/Nous/Ollama).
- It uses a registry in `models.yaml` and overlays real metadata from the Ollama API for local models.
- Routing logic is based on "difficulty signals" such as code-related keywords, research requests, or architect/debug patterns.
- Tier 1 is the default (efficient), escalating to Tiers 2/3 for more complex tasks.
- Difficulty classification uses regex-based pattern matching for "code", "research", and "cheap" tasks.

## Concepts
- model routing
- difficulty classification
- Ollama API
- tier-based escalation
- regex pattern matching

## Files
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
