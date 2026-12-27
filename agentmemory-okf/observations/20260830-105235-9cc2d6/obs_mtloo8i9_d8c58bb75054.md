---
type: Observation
title: Loaded Hermes slash-command dispatch skill
description: Skill covers quick_commands dispatch failures and autocomplete popover visibility
resource: agentmemory://observation/obs_mtloo8i9_d8c58bb75054
tags: ["hermes slash-command dispatch", "quick_commands", "CLI config profiles", "SlashCommandCompleter", "shlex shell quoting", "skill command registration", "observation"]
timestamp: 2026-09-03T15:32:09.101240+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The agent loaded a Hermes skill documenting slash-command dispatch failures. The key causes are an invalid quick_command type of slash, missing quick_commands in a profile config, and autocomplete visibility problems because the completer does not read quick_commands. Correcting the type, adding the command to every relevant profile, and registering it as a skill command addresses both runtime dispatch and popover display.

## Facts
- Skill hermes-slash-command-dispatch version 1.0.0 by Hermes Agent, license MIT, platforms macos and linux.
- Purpose is to fix Hermes slash commands with empty-argument dispatch bugs and commands that run but are missing from the autocomplete popover due to stale backend or missing skill command registration.
- quick_commands type accepts only exec and alias; type slash is invalid and causes unsupported type errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py.
- Fix invalid entries by setting type exec for shell commands or type alias for redirects to another slash command; args_hint and description are optional metadata.
- quick_commands are profile-specific in each profile config yaml under the Hermes profiles directory; a command missing in one profile config is unavailable there even if present in another.
- Autocomplete uses complete.slash and SlashCommandCompleter in hermes_cli/commands.py via get_skill_commands, reading skill bundles, skill commands, plugin commands, and the built-in COMMANDS registry but not quick_commands.
- command.dispatch reads quick_commands, so a quick command can run without appearing in the popover; registration as a skill command is needed for autocomplete visibility.
- Errors such as No prompt with usage text indicate the script received empty argv, while literal quote characters indicate shell quoting or shlex handling problems.

## Concepts
- hermes slash-command dispatch
- quick_commands
- CLI config profiles
- SlashCommandCompleter
- shlex shell quoting
- skill command registration

_Importance: 4 · Confidence: 1_
