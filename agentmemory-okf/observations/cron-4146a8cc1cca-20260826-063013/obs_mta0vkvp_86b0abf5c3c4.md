---
type: Error
title: execute_code blocked for mail triage state update
description: Attempted Python write to /Users/davec/.hermes/mail-triage-state.json was blocked by a security policy
resource: agentmemory://observation/obs_mta0vkvp_86b0abf5c3c4
tags: ["execute_code security restriction", "cron approvals policy", "mail triage state file", "headless IMAP (imaplib, Gmail app password)", "IMAP SINCE search / internal date filtering", "error"]
timestamp: 2026-08-26T11:40:33.011159+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 6
confidence: 1
---
# Summary

An attempt to record the 2026-08-26 mail-triage run by writing updated JSON state was blocked before execution, because execute_code is treated as arbitrary local Python that bypasses approval checks in unattended cron runs. The triage result itself was "no_priority_mail" (zero new messages since 2026-08-25T16:19:59Z), so the only consequence is that the state file's last_run_utc was not advanced and the next run will re-scan that window.

## Facts
- Tool execute_code returned: "BLOCKED: execute_code runs arbitrary local Python (including subprocess calls that bypass shell-string approval checks). Cron jobs run without a user present to approve it."
- Suggested remedy: use normal tools instead, or set approvals.cron_mode: approve only if this cron profile is intentionally trusted.
- tool_calls_made = 0 and duration_seconds = 0, so no state file write occurred; mail-triage-state.json remains unchanged.
- The intended update would have set last_run_utc to 2026-08-26T11:40:33Z with prev_last_run_utc 2026-08-25T16:19:59Z, new_since_last_run 0, priority_matches 0, result "no_priority_mail", and notes that SINCE 25-Aug-2026 on INBOX and [Gmail]/All Mail returned 0 messages.
- Source context: headless IMAP via imaplib to imap.gmail.com for davec@polymicro.net using a Gmail app password from ~/.config/himalaya/config.toml; iCloud (davec@icloud.com) and neesee@mac.com not checked for lack of headless IMAP credentials.

## Concepts
- execute_code security restriction
- cron approvals policy
- mail triage state file
- headless IMAP (imaplib, Gmail app password)
- IMAP SINCE search / internal date filtering

## Files
- `/Users/davec/.hermes/mail-triage-state.json`
- `~/.config/himalaya/config.toml`

_Importance: 6 · Confidence: 1_
