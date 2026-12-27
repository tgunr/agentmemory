---
type: FileRead
title: Hermes slash-command dispatch paths reference
description: Three dispatch paths all pass exec_cmd verbatim without substituting $1/$@
resource: agentmemory://observation/obs_mto6pidm_f05a131d190d
tags: ["slash command dispatch", "quick_commands exec", "shlex.quote substitution", "subprocess shell injection", "fileread"]
timestamp: 2026-09-05T09:32:33.990277+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

Read the dispatch-paths reference documenting how Hermes slash commands flow through three dispatch paths (gateway HTTP/WS, CLI direct, desktop WebSocket). All three share the same bug: the configured exec_cmd is passed verbatim to the shell without substituting $1/$@ with user args, requiring shlex.quote-based substitution before each shell call.

## Facts
- Path 1 Gateway HTTP/WS: gateway/run.py ~line 17928, create_subprocess_shell(exec_cmd,...), args from event.get_command_args()
- Path 2 CLI direct: cli.py ~lines 12328-12357, subprocess.run(exec_cmd, shell=True), args from cmd_original[len(base_cmd):]
- Path 3 Desktop WS: tui_gateway/methods_tools.py ~lines 14-30 and 464-466, command.dispatch handler runs qc command raw
- All three read quick_commands.<name>.command from ~/.hermes/config.yaml with type "exec"
- Bug: exec_cmd passed verbatim; $1/$@ expand to empty in shell
- Fix: substitute user args via shlex.quote before shell call in each path
- Path 3 has helper _substitute_quick_command_args available to call

## Concepts
- slash command dispatch
- quick_commands exec
- shlex.quote substitution
- subprocess shell injection

## Files
- `references/dispatch-paths.md`

_Importance: 4 · Confidence: 1_
