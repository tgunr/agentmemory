---
type: Error
title: execute_code blocked by security policy
description: Attempted to run arbitrary Python code in an unattended cron session
resource: agentmemory://observation/obs_mxomev1c_433acb765668
tags: ["security policy", "unattended execution", "cron job restrictions", "shell-string approval", "error"]
timestamp: 2026-12-15T11:31:00.384826+00:00
source: agentmemory
session_id: local-907036bd9dd526e4e9e48d4146e7140b6594d809fd365a4ca45ad02ff26e4f3a
importance: 7
confidence: 1
---
# Summary

An attempt to run a diagnostic Python script via `execute_code` during a cron task was blocked by the system's security engine. The system prevents unattended execution of code that could bypass shell-string approval checks.

## Facts
- The tool call `execute_code` was blocked due to security restrictions regarding arbitrary local Python and subprocess calls.
- Cron jobs are restricted from running `execute_code` because they lack a user present to approve shell-string bypasses.
- The specific code attempted to inspect `~/.hermes/cron/`, find inbox/triage files, and check `himalaya` version/account info.
- Mitigation suggested: use normal tools or configure `approvals.cron_mode`.

## Concepts
- security policy
- unattended execution
- cron job restrictions
- shell-string approval

## Files
- `~/.hermes/cron/`

_Importance: 7 · Confidence: 1_
