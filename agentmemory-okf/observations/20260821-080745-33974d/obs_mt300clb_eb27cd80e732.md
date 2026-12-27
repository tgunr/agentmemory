---
type: file_edit
title: Update /route dispatch documentation to reflect quick_commands path
description: Patched cli-dispatch.md to correct stale cli.py process_command description
resource: agentmemory://observation/obs_mt300clb_eb27cd80e732
tags: ["slash command dispatch", "quick_commands", "config.yaml", "RPC handler", "documentation correction", "file_edit"]
timestamp: 2026-08-21T13:41:52.697382+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A patch operation updated the /route dispatch documentation to correct a stale description. The old version described a cli.py::process_command branch that shells out to router.py via argv, which was never implemented in this environment. The new version documents the real working path: quick_commands in config.yaml → commands.catalog RPC → slash.exec RPC → shell execution. This matters because it aligns documentation with the actual gateway/chat-level dispatch architecture.

## Facts
- File patched: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md
- Previous doc claimed /route dispatches via cli.py::process_command branch using subprocess.run with argv list
- Actual path: quick_commands in config.yaml defines route command as python3 ... router.py "$1" with type: exec
- Gateway commands.catalog RPC reads quick_commands and exposes them under "User commands" bucket
- Chat UI createSlashHandler.ts matches /route against catalog.canon and dispatches via slash.exec RPC
- CLI handler has no special process_command branch for /route; quick_commands dispatch happens at gateway/chat level
- /route is advisory and does not apply the model; follow-up /model command is required to switch

## Concepts
- slash command dispatch
- quick_commands
- config.yaml
- RPC handler
- documentation correction

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md`

_Importance: 4 · Confidence: 1_
