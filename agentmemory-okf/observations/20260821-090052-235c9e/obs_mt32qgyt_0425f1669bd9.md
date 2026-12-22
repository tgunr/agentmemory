---
type: FileRead
title: /route dispatch via quick_commands not cli.py
description: Read cli-dispatch.md reference doc on Hermes command routing
resource: agentmemory://observation/obs_mt32qgyt_0425f1669bd9
tags: ["quick_commands", "slash command dispatch", "Hermes TUI gateway", "fileread"]
timestamp: 2026-08-21T14:58:10.654913+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read the cli-dispatch.md reference file documenting how the /route slash command is dispatched in this Hermes environment. The actual path is quick_commands in config.yaml → gateway commands.catalog → slash.exec RPC, not a cli.py process_command branch. The old documentation describing a cli.py branch was aspirational and never implemented; /route is advisory and does not apply the model directly.

## Facts
- /route <prompt> is dispatched via quick_commands in config.yaml, not cli.py::process_command
- config.yaml maps route to: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1" with type exec
- Gateway commands.catalog RPC handler exposes quick_commands under "User commands" bucket
- Chat UI createSlashHandler.ts matches /route against catalog.canon and dispatches via slash.exec RPC
- cli.py has no process_command branch for /route; quick_commands dispatch happens at gateway/chat level
- Command uses quoted "$1" so shell expansion handles prompt arguments including metacharacters
- /route is advisory only; model switching requires follow-up /model command
- Old cli-dispatch.md described aspirational cli.py::process_command branch that was never implemented

## Concepts
- quick_commands
- slash command dispatch
- Hermes TUI gateway

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md`

_Importance: 4 · Confidence: 1_
