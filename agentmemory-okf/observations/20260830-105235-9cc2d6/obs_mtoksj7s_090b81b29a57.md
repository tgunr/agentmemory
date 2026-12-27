---
type: FileRead
title: Read command dispatch logic in TUI gateway methods
description: lines 455-535 of methods_tools.py covering quick commands, plugins, and skill commands
resource: agentmemory://observation/obs_mtoksj7s_090b81b29a57
tags: ["command dispatch", "quick commands", "plugin commands", "skill commands", "subprocess execution", "shell argument substitution", "fileread"]
timestamp: 2026-09-05T16:06:49.657143+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Read a section of the TUI gateway methods file implementing command dispatch stages. The code covers quick command argument substitution, execution of quick commands with subprocess and redaction, plugin command handling, and profile-bound skill command detection. This is read-only inspection of existing dispatch logic with no changes made.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- _substitute_quick_command_args expands $1 and $@ placeholders using shlex.quote with an unbalanced-quote fallback to whole-prompt semantics
- _dispatch_quick handles quick commands: type "exec" runs via subprocess.run(shell=True) with a sanitized env, output redacted and capped at 4000 chars; type "alias" returns the target
- _dispatch_plugin resolves plugin command handlers via hermes_cli.plugins and returns plugin output envelopes
- _is_profile_skill_command temporarily overrides HERMES_HOME using the session's profile_home to check whether /base is a skill command
- Command resolution uses hermes_cli.commands.resolve_command and returns canonical name, description, and category
- A secret value at line 524 was redacted in the tool output as [REDACTED_SECRET]

## Concepts
- command dispatch
- quick commands
- plugin commands
- skill commands
- subprocess execution
- shell argument substitution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
