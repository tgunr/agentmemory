---
type: Error
title: execute_code blocked in unattended cron session
description: Python code attempting shell commands rejected by security policy
resource: agentmemory://observation/obs_mxwga0xj_4ebdf7f061ba
tags: ["execute_code sandbox restriction", "cron unattended session security", "subprocess approval bypass", "error"]
timestamp: 2026-12-20T23:01:26.455846+00:00
source: agentmemory
session_id: local-c36081752970089c9872546d5bf0ef470267936876f60fb5687e3f7baabdde63
importance: 5
confidence: 1
---
# Summary

A Python code execution via execute_code was blocked by the system's security policy because it runs in an unattended cron session where no user is present to approve subprocess calls. The code attempted to inspect the local filesystem for Hermes/GWS configuration files and directories but was rejected before execution. The system recommends using normal tools or explicitly approving the cron profile if it is intentionally trusted.

## Facts
- Tool: execute_code, call ID: call_4d104d772dd5, task ID: cron:579965e2d62f:965217954ab448c9bca31e809b9b9f1b
- Blocked because execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve, so the code did not run (tool_calls_made: 0, duration_seconds: 0)
- Attempted code inspected local filesystem for gws, ~/.config/gws, ~/.hermes/cron, ~/.config, ~/.hermes, and ~/.hermes/config.yaml
- System advises using normal tools instead, or setting approvals.cron_mode: approve only if the cron profile is intentionally trusted
- Duration: 2530ms, turn ID: local-c36081752970089c9872546d5bf0ef470267936876f60fb5687e3f7baabdde63

## Concepts
- execute_code sandbox restriction
- cron unattended session security
- subprocess approval bypass

## Files
- `~/.hermes/config.yaml`
- `~/.config/gws`
- `~/.hermes/cron`

_Importance: 5 · Confidence: 1_
