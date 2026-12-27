---
type: Error
title: execute_code blocked in unattended cron session
description: Cron job attempting Himalaya email search was blocked for security reasons
resource: agentmemory://observation/obs_my22sf72_8e90dfff0499
tags: ["execute_code", "cron job unattended session", "security approval", "himalaya email search", "error"]
timestamp: 2026-12-24T21:30:27.182833+00:00
source: agentmemory
session_id: local-7e28686b95292eae7dd4ef05982f6e9b4c6106bac2b7cb7ebfe716d6e9fe785d
importance: 5
confidence: 1
---
# Summary

An unattended cron job attempted to execute arbitrary Python via execute_code to search Himalaya email envelopes across two accounts. The execution was blocked by security policy because cron sessions lack a user present to approve subprocess calls, and the code did not run. The system advises using normal tools or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool execute_code was called but returned error status; is_error: true
- Blocked because execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve execution, so the code did not run
- Attempted code searched Himalaya email envelopes for accounts "default" and "gmail" after 2026-12-22 using terminal subprocess
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted
- Tool call ID: call_0d5ba838789645dfb6da878f; Task ID: cron:4146a8cc1cca:854f4ef05464483fb010f34cb3e1a13a
- Duration: 33ms; no tool calls were made

## Concepts
- execute_code
- cron job unattended session
- security approval
- himalaya email search

_Importance: 5 · Confidence: 1_
