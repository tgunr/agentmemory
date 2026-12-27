---
type: Search
title: Found quick_commands dispatch bug and Hermes patch details
description: Search of ~/.hermes for quick_commands returned 50 matches across config, skills, and memory
resource: agentmemory://observation/obs_mta4vlf6_a02b36a75b32
tags: ["Hermes agent quick_commands", "slash command dispatch", "shell argument substitution $1 $@", "shlex quoting and nested quotes", "create_subprocess_shell", "process_command", "config.yaml quick_commands", "git branch patch workflow", "search"]
timestamp: 2026-08-26T13:32:32.176108+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 6
confidence: 1
---
# Summary

A search for quick_commands across the Hermes home directory surfaced 50 matches documenting a known bug where slash-command arguments are not substituted into configured exec commands. The findings identify three dispatch paths that all need patching, a quoting edge case, and the local branch and commit containing the fix.

## Facts
- Search for quick_commands in /Users/davec/.hermes returned total_count 50, with matches in MEMORY.md, config.yaml, scripts/am.py, the hermes-slash-command-dispatch skill, and its reference docs.
- Hermes quick_commands supports only type exec and alias; type slash is not accepted, and a slash command can hit any of three dispatch paths depending on invocation (desktop app, TUI, CLI).
- All three quick_commands type exec dispatch paths pass the exec_cmd string verbatim without substituting $1/$@ with user args, so all three must be patched; anchors include create_subprocess_shell near quick_commands (~line 17928) and process_command near quick_commands (~lines 12328-12357).
- A naive exec_cmd.replace("$1", shlex.quote(user_args)) breaks when the config wraps $1 in double quotes, producing nested quotes; quoted nesting is covered in references/quote-nesting-repro.md.
- Local branch tg-main based on origin/main carries commit 5dd05917, the quick_commands $1/$@ dispatch fix that is not upstream; updates.parked_branch_strategy is update_in_place so hermes update merges instead of resetting hard.
- Git alias tgpush is push --force-with-lease tg tg-main:main, pushing to the fork.

## Concepts
- Hermes agent quick_commands
- slash command dispatch
- shell argument substitution $1 $@
- shlex quoting and nested quotes
- create_subprocess_shell
- process_command
- config.yaml quick_commands
- git branch patch workflow

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/scripts/am.py`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/quote-nesting-repro.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/dispatch-paths.md`
- `/Users/davec/.hermes/skills/productivity/uv-printing/SKILL.md`

_Importance: 6 · Confidence: 1_
