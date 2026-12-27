---
type: FileRead
title: Reading optimize.py lines 345-360
description: classify/route error handling and provider config check
resource: agentmemory://observation/obs_mtlp48uw_0347c75bbe59
tags: ["Python error handling", "provider configuration", "route classification", "fileread"]
timestamp: 2026-09-03T15:44:36.051898+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

Read lines 345-360 of optimize.py via sed. The code classifies prompts, routes them, checks for errors, validates provider configuration, and selects target servers based on CLI args or classification output.

## Facts
- File path: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Lines 345-360 show calls to run_classify(prompt) and run_route(prompt)
- Errors from cls and route are printed to sys.stderr
- model_actionable checks route provider/model against _configured_providers()
- Servers default to cls.get("servers", []) unless args.enable is set

## Concepts
- Python error handling
- provider configuration
- route classification

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 2 · Confidence: 1_
