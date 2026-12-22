---
type: CommandRun
title: Investigating slash.exec resolution for route command
description: Hermes CLI command resolution check for route, classify, optimize
resource: agentmemory://observation/obs_mt4id1hm_1e463ece9ff6
tags: ["slash command resolution", "Hermes CLI command registration", "skill bundle auto-registration", "commandrun"]
timestamp: 2026-08-22T15:03:24.103100+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

An investigation was run to determine whether 'route', 'classify', and 'optimize' are registered as slash commands in the Hermes CLI. None of the three commands resolve through resolve_command, resolve_bundle_command_key, or scan_skill_commands, indicating they are not currently registered commands. The kanban skill's '/kanban' slash command was also skipped due to a collision with a core Hermes command.

## Facts
- Command ran in ~/.hermes/hermes-agent with HERMES_HOME=~/.hermes/profiles/develop
- resolve_command('route'), resolve_command('classify'), resolve_command('optimize') all return None
- resolve_bundle_command_key() returns None for all three commands
- scan_skill_commands() does not contain '/route', '/classify', or '/optimize' keys
- Skill 'kanban' slash command '/kanban' collides with a core Hermes command and is skipped during auto-registration (logged 3 times)
- Modules checked: hermes_cli.commands.resolve_command, agent.skill_bundles.resolve_bundle_command_key, agent.skill_commands.scan_skill_commands

## Concepts
- slash command resolution
- Hermes CLI command registration
- skill bundle auto-registration

## Files
- `~/.hermes/hermes-agent`
- `hermes_cli.commands`
- `agent.skill_bundles`
- `agent.skill_commands`

_Importance: 5 · Confidence: 1_
