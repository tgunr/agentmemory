---
type: CommandRun
title: Searched for allow_permanent=False usage across codebase
description: grep in ~/.hermes/hermes-agent agent tools gateway approval directories
resource: agentmemory://observation/obs_mxuydgfj_8f1a11ef1cb6
tags: ["allow_permanent", "approval system", "permission gates", "commandrun"]
timestamp: 2026-12-19T21:52:27.247084+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched for allow_permanent=False usage across the hermes-agent codebase to understand where permanent approval is disabled. The search found usage across approval, gateway, tools, and agent modules, indicating allow_permanent=False is a common pattern for suppressing the "always allow" option in dangerous operation prompts.

## Facts
- Command searched Python files for allow_permanent=False patterns, excluding tests
- Found matches in 8 files: agent/transports/codex_app_server_session.py:742, tools/terminal_tool.py:1318, tools/builtin/files/guards.py:345, gateway/platforms/base.py:2675, gateway/platforms/api_server.py:101, approval/gate.py (lines 754, 756, 1161, 1238), approval/prompt.py (lines 26, 34, 230, 368), approval/write_approval.py:247
- Command completed successfully with exit code 0 and status ok
- allow_permanent=False is used to hide the "always" option in approval prompts

## Concepts
- allow_permanent
- approval system
- permission gates

## Files
- `agent/transports/codex_app_server_session.py`
- `tools/terminal_tool.py`
- `tools/builtin/files/guards.py`
- `gateway/platforms/base.py`
- `gateway/platforms/api_server.py`
- `approval/gate.py`
- `approval/prompt.py`
- `approval/write_approval.py`

_Importance: 5 · Confidence: 1_
