---
type: Error
title: execute_code blocked by cron approval policy
description: Arbitrary Python/subprocess execution denied during unattended cron run
resource: agentmemory://observation/obs_mtolo16r_63c9fbb4aa99
tags: ["execute_code sandbox approval", "cron_mode approval policy", "Himalaya email CLI", "envelope list JSON parsing", "subprocess bypass of shell approvals", "error"]
timestamp: 2026-09-05T16:31:19.291145+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_113036
importance: 6
confidence: 1
---
# Summary

The agent attempted to run a Python snippet via execute_code that shells out to `himalaya envelope list --account default --format json` for two dates to inspect mail envelopes. The call was blocked outright by the cron approval policy because execute_code enables arbitrary local Python and subprocess calls that sidestep shell-approval checks. The mail inspection must be redone using normal shell or MCP tools rather than execute_code.

## Facts
- Hook post_tool_call, tool execute_code; status error, 0 tool calls made.
- BLOCKED: execute_code runs arbitrary local Python, including subprocess calls that bypass shell-string approval checks.
- Block message states cron jobs run without a user present to approve, so arbitrary execution is denied.
- Remediation offered: use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted.
- Intended task: list Himalaya envelopes for account 'default' on dates 2026-09-05 and 2026-09-06 in JSON format via subprocess.
- Script also referenced last_run = 2026-09-05T16:02:00+00:00 for filtering recent mail.

## Concepts
- execute_code sandbox approval
- cron_mode approval policy
- Himalaya email CLI
- envelope list JSON parsing
- subprocess bypass of shell approvals

_Importance: 6 · Confidence: 1_
