---
type: CommandRun
title: Investigated /route command resolution in develop profile
description: Ran diagnostic Python script in ~/.hermes/hermes-agent with HERMES_HOME set to ~/.hermes/profiles/develop
resource: agentmemory://observation/obs_mt4igwpr_7f0185d904ba
tags: ["slash command resolution", "skill command scanner", "hermes agent command routing", "commandrun"]
timestamp: 2026-08-22T15:06:24.541487+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A diagnostic script was executed to determine what slash.exec does for /route in the develop profile. The investigation found that /route is not registered in the skill scanner, and both command resolution functions return None for 'route', indicating the command is not currently resolvable in this profile context.

## Facts
- Command ran in directory ~/.hermes/hermes-agent with HERMES_HOME override to ~/.hermes/profiles/develop
- /route is NOT in the skill command scanner output
- resolve_command('route') returned None
- resolve_bundle_command_key('route') returned None
- Exit code was 0, no errors

## Concepts
- slash command resolution
- skill command scanner
- hermes agent command routing

## Files
- `~/.hermes/hermes-agent/agent/skill_commands.py`
- `~/.hermes/hermes-agent/hermes_cli/commands.py`
- `~/.hermes/hermes-agent/agent/skill_bundles.py`

_Importance: 4 · Confidence: 1_
