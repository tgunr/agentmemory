---
type: Error
title: execute_code blocked in unattended cron session
description: Cron task attempted arbitrary Python with subprocess/curl calls
resource: agentmemory://observation/obs_mxwga1cg_3c23aa1d36d7
tags: ["execute_code", "cron unattended session", "shell approval checks", "arbitrary Python execution", "error"]
timestamp: 2026-12-20T23:01:26.992839+00:00
source: agentmemory
session_id: local-c36081752970089c9872546d5bf0ef470267936876f60fb5687e3f7baabdde63
importance: 5
confidence: 1
---
# Summary

An execute_code call in a cron task was blocked before execution because it attempts arbitrary local Python with subprocess calls that bypass shell-string approval checks. The code intended to fetch weather data from wttr.in and IP information from ipinfo.io using curl, but made zero tool calls and never ran in the unattended session.

## Facts
- Tool: execute_code, call ID: call_a41487e61d71, task: cron:579965e2d62f:965217954ab448c9bca31e809b9b9f1b
- Status: error, is_error: true, duration_ms: 47, tool_calls_made: 0, duration_seconds: 0
- Blocked reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks; cron jobs run unattended without user present to approve
- Attempted code: imported hermes_tools.terminal and ran curl to wttr.in/?format=j1 and ipinfo.io/json via shell pipeline
- Resolution guidance: use normal tools instead, or set approvals.cron_mode: approve only if this cron profile is intentionally trusted

## Concepts
- execute_code
- cron unattended session
- shell approval checks
- arbitrary Python execution

_Importance: 5 · Confidence: 1_
