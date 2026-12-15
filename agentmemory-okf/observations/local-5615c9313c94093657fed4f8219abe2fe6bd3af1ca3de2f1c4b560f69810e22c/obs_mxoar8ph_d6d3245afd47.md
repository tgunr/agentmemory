---
type: Error
title: execute_code blocked by security policy
description: Attempted arbitrary Python execution in a cron session
resource: agentmemory://observation/obs_mxoar8ph_d6d3245afd47
tags: ["security policy", "unattended execution", "cron job security", "subprocess bypass", "approvals.cron_mode", "error"]
timestamp: 2026-12-15T06:04:42.581602+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 7
confidence: 1
---
# Summary

An attempt to run a Python snippet using `hermes_tools.terminal` via `execute_code` failed. The system security layer blocked the execution to prevent unauthorized subprocess calls during unattended cron sessions.

## Facts
- The tool `execute_code` was blocked because it allows arbitrary local Python and subprocess calls.
- The error is triggered by the automated nature of cron jobs which bypass shell-string approval checks.
- Security policy requires setting `approvals.cron_mode` for intentional trust or using standard tools instead.

## Concepts
- security policy
- unattended execution
- cron job security
- subprocess bypass
- approvals.cron_mode

_Importance: 7 · Confidence: 1_
