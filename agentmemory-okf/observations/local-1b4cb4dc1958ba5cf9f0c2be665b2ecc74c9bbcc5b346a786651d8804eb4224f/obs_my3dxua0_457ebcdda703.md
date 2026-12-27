---
type: Error
title: execute_code blocked in unattended cron session
description: Cron task attempted Python subprocess to search email via himalaya CLI
resource: agentmemory://observation/obs_my3dxua0_457ebcdda703
tags: ["cron job approval", "execute_code sandbox restriction", "himalaya email CLI", "subprocess execution policy", "error"]
timestamp: 2026-12-25T19:30:21.960347+00:00
source: agentmemory
session_id: local-1b4cb4dc1958ba5cf9f0c2be665b2ecc74c9bbcc5b346a786651d8804eb4224f
importance: 4
confidence: 1
---
# Summary

An unattended cron session attempted to execute Python code that would shell out to the himalaya CLI to search email envelopes across two accounts. The execute_code tool blocked the operation because cron jobs run without a user present to approve subprocess calls, and the code made zero tool calls before being rejected. The system recommends using normal tools instead or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool execute_code returned is_error: true with status error; duration_ms 40
- Block reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks; cron jobs run without a user present to approve
- Task ID: cron:4146a8cc1cca:ca2cc835d3634130a499582fa1e39739; tool_call_id: call_cd53033152657571c8d31cfe
- Blocked code intended to run himalaya envelope search for accounts "default" and "gmail", mailbox INBOX, limit 200, JSON output, filter after 2026-12-23
- No code executed: tool_calls_made 0, duration_seconds 0; user_summary states code is not allowed in unattended session
- Suggested remediation: use normal tools instead, or set approvals.cron_mode to approve only if this cron profile is intentionally trusted

## Concepts
- cron job approval
- execute_code sandbox restriction
- himalaya email CLI
- subprocess execution policy

_Importance: 4 · Confidence: 1_
