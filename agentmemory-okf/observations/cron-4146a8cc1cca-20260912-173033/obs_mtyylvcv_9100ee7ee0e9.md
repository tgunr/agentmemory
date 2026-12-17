---
type: Error
title: execute_code execution blocked
description: Attempt to run shell command via Python subprocess
resource: agentmemory://observation/obs_mtyylvcv_9100ee7ee0e9
tags: ["security policy", "subprocess bypass", "tool restrictions", "error"]
timestamp: 2026-09-12T22:31:15.192790+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_173033
importance: 5
confidence: 1
---
# Summary

An attempt to execute a terminal command through a Python subprocess within the `execute_code` tool was intercepted by security constraints. This prevents bypassing shell-string approval checks and potential unapproved cron job execution.

## Facts
- The user attempted to use `execute_code` to run `himalaya envelope list` via `hermes_tools.terminal`
- The action was blocked by a security policy preventing arbitrary local Python subprocess calls
- Error message suggests using normal tools or adjusting `approvals.cron_mode`

## Concepts
- security policy
- subprocess bypass
- tool restrictions

_Importance: 5 · Confidence: 1_
