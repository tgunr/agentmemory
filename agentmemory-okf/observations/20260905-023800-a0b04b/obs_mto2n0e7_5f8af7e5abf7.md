---
type: Search
title: Search for Kilo-Auto and Model Config Patterns
description: Searching .md files for model naming patterns and provider configurations
resource: agentmemory://observation/obs_mto2n0e7_5f8af7e5abf7
tags: ["model provider mapping", "inference configuration drift", "Kilo Gateway", "model naming conventions", "search"]
timestamp: 2026-09-05T07:38:38.908588+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 5
confidence: 1
---
# Summary

The search identified several files detailing model naming conventions and provider mappings for Kilo Gateway, OpenRouter, and Ollama. This information is critical for understanding how model/provider drift is handled and how to configure inference correctly.

## Facts
- Kilo Gateway uses the 'kilo-auto/balanced' model pattern.
- Kilo Gateway models (e.g., 'kilo-auto/efficient') require 'provider: kilocode'.
- Model switch errors can occur if global inference config drifts (e.g., 'kilocode' to 'nous').
- The 'model-switch' skill documentation lists priorities for 'kilo-auto/efficient' and 'kilo-auto/free'.

## Concepts
- model provider mapping
- inference configuration drift
- Kilo Gateway
- model naming conventions

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-switch/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/ollama-provider-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/ollama-provider-troubleshooting/references/provider-mismatch-pitfall.md`
- `/Users/davec/.hermes/skills/devops/hermes-cron-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/SKILL.md`

_Importance: 5 · Confidence: 1_
