---
type: Error
title: execute_code blocked in unattended cron session
description: Cron job attempted arbitrary Python execution and was rejected by approval policy
resource: agentmemory://observation/obs_mxwqz6si_bdc892f16a78
tags: ["execute_code sandbox", "unattended cron execution", "approvals.cron_mode", "error"]
timestamp: 2026-12-21T04:00:56.610257+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 5
confidence: 1
---
# Summary

A scheduled cron task tried to run execute_code to inspect triage JSON files under /tmp, but the sandbox rejected it because cron jobs run unattended and arbitrary Python could bypass shell-string approval checks. No code executed and no files were accessed. The system advises using standard tools instead or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool name: execute_code; task_id: cron:4146a8cc1cca:6d01773d43b74f69bec7eb1fce17e71a; tool_call_id: call_69dd90813139080b114b93e1
- Code attempted to read /tmp/triage-default.json and /tmp/triage-gmail.json and print triage data from a ~last 34h window
- Execution blocked because unattended cron jobs cannot run arbitrary local Python/subprocess without user approval
- Remediation: use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted
- Duration: 98ms; tool_calls_made: 0; status: error; is_error: true; no files were accessed

## Concepts
- execute_code sandbox
- unattended cron execution
- approvals.cron_mode

## Files
- `/tmp/triage-default.json`
- `/tmp/triage-gmail.json`

_Importance: 5 · Confidence: 1_
