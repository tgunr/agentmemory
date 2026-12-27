---
type: CommandRun
title: Git local branch file existence and server.py imports inspection
description: Ran in /Users/davec/.hermes/hermes-agent to compare HEAD vs local branch files
resource: agentmemory://observation/obs_muf7pp1h_963cf9d7ae01
tags: ["git branch file comparison", "Python module imports", "get_hermes_home path resolution", "commandrun"]
timestamp: 2026-09-24T07:30:28.991550+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal command compared file existence between HEAD and the local branch for nine specific files, finding four missing on local (quick_command_args.py, contracts/common.py, gateway-contract.generated.ts, gateway-contract.openrpc.json). It then inspected tui_gateway/server.py imports and get_hermes_home usage, revealing the file imports contextlib, json, and pathlib.Path, and calls get_hermes_home() at module level and multiple runtime locations for path construction.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- hermes_cli/quick_command_args.py: MISSING on local branch
- cli.py: exists on local branch
- gateway/run_inbound.py: exists on local branch
- tui_gateway/methods_tools.py: exists on local branch
- tui_gateway/server.py: exists on local branch
- tui_gateway/contracts/common.py: MISSING on local branch
- ui-tui/src/components/appChrome.tsx: exists on local branch
- apps/shared/src/gateway-contract.generated.ts: MISSING on local branch
- apps/shared/src/gateway-contract.openrpc.json: MISSING on local branch
- git checkout local --dry-run output showed git checkout help text, not file overwrite info
- tui_gateway/server.py line 3 imports contextlib, line 9 imports json, line 19 imports Path from pathlib
- tui_gateway/server.py line 26 imports get_hermes_home, get_hermes_home_override, get_process_hermes_home, profile_name_for_home
- tui_gateway/server.py line 50 sets _hermes_home = _HERMES_HOME_AT_IMPORT = get_hermes_home()
- tui_gateway/server.py uses get_hermes_home() at lines 220, 1206, 1990, 3086, 3170

## Concepts
- git branch file comparison
- Python module imports
- get_hermes_home path resolution

## Files
- `tui_gateway/server.py`
- `hermes_cli/quick_command_args.py`
- `cli.py`
- `gateway/run_inbound.py`
- `tui_gateway/methods_tools.py`
- `tui_gateway/contracts/common.py`
- `ui-tui/src/components/appChrome.tsx`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`

_Importance: 5 · Confidence: 1_
