---
type: CommandRun
title: Git diff reveals hermes binary resolution fix in gateway/run.py
description: Reviewing changes to _resolve_hermes_bin() against origin/main
resource: agentmemory://observation/obs_munxr3az_0ee597c63852
tags: ["hermes binary resolution", "subprocess module probe", "PATH shadowing vulnerability", "commandrun"]
timestamp: 2026-09-30T10:01:33.559630+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 7
confidence: 1
---
# Summary

A git diff shows that _resolve_hermes_bin() in gateway/run.py now probes whether hermes_cli is importable in an isolated subprocess before using the module argv. This prevents ModuleNotFoundError for source installs reached through the .hermes/bin/hermes launcher, while maintaining protection against PATH-shadowing attacks described in issue #111569.

## Facts
- Modified file: gateway/run.py
- Function changed: _resolve_hermes_bin()
- Added subprocess probe: runs sys.executable -I -c "import hermes_cli" to verify module reachability in a fresh interpreter
- Fallback path: imports runtime_command from hermes_cli._launchers and returns runtime_command(Path(__file__).resolve().parents[1]) when probe fails
- Reason: source installs via .hermes/bin/hermes launcher import hermes_cli in-process but cannot re-derive path in fresh -m child (ModuleNotFoundError)
- References issue #111569 regarding PATH-first lookup allowing attacker-planted hermes to shadow running install
- Mirrors hermes_cli.kanban_db_dispatch._module_hermes_argv

## Concepts
- hermes binary resolution
- subprocess module probe
- PATH shadowing vulnerability

## Files
- `gateway/run.py`

_Importance: 7 · Confidence: 1_
