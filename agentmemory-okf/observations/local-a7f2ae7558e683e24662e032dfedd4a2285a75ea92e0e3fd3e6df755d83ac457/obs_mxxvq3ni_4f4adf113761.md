---
type: Error
title: execute_code blocked in unattended cron session
description: Cron job task_id cron:579965e2d62f:130e2d402e9747f18101f12fa91f6221
resource: agentmemory://observation/obs_mxxvq3ni_4f4adf113761
tags: ["code execution blocking", "cron unattended session", "security approval", "gcalcli", "hermes_tools", "error"]
timestamp: 2026-12-21T23:01:36.894641+00:00
source: agentmemory
session_id: local-a7f2ae7558e683e24662e032dfedd4a2285a75ea92e0e3fd3e6df755d83ac457
importance: 4
confidence: 1
---
# Summary

The execute_code tool was blocked by the system because it runs arbitrary local Python, including subprocess calls that bypass shell-string approval checks. Since cron jobs run without a user present to approve them, the code—which intended to probe for calendar CLI tools (gws, gcalcli, khal) and list configuration directories—did not execute. The observation highlights a security boundary for unattended automation sessions.

## Facts
- Tool name: execute_code; status: error; is_error: true
- Error reason: arbitrary local Python with subprocess calls is blocked in unattended cron sessions
- Blocked code attempted to check for gws, gcalcli, khal binaries and list ~/.config/gcalcli* and ~/.hermes/skills
- duration_ms: 1890; duration_seconds: 0; tool_calls_made: 0 (code never ran)
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve if the cron profile is intentionally trusted

## Concepts
- code execution blocking
- cron unattended session
- security approval
- gcalcli
- hermes_tools

## Files
- `~/.config/gcalcli*`
- `~/.hermes/skills`

_Importance: 4 · Confidence: 1_
