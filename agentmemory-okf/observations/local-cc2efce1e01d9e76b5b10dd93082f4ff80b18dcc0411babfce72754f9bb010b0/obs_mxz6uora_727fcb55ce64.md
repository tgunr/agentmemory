---
type: Error
title: execute_code blocked in unattended cron session
description: Cron task attempted to run Python subprocess to read email via himalaya CLI
resource: agentmemory://observation/obs_mxz6uora_727fcb55ce64
tags: ["code execution sandboxing", "cron unattended execution approval", "himalaya email CLI", "HTML sanitization", "error"]
timestamp: 2026-12-22T21:00:52.822797+00:00
source: agentmemory
session_id: local-cc2efce1e01d9e76b5b10dd93082f4ff80b18dcc0411babfce72754f9bb010b0
importance: 5
confidence: 1
---
# Summary

An unattended cron task attempted to execute Python code via execute_code to read and sanitize an email message using the himalaya CLI. The execution was blocked by policy because arbitrary local Python with subprocess calls can bypass shell-string approval checks, and cron jobs lack a user present to approve them. No code ran; the agent should use normal tools instead or explicitly approve the cron profile.

## Facts
- Tool: execute_code, task_id: cron:4146a8cc1cca:260a1e1ddc8f4b37b1d3a99b78517c34, duration: 89 ms
- Blocked because execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks
- Cron jobs run without a user present to approve, so the code did not run
- Attempted code: read himalaya message for account "default" message id 369972, strip style/script tags, convert HTML to plain text, print first 2500 chars
- Suggested remediation: use normal tools or set approvals.cron_mode: approve only if the cron profile is intentionally trusted

## Concepts
- code execution sandboxing
- cron unattended execution approval
- himalaya email CLI
- HTML sanitization

_Importance: 5 · Confidence: 1_
