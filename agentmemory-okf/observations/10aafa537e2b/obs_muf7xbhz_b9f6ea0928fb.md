---
type: CommandRun
title: Git status inspection in hermes-agent workspace
description: Repository is on main with a dirty working tree and uncommitted gateway/TUI/CLI changes.
resource: agentmemory://observation/obs_muf7xbhz_b9f6ea0928fb
tags: ["git status", "dirty working tree", "generated API contracts", "OpenRPC", "TUI gateway", "quick command args", "uncommitted changes", "commandrun"]
timestamp: 2026-09-24T07:36:24.690100+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The command inspected the git state of the hermes-agent repository, showing a dirty worktree on main with uncommitted edits to generated contracts, TUI gateway files, CLI, inbound gateway, and UI app chrome, plus two untracked quick-command-args files. Recent history includes TUI session cwd fixes and an API server memory provider fix. This indicates local work-in-progress changes are present and have not been committed or pushed.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent and exited 0.
- Current branch is main.
- Modified tracked files: apps/shared/src/gateway-contract.generated.ts, apps/shared/src/gateway-contract.openrpc.json, cli.py, gateway/run_inbound.py, tui_gateway/contracts/common.py, tui_gateway/methods_tools.py, tui_gateway/server.py, and ui-tui/src/components/appChrome.tsx.
- Untracked files: hermes_cli/quick_command_args.py and tests/hermes_cli/test_quick_command_args.py.
- Diffstat reports 8 files changed, 141 insertions(+), and 1 deletion(-).
- Upstream/config output showed upstream as tg/main, with branch.main.remote and branch.local.remote both reported as tg.
- Recent commits include eb8960fead fix(api_server): keep one memory provider per session across requests (#120116); 89e63583b8 test(tui_gateway): manual /compress runs under the session cwd; a28e13b6e6 fix(tui_gateway): bind the session cwd around manual /compress; 9638c87e6a chore: map xys159753@gmail.com to a1398394385 (#87187 salvage); and d9ec0bcf56 fix(relay): read segments config through the gateway's own reader, keep -z in its launch dir (#95577).

## Concepts
- git status
- dirty working tree
- generated API contracts
- OpenRPC
- TUI gateway
- quick command args
- uncommitted changes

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
