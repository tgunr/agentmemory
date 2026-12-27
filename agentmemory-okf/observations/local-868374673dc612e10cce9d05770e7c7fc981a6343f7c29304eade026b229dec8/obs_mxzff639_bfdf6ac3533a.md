---
type: Error
title: execute_code blocked by cron security policy
description: Post-tool-call hook after failed Python execution attempt
resource: agentmemory://observation/obs_mxzff639_bfdf6ac3533a
tags: ["execute_code sandbox", "cron unattended execution", "subprocess blocking", "shell approval checks", "himalaya email client", "error"]
timestamp: 2026-12-23T01:00:45.333974+00:00
source: agentmemory
session_id: local-868374673dc612e10cce9d05770e7c7fc981a6343f7c29304eade026b229dec8
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook recorded that execute_code was rejected by the security policy. The attempted Python script would have shell-commanded the himalaya email client to read message 369972, which bypasses shell-string approval checks. Because cron jobs run without a user present to approve, the code was not executed and no output was produced.

## Facts
- Tool execute_code was invoked with Python code attempting to run /opt/homebrew/bin/himalaya via subprocess to read email message 369972
- Execution was BLOCKED: arbitrary local Python including subprocess calls is disallowed in unattended cron sessions without user approval
- tool_calls_made: 0, duration_seconds: 0, the code did not run
- task_id: cron:4146a8cc1cca:190f83664cf2476ba4bb3aeccdbe5a80
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted

## Concepts
- execute_code sandbox
- cron unattended execution
- subprocess blocking
- shell approval checks
- himalaya email client

_Importance: 5 · Confidence: 1_
