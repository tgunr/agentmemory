---
type: CommandRun
title: Verified --apply-last toggles MCP servers in a throwaway profile
description: Tested optimize.py --apply-last against a temp HERMES_HOME config and confirmed only brave-search got enabled
resource: agentmemory://observation/obs_mtfa0t00_6f1d4d26868f
tags: ["optimize.py --apply-last", "apply_classify.py MCP server toggling", "MCP server enabled flags in config.yaml", "HERMES_HOME temp profile isolation", "YAML config parsing with Python", "commandrun"]
timestamp: 2026-08-30T03:55:24.237780+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Ran an end-to-end test of the optimization apply flow using an isolated throwaway profile so the real Hermes config was untouched. The suggestion correctly enabled the resolved brave-search MCP server and disabled the others, confirming apply_classify.py toggles MCP flags as advertised.

## Facts
- Created temp profile at $(mktemp -d)/profiles/default, copied /Users/davec/.hermes/profiles/default/config.yaml into it, and set HERMES_HOME="$TMP" to avoid touching real config
- Seeded .optimize_last.json with prompt "search the web for the latest hermes agent release notes", label brave-search, confidence 0.9, route task_type general / tier 1 / provider kilocode / model kilo-auto/efficient, and model_actionable true
- Ran python3 optimize.py --apply-last; it printed the suggestion: enable brave-search, set all other mcp_servers enabled false via apply_classify.py, and switch session model to /model kilocode/kilo-auto/efficient
- Post-apply check on temp config showed brave-search enabled: True, agentmemory enabled: False, context7 enabled: False
- Command exited 0; the recursive delete was flagged and auto-approved by smart approval; temp tree cleaned up with rm -rf

## Concepts
- optimize.py --apply-last
- apply_classify.py MCP server toggling
- MCP server enabled flags in config.yaml
- HERMES_HOME temp profile isolation
- YAML config parsing with Python

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
