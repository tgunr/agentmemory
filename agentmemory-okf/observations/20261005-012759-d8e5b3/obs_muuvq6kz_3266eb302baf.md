---
type: discovery
title: Test Model Selection Routing Logic
description: Running router.py with various prompt samples
resource: agentmemory://observation/obs_muuvq6kz_3266eb302baf
tags: ["model selection routing", "task classification", "tiered model access", "cost-optimized routing", "discovery"]
timestamp: 2026-10-05T06:39:15.153237+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 6
confidence: 1
---
# Summary

The user executed a test script to validate the autonomous model selection routing system. By feeding diverse prompts into router.py, the system demonstrated its ability to differentiate between coding tasks requiring higher-tier models and general/cheap tasks suited for efficient or free models.

## Facts
- The router classifies prompts into TASK_TYPE (code, cheap, general)
- The router assigns a TARGET_TIER (1, 2, or 3) based on complexity/cost
- The router selects a PROVIDER (kilocode) and MODEL (e.g., kilo-auto/frontier, kilo-auto/free, kilo-auto/efficient)
- Selection is driven by scoring (lower is better) and priority-list picks

## Concepts
- model selection routing
- task classification
- tiered model access
- cost-optimized routing

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 6 · Confidence: 1_
