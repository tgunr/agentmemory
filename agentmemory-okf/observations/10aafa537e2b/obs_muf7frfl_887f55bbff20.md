---
type: CommandRun
title: Git state inspection of hermes-agent local branch
description: Ran git log, rev-list, merge-base, branch --contains, and status in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muf7frfl_887f55bbff20
tags: ["git branch comparison", "git working tree status", "hermes-agent repository", "commandrun"]
timestamp: 2026-09-24T07:22:45.533924+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Investigated the git state of the local branch in the hermes-agent repo to determine its relationship to main and whether a specific shell commit (cab55c2b83) had been merged. The local branch is 16 commits ahead of main but does not contain cab55c2b83, which lives on older/fix branches. The working tree is dirty with modifications across gateway, TUI, shared contract, and CLI files, plus two new untracked files related to quick command args.

## Facts
- local branch head is b41e80da52 "Merge remote-tracking branch 'origin/main' into local"
- git rev-list --left-right --count main...local shows 8678 behind / 16 ahead
- commit cab55c2b83 is NOT an ancestor of local (merge-base --is-ancestor returned NO)
- branches containing cab55c2b83: fix/gateway-profile-terminal-cwd, local-old-2026-08-02, main-old-2026-08-02
- working tree has 8 modified files and 2 untracked files
- modified: apps/shared/src/gateway-contract.generated.ts, apps/shared/src/gateway-contract.openrpc.json, cli.py, gateway/run_inbound.py, tui_gateway/contracts/common.py, tui_gateway/methods_tools.py, tui_gateway/server.py, ui-tui/src/components/appChrome.tsx
- untracked: hermes_cli/quick_command_args.py, tests/hermes_cli/test_quick_command_args.py

## Concepts
- git branch comparison
- git working tree status
- hermes-agent repository

## Files
- `/Users/davec/.hermes/hermes-agent`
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

_Importance: 5 · Confidence: 1_
