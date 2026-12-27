---
type: Search
title: Session search found NameError in quick command dispatch
description: Searched for /optimize internal error quick command slash dispatch traceback
resource: agentmemory://observation/obs_mtfam4jr_31b29731d160
tags: ["quick command dispatch", "NameError", "internal error", "command.dispatch handler", "slash commands", "search"]
timestamp: 2026-08-30T04:11:58.981038+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A session search surfaced a prior incident where quick slash commands (/classify, /route, /optimize) were broken due to a NameError for '_substitute_quick_command_args', causing the gateway to return bare internal errors. The issue was resolved by restarting and verifying the command.dispatch handler code path. The search examined Hermes config files for quick command wiring.

## Facts
- Session ID: 20260829_191803_7233ac, model: tencent/hy3:free, source: desktop
- Error: NameError: name '_substitute_quick_command_args' is not defined, affecting type: exec quick commands (/classify, /route, /optimize)
- Gateway returns a bare internal error; traceback recorded in errors.log
- Fix verified by confirming gateway process restarted and directly exercising the command.dispatch handler
- Config files checked: ~/.hermes/config.yaml and ~/.hermes/profiles/*/config.yaml for quick_commands, route, classify, optimize

## Concepts
- quick command dispatch
- NameError
- internal error
- command.dispatch handler
- slash commands

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 5 · Confidence: 1_
