---
type: CommandRun
title: Simulated Hermes /optimize slash dispatcher and applied MCP config changes
description: Ran optimize.py with HERMES_HOME set, then applied saved suggestion to profile config.yaml
resource: agentmemory://observation/obs_mtfab4jd_af8d2862587a
tags: ["Hermes optimize command", "MCP server configuration", "slash dispatcher simulation", "profile config apply", "commandrun"]
timestamp: 2026-08-30T04:03:25.750530+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The user simulated the Hermes slash dispatcher behavior for /optimize by running optimize.py directly with HERMES_HOME set to the root. The tool generated a suggestion to enable brave-search MCP server and disable others, then applied the saved suggestion via --apply-last, writing changes to profiles/default/config.yaml and flipping 24 server flags. The user was instructed to reload MCP for changes to take effect.

## Facts
- Command ran in /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts with HERMES_HOME=/Users/davec/.hermes
- optimize.py was invoked with query "search the web for hermes release notes"
- Suggestion: enable brave-search, disable all other mcp_servers, switch session model to /model kilocode/kilo-auto/efficient
- Suggestion saved to /Users/davec/.hermes/profiles/default/.optimize_last.json (413 bytes)
- --apply-last flipped 24 server flags in /Users/davec/.hermes/profiles/default/config.yaml
- Specific flag changes: context7 enabled=True -> enabled=False; brave-search enabled=False -> enabled=True
- Exit code 0, no error output

## Concepts
- Hermes optimize command
- MCP server configuration
- slash dispatcher simulation
- profile config apply

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/profiles/default/.optimize_last.json`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
