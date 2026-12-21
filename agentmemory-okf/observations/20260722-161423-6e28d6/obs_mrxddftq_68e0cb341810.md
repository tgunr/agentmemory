---
type: Search
title: Grep for skill/command references in commands.py
description: Searched /Users/davec/hermes-webui/api/commands.py for skill and command patterns
resource: agentmemory://observation/obs_mrxddftq_68e0cb341810
tags: ["command parsing", "skill bundles", "allowlist", "slash commands", "search"]
timestamp: 2026-07-23T10:29:39.034344+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 3
confidence: 1
---
# Summary

Searched commands.py to understand how skills and commands are wired into the API. The file bridges hermes_cli commands and the WebUI, exposing command listing, skill bundle listing, and bundle command resolution endpoints.

## Facts
- File path: /Users/davec/hermes-webui/api/commands.py
- Module is the single integration point with hermes_cli.commands (line 3)
- Agent-side execution allowlist includes: reload-mcp, reload-skills, codex-runtime, credits (line 31)
- Functions identified: _parse_agent_command, _parse_slash_command, _normalize_agent_command_name, list_commands, list_command_bundles, resolve_bundle_command
- list_command_bundles returns installed skill bundles for the active WebUI profile (line 134)
- resolve_bundle_command expands a bundle slash command into backend invocation payload (line 165)

## Concepts
- command parsing
- skill bundles
- allowlist
- slash commands

## Files
- `/Users/davec/hermes-webui/api/commands.py`

_Importance: 3 · Confidence: 1_
