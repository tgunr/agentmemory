---
type: Search
title: Skill commands and slash commands references across codebase
description: Searched *.py for slash/skill command patterns in hermes-agent
resource: agentmemory://observation/obs_mtaic2nt_8b0a6ca4ba48
tags: ["skill commands", "slash commands", "command registration", "skill bundles", "search"]
timestamp: 2026-08-26T19:49:16.023554+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

Searched Python files across the hermes-agent codebase for skill command and slash command patterns. Found agent/skill_commands.py as a central module imported widely, with gateway/slash_commands.py handling platform-specific slash commands like /skills and /reload_skills. The search confirms skill commands are deeply integrated into TUI tool methods, completion, server logic, and Discord relay.

## Facts
- Search pattern: slash_commands|slashCommands|commands.*slug|skill.*command|register_slash|skill_command
- agent/skill_commands.py is imported by 13+ files including tui_gateway/methods_tools.py, tui_gateway/server.py, agent/memory_manager.py
- Key functions used: scan_skill_commands, get_skill_commands, reload_skills, describe_skill_invocation, resolve_skill_command_key
- gateway/slash_commands.py contains handlers: _handle_skills_command (line 3928), _handle_reload_skills_command (line 5696)
- tui_gateway/methods_complete.py uses skill_commands_provider=lambda: get_skill_commands() for autocomplete
- gateway/relay/command_manifest.py references Discord command tree slash commands at line 4
- Tests reference slash_commands module in tests/test_code_skew.py line 56

## Concepts
- skill commands
- slash commands
- command registration
- skill bundles

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_complete.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/gateway/relay/command_manifest.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_code_skew.py`

_Importance: 5 · Confidence: 1_
