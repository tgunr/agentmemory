---
type: FileRead
title: Read optimize.py apply logic and CLI interface
description: Viewing lines 208-285 of the classifier optimize script
resource: agentmemory://observation/obs_mtloiztw_e745b6f4df1a
tags: ["MCP server configuration", "model selection routing", "CLI argument parsing", "profile config.yaml", "fileread"]
timestamp: 2026-09-03T15:28:04.576868+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

The script combines model routing and MCP server classification into one suggestion workflow. The inspected section shows how suggestions are applied: MCP toggles are executed immediately, while model switching is emitted as a /model command for the agent to issue. This matters for understanding the optimize command's behavior and integration points.

## Facts
- apply() runs APPLY_SCRIPT with --enable and --apply to toggle MCP servers in the active profile config.yaml, then prints either "/model provider/model" or a note that no model change is applicable.
- apply() returns the subprocess return code on MCP toggle failure, otherwise 0.
- _interactive_choice() prompts Apply/Modify/Reject and returns 'a', 'm', or 'r'; _modify_servers() re-parses comma/space-separated server names.
- main() defines CLI options for prompt text, --apply, --apply-last, --last, --enable, --list, and --yes, with saved suggestions loaded via _load_last() and STORE.
- --list explains that /optimize reuses model-selection-routing/router.py for model/provider and classify/classify.py + fm_router for MCP servers.

## Concepts
- MCP server configuration
- model selection routing
- CLI argument parsing
- profile config.yaml

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 2 · Confidence: 1_
