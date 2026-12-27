---
type: Error
title: execute_code blocked for unattended cron state update
description: Cron job attempted arbitrary Python execution in a session without user present
resource: agentmemory://observation/obs_my3ybnai_b36d82cc8a80
tags: ["execute_code", "cron automation", "unattended session approval", "状態ファイル更新", "error"]
timestamp: 2026-12-26T05:00:58.410180+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 4
confidence: 1
---
# Summary

The execute_code tool was blocked when an unattended cron job tried to run arbitrary Python to update email-inbox-triage state. The system rejects such execution because subprocess calls bypass shell-string approval checks and no user is present to approve them in cron context. The state update for the himalaya v2.1.0 run on 2026-12-25 at 23:00 CST did not execute.

## Facts
- Tool: execute_code; status: error; is_error: true
- Error message: BLOCKED: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks; cron jobs run without user to approve
- Task ID: cron:4146a8cc1cca:637f9bac01934cffaac668b7b6f3f44e; tool_call_id: call_ac34e539fab2688a04cbabe9
- Target file: /Users/davec/.hermes/cron/email-inbox-triage.state.json
- Code attempted to update last_run_utc, last_run_local, accounts_checked, highest_id_seen, messages_scanned_since_last_run, qualified, and note fields
- Note describes 2026-12-25 23:00 CST run via himalaya v2.1.0; scanned default and gmail INBOX plus iCloud Junk and Gmail Spam; found phishing and newsletters only, no action needed
- Suggested remediation: use normal tools instead, or set approvals.cron_mode: approve only if this cron profile is intentionally trusted
- duration_ms: 101; code did not run; tool_calls_made: 0

## Concepts
- execute_code
- cron automation
- unattended session approval
- 状態ファイル更新

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 4 · Confidence: 1_
