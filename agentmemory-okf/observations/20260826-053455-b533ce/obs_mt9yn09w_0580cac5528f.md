---
type: Search
title: Found process_command dispatch architecture across Hermes CLI codebase
description: Searched for process_command definitions and calls in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt9yn09w_0580cac5528f
tags: ["slash command registry", "command dispatch pattern", "HermesCLI.process_command", "COMMAND_REGISTRY", "skill command injection as user message", "search"]
timestamp: 2026-08-26T10:37:53.823213+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

A content search for process_command revealed the central slash-command dispatch architecture in the Hermes CLI. The process_command() method on HermesCLI resolves aliases via resolve_command() and dispatches on canonical names from the COMMAND_REGISTRY in hermes_cli/commands.py. Multiple subsystems derive command lists from this single registry, and skill commands are injected as user messages to preserve prompt caching.

## Facts
- 214 total matches found for process_command pattern
- process_command() is a method on HermesCLI class that dispatches on canonical command name resolved via resolve_command() from central registry
- Command registry is COMMAND_REGISTRY list of CommandDef objects in hermes_cli/commands.py
- Registry consumers include CLI (process_command), Gateway (GATEWAY_KNOWN_COMMANDS frozenset + resolve_command), Telegram (telegram_bot_commands), and Gateway help (gateway_help_lines)
- Skill slash commands in agent/skill_commands.py scan ~/.hermes/skills/ and inject as user message (not system prompt) to preserve prompt caching
- AGENTS.md documents architecture at lines 416-444 including CommandDef example and handler addition pattern in cli.py
- cli.py lines 5502-5547 show session state variables referenced by process_command including _delete_session_on_exit, _pending_agent_seed

## Concepts
- slash command registry
- command dispatch pattern
- HermesCLI.process_command
- COMMAND_REGISTRY
- skill command injection as user message

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`
- `/Users/davec/.hermes/hermes-agent/AGENTS.md`

_Importance: 5 · Confidence: 1_
