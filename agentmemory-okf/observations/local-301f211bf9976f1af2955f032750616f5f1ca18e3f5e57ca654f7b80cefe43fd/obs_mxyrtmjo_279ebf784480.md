---
type: Error
title: execute_code blocked in unattended cron session
description: Python code attempting terminal access via hermes_tools was rejected
resource: agentmemory://observation/obs_mxyrtmjo_279ebf784480
tags: ["execute_code", "cron unattended session", "shell approval bypass", "approvals.cron_mode", "error"]
timestamp: 2026-12-22T14:00:09.060901+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 5
confidence: 1
---
# Summary

An execute_code tool call was blocked because it attempts arbitrary local Python execution with subprocess access in an unattended cron session. The system rejects such calls when no user is present to approve them, advising use of normal tools or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool name: execute_code; tool_call_id: call_0278d4f9017c47a89d9539d5707709c8
- Task ID: cron:a9b330e497a5:4cf19a76c317435c8b99f6b4851fbc1c; turn involves cron profile
- Blocked code: from hermes_tools import terminal; print(terminal('command -v gws; date; hostname'))
- Reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve, so the code did not run (duration_seconds: 0, tool_calls_made: 0)
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted

## Concepts
- execute_code
- cron unattended session
- shell approval bypass
- approvals.cron_mode

_Importance: 5 · Confidence: 1_
