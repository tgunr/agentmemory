---
type: discovery
title: Loaded Hermes slash-command dispatch skill
description: Skill guidance for fixing Hermes quick command dispatch and autocomplete issues
resource: agentmemory://observation/obs_mtfzm4sb_eaa8edc519f1
tags: ["Hermes slash commands", "quick_commands", "dispatch configuration type exec alias", "SlashCommandCompleter autocomplete", "Hermes profiles config.yaml", "shell quoting and argv dispatch", "discovery"]
timestamp: 2026-08-30T15:51:49.687587+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The agent loaded the hermes-slash-command-dispatch skill to diagnose Hermes slash-command failures. The skill explains that invalid quick_command types and profile-specific config are common dispatch causes, while autocomplete omission is a separate visibility issue involving skill or plugin command registration. This guidance is relevant for debugging commands such as /optimize, /classify, /route, /action, and /am.

## Facts
- Skill name is hermes-slash-command-dispatch, version 1.0.0, author Hermes Agent, MIT license, platforms macos and linux.
- The skill addresses two failure classes: empty-argument dispatch bugs and slash commands that run but are missing from the autocomplete popover.
- quick_commands entries support only type exec and type alias; type slash is invalid and causes unsupported type errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py.
- Valid fixes are type exec for shell commands or type alias for redirects to another slash command; args_hint and description are optional metadata.
- Each Hermes profile has its own config.yaml under ~/.hermes/profiles/<name>/config.yaml, so a quick_command defined in one profile may be missing in another profile such as develop.
- Autocomplete uses complete.slash to SlashCommandCompleter in hermes_cli/commands.py and get_skill_commands(), which reads skill bundles, skill commands, plugin commands, and built-in COMMANDS but does not read quick_commands.
- command.dispatch reads quick_commands, so an unregistered quick_command can still execute when typed even though it is not offered in the popover.
- The skill description also notes that popover omission can stem from a stale backend process or missing skill command registration.
- The returned skill content was truncated in the observation after the description of command.dispatch and commands.catalog.

## Concepts
- Hermes slash commands
- quick_commands
- dispatch configuration type exec alias
- SlashCommandCompleter autocomplete
- Hermes profiles config.yaml
- shell quoting and argv dispatch

_Importance: 4 · Confidence: 1_
