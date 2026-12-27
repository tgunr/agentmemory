---
type: CommandRun
title: View Hermes config quick commands section
description: Reading lines 645-665 of ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtok6ik2_74ae827f9e6d
tags: ["CLI configuration", "quick commands", "Python script invocation", "commandrun"]
timestamp: 2026-09-05T15:49:42.370267+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A terminal command extracted lines 645-665 from the Hermes configuration file, revealing quick command definitions for routing, classification, optimization, and session transfer. These commands map to Python scripts in the ~/.hermes/skills directory and all use exec type execution. This provides insight into the agent's command dispatch mechanism.

## Facts
- Command sed -n '645,665p' ~/.hermes/config.yaml returned quick_commands configuration
- quick_commands includes route, classify, optimize, and session-transfer commands
- route executes python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1" with type: exec
- classify executes python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1" with type: exec
- optimize executes python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" with type: exec
- session-transfer executes python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py $1 $2 $3 with type: exec

## Concepts
- CLI configuration
- quick commands
- Python script invocation

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
