---
type: CommandRun
title: Search for "efficient" model tier details
description: Extracting information about Kilo's Auto Efficient routing from documentation
resource: agentmemory://observation/obs_mudylpqy_10cf06fe208c
tags: ["auto model routing", "session-aware routing", "cost-effective model selection", "model pools", "thinking variants", "commandrun"]
timestamp: 2026-09-23T10:27:40.568163+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The user ran a grep command on a local file to understand the "Efficient" model routing tier. The results describe how Kilo automates model selection based on task complexity to optimize cost and performance.

## Facts
- The "Efficient" tier uses session-aware routing to classify task difficulty and select the cheapest accurate model based on continuous benchmarks.
- It falls back to a cost-effective baseline model if a routing decision cannot be made.
- Users can configure "Custom Efficient pools" containing 1–10 model/thinking-variant pairs.
- Requires VS Code/JetBrains extension v5.2.3+ or CLI v1.0.15+ for automatic mode-based switching.
- Models can be constrained via the "Auto routing" card in the UI.

## Concepts
- auto model routing
- session-aware routing
- cost-effective model selection
- model pools
- thinking variants

## Files
- `/tmp/kilo_llms.txt`

_Importance: 5 · Confidence: 1_
