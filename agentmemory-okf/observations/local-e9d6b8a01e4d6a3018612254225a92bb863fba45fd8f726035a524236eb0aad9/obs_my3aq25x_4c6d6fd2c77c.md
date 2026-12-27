---
type: Error
title: execute_code blocked in unattended cron session
description: Policy blocks arbitrary local Python execution without user approval
resource: agentmemory://observation/obs_my3aq25x_4c6d6fd2c77c
tags: ["code execution policy", "sandbox blocking", "cron unattended execution", "approvals.cron_mode", "error"]
timestamp: 2026-12-25T18:00:20.085109+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 5
confidence: 1
---
# Summary

An attempt to execute Python via execute_code in a cron/unattended session was blocked by the safety policy because it can run arbitrary local Python, including subprocess calls that bypass shell-string approval checks. The code sought to inspect JSON files in /tmp (tri_default.json and tri_gmail.json) and print entries with IDs above given thresholds. No code ran; the agent should use normal tools or explicitly approve the cron profile if trusted.

## Facts
- Tool execute_code returned status error; duration_ms 45; tool_calls_made 0
- Block reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve; unattended session disallows this code
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve only if this cron profile is intentionally trusted
- Blocked code intended to read /tmp/tri_default.json and /tmp/tri_gmail.json
- Code filtered entries by ID cutoffs: default 370216, gmail 115036
- task_id: cron:4146a8cc1cca:a2e2bc3a22d341f997a4a0c232fc8184; tool_call_id: call_747b84e74e9cbad7b49c924a

## Concepts
- code execution policy
- sandbox blocking
- cron unattended execution
- approvals.cron_mode

## Files
- `/tmp/tri_default.json`
- `/tmp/tri_gmail.json`

_Importance: 5 · Confidence: 1_
