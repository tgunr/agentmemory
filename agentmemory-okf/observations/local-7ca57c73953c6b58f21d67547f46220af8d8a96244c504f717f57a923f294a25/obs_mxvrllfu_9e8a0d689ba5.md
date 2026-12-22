---
type: Error
title: execute_code blocked for unattended cron Python execution
description: post_tool_call hook, code attempted to write email triage state JSON files
resource: agentmemory://observation/obs_mxvrllfu_9e8a0d689ba5
tags: ["execute_code sandbox restriction", "cron unattended execution policy", "email triage state management", "himalaya IMAP client", "error"]
timestamp: 2026-12-20T11:30:35.848196+00:00
source: agentmemory
session_id: local-7ca57c73953c6b58f21d67547f46220af8d8a96244c504f717f57a923f294a25
importance: 5
confidence: 1
---
# Summary

An execute_code call was blocked by security policy because it runs arbitrary local Python in an unattended cron session where no user is present to approve subprocess calls. The code intended to persist email triage state for two IMAP accounts (iCloud and Gmail) checked via himalaya v2.1.0, recording that no new messages required action. The operation did not execute.

## Facts
- Tool execute_code was blocked with error: BLOCKED - arbitrary local Python not allowed in unattended cron sessions
- Code attempted to write /Users/davec/.hermes/cron/email-triage-state.json and /Users/davec/.hermes/cron/email-inbox-triage.state.json
- State tracked last_run 2026-12-20T05:30:00-06:00, himalaya IMAP v2.1.0, accounts iCloud davec@mac.com and gmail davec@carltontc.com
- highest_id_seen_default: 369776, highest_id_seen_gmail: 114794, 0 messages qualified/matched
- Error message suggests setting approvals.cron_mode to approve if cron profile is intentionally trusted
- 0 tool calls made, 0 seconds duration, code did not run

## Concepts
- execute_code sandbox restriction
- cron unattended execution policy
- email triage state management
- himalaya IMAP client

## Files
- `/Users/davec/.hermes/cron/email-triage-state.json`
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 5 · Confidence: 1_
