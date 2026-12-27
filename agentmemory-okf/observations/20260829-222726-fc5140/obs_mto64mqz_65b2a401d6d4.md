---
type: Search
title: Search "classify" in Hermes default config
description: Located exec command entries for model routing, classification, and optimization
resource: agentmemory://observation/obs_mto64mqz_65b2a401d6d4
tags: ["Hermes profile config", "exec command hooks", "model-selection-routing", "classify script", "optimize script", "search"]
timestamp: 2026-09-05T09:16:19.882410+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

A search for "classify" in the default Hermes profile config exposed a set of exec command hooks for routing, classification, and optimization. This shows the agent invokes Python scripts from the autonomous-ai-agents skill directory for these tasks.

## Facts
- Search matched 12 occurrences in /Users/davec/.hermes/profiles/default/config.yaml with 3 lines of context.
- Lines 5-7 define an exec command: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1".
- Lines 8-11 define a classify exec command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1".
- Lines 12-15 define an optimize exec command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1".
- The config also has a session-transfer entry beginning at line 16.

## Concepts
- Hermes profile config
- exec command hooks
- model-selection-routing
- classify script
- optimize script

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
