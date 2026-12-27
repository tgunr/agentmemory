---
type: Error
title: execute_code blocked in cron session while persisting mail triage state
description: Unattended cron job attempted arbitrary Python file writes; tool denied
resource: agentmemory://observation/obs_my1pxw6v_4ef0cd2f2839
tags: ["cron approval policy", "execute_code restriction", "mail triage state persistence", "unattended session safety", "error"]
timestamp: 2026-12-24T15:30:47.479776+00:00
source: agentmemory
session_id: local-8ff5275efd6afdd33f3c3aea068c4458902f2ee1f00694a88f70fc198f60589c
importance: 5
confidence: 1
---
# Summary

An unattended mail-triage cron job attempted to persist its run state via execute_code, which writes ~/.hermes/mail-triage-state.json and ~/.hermes/email-triage-lastrun.txt. The platform blocked the call because arbitrary Python execution bypasses shell approval checks and no user is present in cron sessions. The triage findings themselves (GCP billing past due, VoIP.ms low balance) were computed but the state persistence did not occur; normal file-writing tools should be used instead.

## Facts
- Tool: execute_code, invoked in cron task cron:4146a8cc1cca with task_id 4789a3059ff54baaa8e43515ecc1a4fa
- Blocked because execute_code runs arbitrary local Python (including subprocess) and cron jobs have no user present to approve
- Intended to copy ~/.hermes/mail-triage-state.json to backup ~/.hermes/mail-triage-state.json.bak-20261224
- Intended to write JSON state to ~/.hermes/mail-triage-state.json with last_run_utc 2026-12-24T15:30:00Z and prev_last_run_utc 2026-12-24T13:30:00Z
- State captured mail triage for iCloud (default, davec@mac.com) and Gmail (davec@carltontc.com) accounts, newest IDs default 370164 and gmail 114994
- Surfaced items: gmail 114993 GCP billing past due/invalid payment (action required), gmail 114990 VoIP.ms low balance $9.21
- Intended to write ~/.hermes/email-triage-lastrun.txt with timestamp 2026-12-24T15:30:00Z
- No files were written; no mutations performed (no send/delete/archive/label/drafts)
- Error directs using normal tools instead, or setting approvals.cron_mode: approve for trusted cron profiles

## Concepts
- cron approval policy
- execute_code restriction
- mail triage state persistence
- unattended session safety

## Files
- `~/.hermes/mail-triage-state.json`
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
