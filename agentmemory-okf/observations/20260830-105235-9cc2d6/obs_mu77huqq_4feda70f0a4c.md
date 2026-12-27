---
type: FileRead
title: Read optimize.py apply() and interactive choice logic
description: Lines 200-287 of /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
resource: agentmemory://observation/obs_mu77huqq_4feda70f0a4c
tags: ["MCP toggle", "model switch", "gateway restart", "launchctl kickstart", "fileread"]
timestamp: 2026-09-18T17:02:13.728435+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Continues reading optimize.py, covering the apply() orchestration that toggles MCP servers, optionally switches model and restarts the gateway, then echoes the prompt. Also shows the interactive apply/modify/reject prompt and start of server-set editor.

## Facts
- _load_last() reads STORE file as JSON, returns None on missing/exception
- apply(servers, route, mcp_override, model_actionable, prompt="") orchestrates three steps
- Step 1: MCP toggle runs APPLY_SCRIPT subprocess with --enable servers and --apply, exits on non-zero return code
- Step 2: Model switch sets model.provider and model.default via `hermes_cli.main config set`, then restarts gateway with `launchctl kickstart -k gui/{uid}/ai.hermes.gateway` only if model_actionable and provider/model present
- If provider not configured, prints "(no model change applied: provider ... not configured)" instead of switching
- Step 3: Echoes prompt to user (does not auto-submit to avoid gateway deadlock) when switched and prompt non-empty
- _interactive_choice() prompts [a]pply/[m]odify/[r]eject in a loop until valid input
- _modify_servers() lets user edit server set comma/space separated (truncated)

## Concepts
- MCP toggle
- model switch
- gateway restart
- launchctl kickstart

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
