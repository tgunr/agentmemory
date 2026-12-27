---
type: Error
title: execute_code blocked in unattended api_server session
description: post_tool_call hook, task api-60cb742706742e28
resource: agentmemory://observation/obs_mxyjql4s_20aad05cdf93
tags: ["execute_code", "unattended mode", "approval policy", "hermes_tools", "code execution sandboxing", "error"]
timestamp: 2026-12-22T10:13:50.332960+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 5
confidence: 1
---
# Summary

The execute_code tool was rejected by the session's approval policy because the platform runs unattended on api_server and no user is present to approve arbitrary local Python execution. The code had intended to use hermes_tools.search_files to find "PopClip" references in /home/davec/.hermes, but it never executed. Normal tools or explicit unattended_mode approval are required instead.

## Facts
- Tool execute_code (call_62dd84a1db867ac2e9899ce7) was blocked with is_error=true after 72ms
- Block reason: arbitrary local Python execution is disallowed on unattended platform api_server with no user present to approve
- Attempted code imported hermes_tools and searched for pattern "PopClip" in content under /home/davec/.hermes with limit 30
- Tool output confirms zero tool calls made and code did not run

## Concepts
- execute_code
- unattended mode
- approval policy
- hermes_tools
- code execution sandboxing

## Files
- `/home/davec/.hermes`

_Importance: 5 · Confidence: 1_
