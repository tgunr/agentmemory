---
type: Search
title: grep for approval/guard/dangerous keywords in methods_tools.py
description: Searched tui_gateway/methods_tools.py for approval and danger-related logic
resource: agentmemory://observation/obs_mufdo7qm_98075e6db712
tags: ["dangerous command detection", "approval flow", "tool execution guards", "search"]
timestamp: 2026-09-24T10:17:17.609745+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A grep of methods_tools.py revealed where dangerous command detection is wired into tool execution: approval.detect_dangerous_command is invoked and dangerous commands are blocked with error 4005. A separate flow-polling path persists approved tokens per profile. No check_all_guards reference was found.

## Facts
- Line 1487: docstring mentions polling a flow returning status pending|approved|error, with approved persisting tokens per profile
- Line 1739: returns error 4005 blocked (hardline) with hardline_desc, advising use of agent for dangerous commands
- Line 1740: calls approval.detect_dangerous_command(cmd)
- Line 1741: checks is_dangerous flag
- Line 1742: returns error 4005 blocked with desc, advising use of agent for dangerous commands

## Concepts
- dangerous command detection
- approval flow
- tool execution guards

## Files
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
