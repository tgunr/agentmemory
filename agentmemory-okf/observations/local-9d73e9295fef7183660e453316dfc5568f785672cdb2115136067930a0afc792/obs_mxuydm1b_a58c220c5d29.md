---
type: FileRead
title: Read terminal_tool.py lines 1300-1324 command approval logic
description: Inspecting terminal tool approval/guard implementation in Hermes agent
resource: agentmemory://observation/obs_mxuydm1b_a58c220c5d29
tags: ["terminal tool command approval", "command guards", "gateway approval", "_Rejected/_ApprovalVerdict pattern", "fileread"]
timestamp: 2026-12-19T21:52:34.511802+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 2
confidence: 1
---
# Summary

An agent read a section of the Hermes agent terminal tool source to understand its command approval and guard logic. The snippet covers how commands are checked against preconfirmed and all guards, and how denials or pending gateway approvals are surfaced. This matters for understanding safety/permission behavior when running shell commands.

## Facts
- Read 25 lines (offset 1300, limit 25) of /home/davec/.hermes/hermes-agent/tools/terminal_tool.py; file has 2000 total lines and is 100838 bytes.
- Code shows a command execution guard function with a Raises :class:`_Rejected` docstring for denied or gateway-pending commands.
- Uses _docker_has_host_access(config) to set has_host_access, then either _check_preconfirmed_guards (when force) or _check_all_guards; returns _ApprovalVerdict(approved_run=True) if approved.
- When not approved and status is pending_approval (gateway ask mode), raises _Rejected with an error JSON containing status, approval_pending, command, description, pattern_key, smart_denied, and allow_permanent fields.
- Otherwise constructs a denial message: "Command denied: {desc}. Use the approval prompt to allow it, or rephrase the command."

## Concepts
- terminal tool command approval
- command guards
- gateway approval
- _Rejected/_ApprovalVerdict pattern

## Files
- `/home/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 2 · Confidence: 1_
