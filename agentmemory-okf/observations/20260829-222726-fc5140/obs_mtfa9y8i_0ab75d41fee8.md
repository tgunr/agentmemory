---
type: Search
title: Found optimize command definition in Hermes config
description: Searched pattern "optimize" in /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtfa9y8i_0ab75d41fee8
tags: ["Hermes config.yaml command definition", "exec-type command", "autonomous-ai-agents optimize script", "search"]
timestamp: 2026-08-30T04:02:30.928550+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

Searched for the pattern "optimize" in the Hermes configuration file and located an exec-type command definition that invokes a Python optimization script with a single argument. This reveals how the optimize skill is wired into the Hermes agent configuration.

## Facts
- Search found 14 total matches for pattern "optimize"
- Optimize command defined at lines 621-624 in config.yaml
- Command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Argument: "$1", type: exec
- Adjacent sections include classify and session-transfer exec commands

## Concepts
- Hermes config.yaml command definition
- exec-type command
- autonomous-ai-agents optimize script

## Files
- `/Users/davec/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
