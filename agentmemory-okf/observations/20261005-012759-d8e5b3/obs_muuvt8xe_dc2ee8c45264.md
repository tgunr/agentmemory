---
type: CommandRun
title: Ran Hermes /optimize suggestion for memory graph prompt
description: Executed optimize.py with a prompt about the Hermes memory graph; received a dry-run model and MCP recommendation.
resource: agentmemory://observation/obs_muuvt8xe_dc2ee8c45264
tags: ["Hermes memory graph", "optimize suggestion", "MCP server configuration", "model provider selection", "dry-run / apply workflow", "commandrun"]
timestamp: 2026-10-05T06:41:38.159673+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

An automated optimize script was invoked on a prompt about the Hermes memory graph and returned a dry-run recommendation to switch the model and enable specific MCP servers. The output did not apply any changes, but it reveals the agent's current model-selection and MCP configuration heuristic.

## Facts
- Command used Python at /Users/davec/.hermes/hermes-agent/.venv/bin/python3 to run /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py with the prompt 'explain what the Hermes memory graph is'.
- Optimize suggestion selects provider kilocode and model kilo-auto/efficient for task_type general, tier 1, cost low, noting a priority-list pick for general tier 2 that scored 0.0 versus best 8.0.
- MCP recommendation is basic-memory with confidence 0.60 and enable basic-memory and docmost; output warns confidence is below 0.80 and suggests considering enabling all servers.
- This is a dry-run suggestion; running with --apply would enable those MCP servers and switch the session model to /model kilocode/kilo-auto/efficient, while --apply-last re-applies the saved suggestion.
- Saved prompt and suggestion were written to /Users/davec/.hermes/.optimize_last.json.

## Concepts
- Hermes memory graph
- optimize suggestion
- MCP server configuration
- model provider selection
- dry-run / apply workflow

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/.optimize_last.json`

_Importance: 4 · Confidence: 1_
