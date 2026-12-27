---
type: Error
title: execute_code blocked in unattended cron session
description: Python code reading /tmp JSON files was rejected before running
resource: agentmemory://observation/obs_my3cvelh_bbb4a9108494
tags: ["execute_code blocking", "cron unattended execution", "shell-string approval checks", "approvals.cron_mode", "error"]
timestamp: 2026-12-25T19:00:28.709984+00:00
source: agentmemory
session_id: local-d866d8c6c1b946f21dc06d4e7c18355d871abdf7ab7536cb6b17a7f437703ec3
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook captured an error where execute_code was blocked in an unattended cron session. The code attempted to inspect JSON files in /tmp for default and gmail accounts but never ran because the system prohibits arbitrary local Python execution without user approval in cron contexts. This matters because it enforces safety around shell-string bypass and requires explicit trust configuration for automated cron profiles.

## Facts
- Tool name: execute_code, duration_ms: 35, status: error, is_error: true
- Task ID: cron:4146a8cc1cca:590ac544fde24e6599d7d4d3aadcc13e
- Tool call ID: call_e4854d12b7f3cc2054cd9630
- Blocked reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve execution
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted
- Intended code: load /tmp/h_default.json and /tmp/h_gmail.json, print type, length, and first element for each account
- Referenced files: /tmp/h_default.json, /tmp/h_gmail.json

## Concepts
- execute_code blocking
- cron unattended execution
- shell-string approval checks
- approvals.cron_mode

## Files
- `/tmp/h_default.json`
- `/tmp/h_gmail.json`

_Importance: 5 · Confidence: 1_
