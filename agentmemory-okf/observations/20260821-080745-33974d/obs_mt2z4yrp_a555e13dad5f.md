---
type: Search
title: Search for skills and commands endpoints
description: Investigating CLI and chat slash command implementations
resource: agentmemory://observation/obs_mt2z4yrp_a555e13dad5f
tags: ["slash commands", "CLI subcommands", "web routing", "skill management", "search"]
timestamp: 2026-08-21T13:17:28.449032+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 6
confidence: 1
---
# Summary

The user executed a grep command to identify how skills and commands are handled across the system. The search revealed a unified structure involving CLI subcommands, interactive chat slash commands, and web router endpoints.

## Facts
- The chat interface supports a `/skills` slash command via `skills_hub.py`.
- The CLI supports a `hermes skills` subcommand implemented in `subcommands/skills.py`.
- Web endpoints for skills exist in `web_routers/skills.py`, specifically `get_skills` and `list_skills_hub_sources`.
- `skills_config.py` contains a `skills_command` function.
- `write_approval_commands.py` handles write-approval dispatch for both `/memory` and `/skills`.

## Concepts
- slash commands
- CLI subcommands
- web routing
- skill management

## Files
- `~/.hermes/hermes-agent/hermes_cli/skills_hub.py`
- `~/.hermes/hermes-agent/hermes_cli/web_routers/skills.py`
- `~/.hermes/hermes-agent/hermes_cli/subcommands/skills.py`
- `~/.hermes/hermes-agent/hermes_cli/write_approval_commands.py`
- `~/.hermes/hermes-agent/hermes_cli/skills_config.py`

_Importance: 6 · Confidence: 1_
