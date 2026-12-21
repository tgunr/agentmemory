---
type: CommandRun
title: Git diff stat and status show repository changes
description: Ran git diff --stat and git status --porcelain in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muf7wwyt_cac23c6752ff
tags: ["git diff", "git status", "version control", "commandrun"]
timestamp: 2026-09-24T07:36:05.860274+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

A terminal command executed git diff --stat and git status --porcelain in the hermes-agent repository. The output shows 8 modified files with mostly additions across gateway contract definitions, CLI code, the gateway server, and TUI components, plus 2 new untracked files related to quick command arguments.

## Facts
- 8 tracked files modified with 141 insertions and 1 deletion
- apps/shared/src/gateway-contract.openrpc.json: 48 insertions
- tui_gateway/server.py: 47 insertions
- ui-tui/src/components/appChrome.tsx: 17 insertions
- tui_gateway/methods_tools.py: 14 insertions, 1 deletion
- apps/shared/src/gateway-contract.generated.ts: 4 insertions
- cli.py: 4 insertions
- tui_gateway/contracts/common.py: 6 insertions
- gateway/run_inbound.py: 2 insertions
- 2 untracked files: hermes_cli/quick_command_args.py and tests/hermes_cli/test_quick_command_args.py
- Exit code 0

## Concepts
- git diff
- git status
- version control

## Files
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `cli.py`
- `gateway/run_inbound.py`
- `tui_gateway/contracts/common.py`
- `tui_gateway/methods_tools.py`
- `tui_gateway/server.py`
- `ui-tui/src/components/appChrome.tsx`
- `hermes_cli/quick_command_args.py`
- `tests/hermes_cli/test_quick_command_args.py`

_Importance: 3 · Confidence: 1_
