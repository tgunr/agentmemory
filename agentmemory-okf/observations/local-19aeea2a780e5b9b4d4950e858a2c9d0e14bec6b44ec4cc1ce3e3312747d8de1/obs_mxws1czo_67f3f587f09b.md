---
type: Error
title: execute_code blocked in unattended cron session
description: Python script using himalaya CLI to search email envelopes was rejected
resource: agentmemory://observation/obs_mxws1czo_67f3f587f09b
tags: ["execute_code security restriction", "cron unattended execution approval", "himalaya email CLI", "subprocess sandbox bypass", "error"]
timestamp: 2026-12-21T04:30:37.572319+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 5
confidence: 1
---
# Summary

An execute_code call was blocked by policy because it would run arbitrary local Python with subprocess in an unattended cron session where no user is present to approve it. The script sought to query the himalaya email CLI for envelope data across two accounts. The system advised using normal tools instead or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool name: execute_code; status: error; is_error: true; duration_ms: 103
- Block reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve arbitrary code execution
- Blocked code intended to search himalaya email envelopes for accounts "default" and "gmail" after 2026-12-19
- Himalaya binary path referenced: /opt/homebrew/bin/himalaya
- Task ID: cron:4146a8cc1cca:218a9ed98260403092a46d69fd7c271e

## Concepts
- execute_code security restriction
- cron unattended execution approval
- himalaya email CLI
- subprocess sandbox bypass

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
