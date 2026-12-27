---
type: FileRead
title: Read SKILL.md slash-command dispatch bug fix (lines 71-145)
description: hermes-slash-command-dispatch skill: three dispatch paths + quote-nesting pitfall
resource: agentmemory://observation/obs_mt4j57nn_9b0f5295f4ad
tags: ["slash command dispatch", "argument substitution", "shlex.quote", "quote-nesting pitfall", "fileread"]
timestamp: 2026-08-22T15:25:18.465117+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

Read the middle section of the slash-command dispatch skill documenting a bug where $1/$@ placeholders expand to nothing across three dispatch paths. It details the naive substitution pitfall caused by config quoting styles and prescribes replacing whole quoted forms before bare placeholders, plus verification steps.

## Facts
- File: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- Three dispatch paths need the fix: CLI path, subprocess.run(shell=True) path, and tui_gateway/methods_tools.py desktop WebSocket dispatch.
- Core bug: $1/$@ expand to nothing in the shell unless substituted before execution.
- Fix: substitute $1/$@ with shlex.quote(user_args), where user_args = cmd_original[len(base_cmd):].strip().
- tui_gateway/methods_tools.py uses helper _substitute_quick_command_args(cmd, arg), called by command.dispatch handler.
- Quote-nesting pitfall: config typically wraps $1 in quotes ("$1"); naive replace leaves surrounding quotes, passing literal single quotes to the script.
- Correct substitution order: replace '"$1"', '"$@"', "'$1'", "'$@'" first, then bare $1 and $@.
- Verification: restart gateway, test end-to-end, and direct script test (optimize.py "test prompt here").

## Concepts
- slash command dispatch
- argument substitution
- shlex.quote
- quote-nesting pitfall

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
