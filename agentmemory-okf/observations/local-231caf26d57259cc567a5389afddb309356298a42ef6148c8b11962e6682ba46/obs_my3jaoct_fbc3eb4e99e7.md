---
type: Error
title: execute_code blocked in unattended cron session
description: Cron task attempted to read email triage state files via Python
resource: agentmemory://observation/obs_my3jaoct_fbc3eb4e99e7
tags: ["execute_code sandbox restriction", "cron unattended execution approval", "approvals.cron_mode", "error"]
timestamp: 2026-12-25T22:00:18.893833+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 5
confidence: 1
---
# Summary

A Python execute_code call was blocked in an unattended cron session because it would run arbitrary local code without user approval. The code attempted to read six email triage state files from /Users/davec/.hermes/ using hermes_tools.read_file. The system advised using normal read_file tools instead or explicitly trusting the cron profile via approvals.cron_mode.

## Facts
- Tool: execute_code, task_id: cron:4146a8cc1cca:366eeeeb4a2b4547910c9a84d5169a71
- Blocked because execute_code runs arbitrary local Python without user approval in unattended cron sessions
- Suggested fix: use normal read_file tools or set approvals.cron_mode: approve for trusted cron profile
- Attempted file paths: /Users/davec/.hermes/cron/email-inbox-triage.state.json, /Users/davec/.hermes/cron/email-triage-state.json, /Users/davec/.hermes/email-triage-state.json, /Users/davec/.hermes/mail-triage-state.json, /Users/davec/.hermes/cron/email-triage-lastrun, /Users/davec/.hermes/cron/inbox_triage_lastrun
- Code did not run; duration_seconds: 0, tool_calls_made: 0

## Concepts
- execute_code sandbox restriction
- cron unattended execution approval
- approvals.cron_mode

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/cron/email-triage-state.json`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/cron/email-triage-lastrun`
- `/Users/davec/.hermes/cron/inbox_triage_lastrun`

_Importance: 5 · Confidence: 1_
