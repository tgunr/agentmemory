---
type: Search
title: Search finds _substitute_quick_command_args scope and NameError issue in tui_gateway
description: Searched for quick command dispatch and NameError patterns across tui_gateway directory
resource: agentmemory://observation/obs_mtfamonq_ac28c49fa790
tags: ["Python NameError", "module scope rebinding", "quick command argument substitution", "tui_gateway", "search"]
timestamp: 2026-08-30T04:12:25.042344+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The search located the _substitute_quick_command_args definition in methods_tools.py and documentation of a NameError bug where the function is rebound into server.py's globals at install time, making it inaccessible as a bare name in other scopes. The code works around this by explicitly importing the function from tui_gateway.methods_tools before calling it in subprocess.run for quick command execution. This reveals a cross-module scope coupling issue in the quick command dispatch path.

## Facts
- Pattern matched def _substitute_quick_command_args(cmd: str, arg: str) -> str at methods_tools.py line 14
- Comment at methods_tools.py lines 511-515 explains the function is NOT in scope as a bare name because it is rebound onto server.py globals at install time via method_ctx
- Referencing _substitute_quick_command_args as a bare name raises NameError and causes the desktop to show a bare "internal error" on every quick command
- Line 516 explicitly imports from tui_gateway.methods_tools import _substitute_quick_command_args to work around the scope issue
- Line 518 calls _substitute_quick_command_args(qc.get("command", ""), arg) inside subprocess.run with shell=True
- Total 19 matches found; only methods_tools.py shown in output

## Concepts
- Python NameError
- module scope rebinding
- quick command argument substitution
- tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
