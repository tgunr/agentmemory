---
type: Error
title: skill_manage failed: missing 'action' field
description: Post-tool-call observation of a failed string-replace skill operation
resource: agentmemory://observation/obs_mu6z3usb_10ec36c2ad95
tags: ["skill_manage", "quick command argument substitution", "dispatch code paths", "error"]
timestamp: 2026-09-18T13:07:23.670342+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 3
confidence: 1
---
# Summary

A skill_manage call attempted to update documentation describing how quick command argument substitution is wired across cli.py, gateway/run_inbound.py, and tui_gateway/methods_tools.py, but the call failed because operation entries lacked a required 'action' field. No files were modified. The intended changes would have corrected file-path references and clarified that substitution logic lives once in hermes_cli/quick_command_args.py.

## Facts
- Tool: skill_manage; result: error "operations[0] needs an 'action'", success: false
- Operations attempted to patch documentation about quick command $1/$@ argument substitution across three dispatch paths
- Dispatch paths referenced: cli.py, gateway/run_inbound.py (formerly gateway/run.py), tui_gateway/methods_tools.py
- Shared substitution helper: hermes_cli/quick_command_args.py (substitute_quick_command_args)
- Operations tried to rename gateway/run.py references to gateway/run_inbound.py and update fix instructions

## Concepts
- skill_manage
- quick command argument substitution
- dispatch code paths

## Files
- `cli.py`
- `gateway/run_inbound.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`
- `hermes_cli/quick_command_args.py`

_Importance: 3 · Confidence: 1_
