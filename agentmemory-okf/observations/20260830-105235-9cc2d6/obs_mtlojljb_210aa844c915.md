---
type: FileRead
title: Read optimize.py header and usage docs
description: Inspecting the combined model routing and MCP classification script
resource: agentmemory://observation/obs_mtlojljb_210aa844c915
tags: ["model routing", "MCP server classification", "model guard", "config.yaml providers", "suggest-only workflow", "fileread"]
timestamp: 2026-09-03T15:28:32.707846+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The agent read the first 50 lines of optimize.py to understand how the /optimize skill routes prompts to models and classifies needed MCP servers. This matters because the script has a model guard to avoid emitting invalid /model commands and is suggest-only by default, with apply writing MCP flags to the active profile configuration.

## Facts
- optimize.py is a script named /optimize that combines model routing and MCP server classification into one pass.
- It ports model-selection-routing (router.py) for choosing model/provider and classify (classify.py plus fm_router) for choosing needed MCP servers.
- The script runs both classifiers, prints one unified suggestion, saves the prompt and suggestion to disk, and asks the user for apply, modify, or reject.
- It supports cached suggestions with --last, --apply-last, and --last --modify for re-applying a prior suggestion after the original session is gone.
- A model guard checks whether the suggested provider exists in the active profile config.yaml providers block; if absent it prints "model switch: SKIPPED — provider not configured" instead of emitting a failing /model command.
- Default behavior is suggest-only; --apply or the apply choice writes MCP flags via apply_classify.py targeting the ACTIVE PROFILE config the desktop panel reads, but does not change the running session model itself.
- Usage includes python3 optimize.py with a prompt, optional --apply, optional --enable for MCP overrides, --list to show maps, and cached-suggestion flags.

## Concepts
- model routing
- MCP server classification
- model guard
- config.yaml providers
- suggest-only workflow

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
