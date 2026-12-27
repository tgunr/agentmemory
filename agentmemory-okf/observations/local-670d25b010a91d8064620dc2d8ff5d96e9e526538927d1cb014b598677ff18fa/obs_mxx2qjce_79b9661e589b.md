---
type: Error
title: execute_code blocked in unattended cron session
description: Himalaya CLI invocation rejected by security policy
resource: agentmemory://observation/obs_mxx2qjce_79b9661e589b
tags: ["execute_code security policy", "cron unattended execution", "shell command approval", "Himalaya CLI", "subprocess execution restriction", "error"]
timestamp: 2026-12-21T09:30:08.366662+00:00
source: agentmemory
session_id: local-670d25b010a91d8064620dc2d8ff5d96e9e526538927d1cb014b598677ff18fa
importance: 5
confidence: 1
---
# Summary

An unattended cron session attempted to run arbitrary Python via execute_code to invoke the Himalaya CLI for version checking and envelope listing. The security policy blocked it because execute_code permits subprocess calls that bypass shell-string approval checks, and no user is present in cron to approve them. The system advised using normal tools instead or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool execute_code was called with Python code invoking /opt/homebrew/bin/himalaya --version and envelope list commands
- Execution was blocked because cron jobs run without a user present to approve subprocess calls
- Error message references approvals.cron_mode configuration as an opt-in for trusted cron profiles
- is_error: true, status: error, duration_ms: 26, tool_calls_made: 0
- Task ID: cron:4146a8cc1cca:a7080c9253f94a86b07240b8396f31f4

## Concepts
- execute_code security policy
- cron unattended execution
- shell command approval
- Himalaya CLI
- subprocess execution restriction

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
