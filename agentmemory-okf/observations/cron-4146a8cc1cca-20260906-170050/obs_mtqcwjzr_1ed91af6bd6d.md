---
type: Error
title: Cron-mode execute_code blocked: arbitrary local Python not permitted
description: Attempt to batch-read Himalaya email messages via hermes_tools.terminal was denied
resource: agentmemory://observation/obs_mtqcwjzr_1ed91af6bd6d
tags: ["cron mode execution restrictions", "execute_code approval bypass", "himalaya email CLI", "tool call blocked", "cron 模式执行限制", "error"]
timestamp: 2026-09-06T22:01:32.720720+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_170050
importance: 4
confidence: 1
---
# Summary

During a cron-triggered run, the agent tried to use execute_code to invoke the himalaya CLI through hermes_tools.terminal for ten message IDs, but the hook blocked it because execute_code permits arbitrary Python/subprocess bypassing shell-string approval checks. Nothing was executed, so the emails were not read. Future attempts in this unapproved cron context must use the normal terminal tool directly (or explicitly opt in via approvals.cron_mode: approve if the profile is trusted).

## Facts
- Tool call used execute_code to import hermes_tools.terminal and shell out with "himalaya message show --account default {mid}" for 10 message IDs.
- Message IDs requested: 112093, 112092, 112091, 112090, 112085, 112084, 112082, 112081, 112080, 112079.
- Script printed each message's first ~1800 chars to bound output size, with fastmail/himalaya CLI formatting around each ID.
- Result status: error with "BLOCKED" — execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks.
- tool_calls_made: 0, duration_seconds: 0 — no code executed.
- Workaround message: cron jobs run without a user present to approve; use normal tools instead, or set approvals.cron_mode: approve only if the cron profile is intentionally trusted.

## Concepts
- cron mode execution restrictions
- execute_code approval bypass
- himalaya email CLI
- tool call blocked
- cron 模式执行限制

_Importance: 4 · Confidence: 1_
