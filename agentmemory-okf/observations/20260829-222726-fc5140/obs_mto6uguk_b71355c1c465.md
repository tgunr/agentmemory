---
type: Error
title: SKILL.md patch failed - old_string not found
description: skill_manage patch on hermes-slash-command-dispatch
resource: agentmemory://observation/obs_mto6uguk_b71355c1c465
tags: ["skill patching", "slash command dispatch", "tui_gateway", "shlex quoting", "launchctl kickstart", "hermes-slash-command-dispatch", "error"]
timestamp: 2026-09-05T09:36:25.288286+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A patch to SKILL.md for the hermes-slash-command-dispatch skill failed because the old_string did not match the current file content. The file already contains abbreviated summary text at lines 252-258 rather than the detailed four-bug list the patch expected. The skill documents crashes in tui_gateway/methods_tools.py command.dispatch exec branch and references four diagnostic documents for slash-command dispatch issues.

## Facts
- skill_manage patch operation on SKILL.md for skill "hermes-slash-command-dispatch" failed with "Could not find a match for old_string in the file"
- File content at lines 252-264 shows abbreviated summary text instead of the detailed bug list expected by the old_string
- Referenced documents: references/dispatch-paths.md, references/quote-nesting-repro.md, references/autocomplete-visibility.md, references/internal-error.md
- Gateway requires launchctl kickstart of ai.hermes.gateway after patching tui_gateway/methods_tools.py
- Documented bugs: NameError on _substitute_quick_command_args, subprocess.TimeoutExpired on cold Ollama load, ValueError from shlex.split on unbalanced quotes, _dispatch_quick not calling substitution helper (root cause of /classify error: No prompt argument)

## Concepts
- skill patching
- slash command dispatch
- tui_gateway
- shlex quoting
- launchctl kickstart
- hermes-slash-command-dispatch

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
