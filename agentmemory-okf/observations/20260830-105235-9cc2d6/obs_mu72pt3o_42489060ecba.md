---
type: Search
title: Located command dispatch, run kwargs capture, and alias expander functions
description: Searched Hermes agent gateway code for arg flow precedents
resource: agentmemory://observation/obs_mu72pt3o_42489060ecba
tags: ["command dispatch arg flow", "subprocess kwargs capture", "alias expander", "expansión de alias", "search"]
timestamp: 2026-09-18T14:48:26.769353+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Searched the Hermes agent codebase to establish precedents for argument flow in command dispatch, subprocess kwargs capture, and alias expansion. Found _dispatch_quick as the command.dispatch handler taking (rid, params, session, name, arg), _capture_run_kwargs for subprocess execution, and _hm_expand_alias_quick_command as the alias expansion pattern in run_inbound.py. These provide reference patterns for how arguments flow through command handling in this codebase.

## Facts
- tui_gateway/methods_tools.py line 491 defines _dispatch_quick(rid, params, session, name, arg) for command.dispatch stages
- tui_gateway/methods_tools.py line 172 defines _capture_run_kwargs(timeout) -> dict for subprocess capture
- tui_gateway/methods_tools.py line 878 routes pending-input built-ins to command.dispatch with name and arg parameters
- gateway/run_inbound.py line 728 defines _hm_expand_alias_quick_command(event, qcmd) alias expander, called at lines 806 and 1042

## Concepts
- command dispatch arg flow
- subprocess kwargs capture
- alias expander
- expansión de alias

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 4 · Confidence: 1_
