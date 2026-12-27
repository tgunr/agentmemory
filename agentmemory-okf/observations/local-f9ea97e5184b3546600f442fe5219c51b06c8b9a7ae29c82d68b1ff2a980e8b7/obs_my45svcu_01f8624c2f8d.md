---
type: Error
title: execute_code blocked in unattended cron session
description: Security policy prevented Python code from reading triage email JSON files
resource: agentmemory://observation/obs_my45svcu_01f8624c2f8d
tags: ["security policy / code execution sandboxing", "unattended cron automation", "approvals.cron_mode", "ポリシーによるコード実行ブロック", "error"]
timestamp: 2026-12-26T08:30:19.326977+00:00
source: agentmemory
session_id: local-f9ea97e5184b3546600f442fe5219c51b06c8b9a7ae29c82d68b1ff2a980e8b7
importance: 5
confidence: 1
---
# Summary

A Python script intended to summarize triaged email envelopes from icloud and gmail JSON files was blocked by a security policy. The policy prohibits execute_code in unattended cron sessions because it can run arbitrary local Python and subprocess calls that bypass shell-string approval checks. The user must use normal file-reading tools or explicitly approve the cron profile to proceed.

## Facts
- Tool execute_code was called with Python to read /tmp/triage/icloud.json and /tmp/triage/gmail.json and print envelope summaries
- Execution was BLOCKED because arbitrary local Python (including subprocess calls) is disallowed in unattended cron jobs without user approval
- Error suggests using normal tools instead or setting approvals.cron_mode: approve if the cron profile is intentionally trusted
- task_id: cron:4146a8cc1cca:169a447a6f92495e8c7a1b55b00d8bc0; tool_call_id: call_948fbf16f9da2c77d13b3b7c; duration_ms: 32
- tool_calls_made: 0; user_summary states code did not run

## Concepts
- security policy / code execution sandboxing
- unattended cron automation
- approvals.cron_mode
- ポリシーによるコード実行ブロック

## Files
- `/tmp/triage/icloud.json`
- `/tmp/triage/gmail.json`

_Importance: 5 · Confidence: 1_
