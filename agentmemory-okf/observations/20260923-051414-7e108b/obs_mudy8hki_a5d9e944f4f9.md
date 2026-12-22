---
type: FileRead
title: Read Auto Model documentation from kilo_llms.txt
description: Read lines starting at offset 9023 in /tmp/kilo_llms.txt
resource: agentmemory://observation/obs_mudy8hki_a5d9e944f4f9
tags: ["Auto Model routing", "AI model tiering", "kilo-auto/frontier", "kilo-auto/efficient", "kilo-auto/free", "Efficient model pool", "session-aware routing", "fileread"]
timestamp: 2026-09-23T10:17:23.440169+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

Read documentation explaining the Auto Model smart routing feature from /tmp/kilo_llms.txt. The content details three model tiers (frontier, efficient, free), how efficient routing classifies task difficulty and routes to cost-effective models, and how custom efficient pools can be constrained to trusted models with thinking variants. This matters for understanding model selection behavior and configuration options in the Kilo system.

## Facts
- File path: /tmp/kilo_llms.txt
- Content describes "Auto Model," a smart routing system that selects an underlying AI model per request
- Three tiers: kilo-auto/frontier (paid, maximum capability), kilo-auto/efficient (paid, cost-optimized), kilo-auto/free (free, OpenRouter models)
- Efficient routing is session-aware, classifies task complexity in real time, and routes to the cheapest benchmark-proven model
- Custom Efficient model pools hold 1-10 exact model and thinking-variant pairs, configurable at Personal or Organization level
- Underlying models update server-side over time; tier selection stays the same while routed models may change

## Concepts
- Auto Model routing
- AI model tiering
- kilo-auto/frontier
- kilo-auto/efficient
- kilo-auto/free
- Efficient model pool
- session-aware routing

## Files
- `/tmp/kilo_llms.txt`

_Importance: 4 · Confidence: 1_
