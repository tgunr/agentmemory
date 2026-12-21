---
type: Search
title: Quick commands and slash command architecture discovered
description: Searched Hermes agent codebase for quick_commands, $1, $@, slash command patterns
resource: agentmemory://observation/obs_mtbytkzm_309a49010b8e
tags: ["quick commands", "slash command processing", "placeholder substitution $1 $@", "search"]
timestamp: 2026-08-27T20:18:32.934566+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent codebase to understand the quick commands and slash command system. Found that quick_commands are configured in a config dict, support $1/$@ placeholder substitution with shell quoting, are processed in cli.py bypassing the agent loop, and are listed in the CLI when no query is given. The mechanism spans tui_gateway/methods_tools.py and cli.py.

## Facts
- Search across /Users/davec/.hermes/hermes-agent returned 80 matches in *.{ts,js,py,yaml,yml,md} files
- _substitute_quick_command_args in tui_gateway/methods_tools.py line 14 replaces $1/$@ with shell-quoted args; $1 = whole arg as one argument, $@ = each word as own argument
- CLI processes quick commands at cli.py lines 12525-12558: checks base_cmd against config quick_commands, bypasses agent loop, substitutes placeholders via shlex.quote
- CLI lists configured quick commands at lines 9412-9415 when no query is provided
- Slash command detection at cli.py line 4792 returns True if text looks like a slash command, not a file path
- Quick commands discovered via _load_cfg().get("quick_commands", {}) in methods_tools.py lines 328 and 463

## Concepts
- quick commands
- slash command processing
- placeholder substitution $1 $@

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_search.py`

_Importance: 5 · Confidence: 1_
