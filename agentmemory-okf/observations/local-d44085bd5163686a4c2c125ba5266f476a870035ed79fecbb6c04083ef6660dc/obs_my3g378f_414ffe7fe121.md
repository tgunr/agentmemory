---
type: Error
title: execute_code blocked in unattended cron session
description: Python script to parse email log file was rejected by cron approval policy
resource: agentmemory://observation/obs_my3g378f_414ffe7fe121
tags: ["execute_code sandbox restriction", "cron unattended execution approval", "terminal output log parsing", "approvals.cron_mode", "error"]
timestamp: 2026-12-25T20:30:31.263437+00:00
source: agentmemory
session_id: local-d44085bd5163686a4c2c125ba5266f476a870035ed79fecbb6c04083ef6660dc
importance: 4
confidence: 1
---
# Summary

An execute_code call was blocked because it runs arbitrary local Python, which is disallowed in unattended cron sessions where no user is present to approve it. The code intended to read a terminal-output log file, parse email entries by account and date, and print recent messages. The system returned an error with zero tool calls made, advising use of normal tools or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool: execute_code, task_id: cron:4146a8cc1cca:f381fa9b7c9149b5babac8c1b4dd44fa
- Error: BLOCKED - arbitrary local Python not allowed without user approval in cron/unattended mode
- Code attempted to parse /Users/davec/.hermes/cache/terminal-output/out-1798230620-29161-b230.log
- Script split log sections by header regex and extracted email rows with date filtering since 2026-12-24T14:30:00-06:00
- duration_ms: 42, tool_calls_made: 0, duration_seconds: 0
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve for trusted cron profile

## Concepts
- execute_code sandbox restriction
- cron unattended execution approval
- terminal output log parsing
- approvals.cron_mode

## Files
- `/Users/davec/.hermes/cache/terminal-output/out-1798230620-29161-b230.log`

_Importance: 4 · Confidence: 1_
