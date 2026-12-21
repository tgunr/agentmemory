---
type: CommandRun
title: Listed Hermes quick_commands from config.yaml
description: Parsed ~/.hermes/config.yaml quick_commands section via PyYAML
resource: agentmemory://observation/obs_mu6ytza9_ef5c91a6ecc0
tags: ["YAML configuration parsing", "CLI command shortcuts", "Python script delegation", "commandrun"]
timestamp: 2026-09-18T12:59:42.942825+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes quick_commands configuration by parsing /Users/davec/.hermes/config.yaml with yaml.safe_load. It revealed six CLI shortcut commands that delegate to Python scripts under ~/.hermes/skills, covering model routing, classification, optimization, and session transfer/merge/move operations. Output was truncated at 600 bytes, leaving the session-move definition incomplete.

## Facts
- Executed Python one-liner in /Users/davec/.hermes to load config.yaml and print quick_commands entries
- Discovered commands: route, classify, optimize, session-transfer, session-merge, session-move (output truncated at 600 bytes)
- route => python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1"
- classify => python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"
- optimize => python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- session-transfer => python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py $1 $2 $3
- session-merge => python3 ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py merge
- Command execution succeeded; kernel reused, remote, execution_count 35, duration 12.32s

## Concepts
- YAML configuration parsing
- CLI command shortcuts
- Python script delegation

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
