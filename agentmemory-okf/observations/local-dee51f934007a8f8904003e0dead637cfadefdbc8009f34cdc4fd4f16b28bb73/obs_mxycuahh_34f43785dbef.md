---
type: Error
title: execute_code blocked in unattended cron session
description: Python script to parse account logs was rejected by security policy
resource: agentmemory://observation/obs_mxycuahh_34f43785dbef
tags: ["execute_code", "cron unattended session", "security policy / approvals.cron_mode", "Python script blocked", "error"]
timestamp: 2026-12-22T07:00:45.845933+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 5
confidence: 1
---
# Summary

A Python script intended to parse account log files and print recent rows was blocked by the execute_code security policy because cron jobs run unattended and cannot approve arbitrary local code execution. The script never ran (0 tool calls, 0 duration). The policy suggests using normal tools instead or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool: execute_code, call ID: call_22e8ae240aaf774c946510f6
- Task ID: cron:4146a8cc1cca:3eb7621715104fc8a9e1326d9027cda6
- Status: error, is_error: true, duration_ms: 392, tool_calls_made: 0
- Block reason: arbitrary local Python (including subprocess) is disallowed in unattended cron jobs without user approval
- Suggested fix: use normal tools, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted
- Blocked code parsed pipe/box-char-delimited rows from /tmp/def.txt (default) and /tmp/gm.txt (gmail)
- Code filtered rows where ID is numeric and date (column index 4) >= 2026-12-21T01:00-06:00

## Concepts
- execute_code
- cron unattended session
- security policy / approvals.cron_mode
- Python script blocked

## Files
- `/tmp/def.txt`
- `/tmp/gm.txt`

_Importance: 5 · Confidence: 1_
