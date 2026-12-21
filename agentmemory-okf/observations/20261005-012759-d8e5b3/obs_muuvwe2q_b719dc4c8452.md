---
type: CommandRun
title: Extracted quick_commands from Hermes config YAML
description: Read /Users/davec/.hermes/config.yaml via hermes_tools terminal
resource: agentmemory://observation/obs_muuvwe2q_b719dc4c8452
tags: ["YAML configuration", "quick_commands", "script routing", "hermes tools", "commandrun"]
timestamp: 2026-10-05T06:44:04.800077+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

The agent read the Hermes configuration YAML to inspect the quick_commands section, revealing a set of slash-command shortcuts that delegate to Python scripts in the autonomous-ai-agents skills directory. This maps high-level commands like /route, /classify, /optimize, /apply, and /model-switch to specific script entry points, some using .venv Python and others using system Python, with /apply and /apply-show passing --apply-last / --last flags respectively.

## Facts
- Config file path: /Users/davec/.hermes/config.yaml
- Quick command /route maps to router.py under ~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/
- Quick command /classify maps to classify.py under ~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/
- Quick commands /optimize and /apply map to optimize.py; /apply uses --apply-last flag
- Quick command /apply-show maps to optimize.py --last
- Quick commands /model-switch, /coding, /general, /research map to switch.py with respective arguments
- Script interpreters: /usr/bin/python3 or ~/.venv/bin/python3
- Command executed successfully with exit_code 0

## Concepts
- YAML configuration
- quick_commands
- script routing
- hermes tools

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
