---
type: FileRead
title: Read email triage state: headless IMAP read backend missing
description: State file documents why cron email triage could not execute and what fix is required
resource: agentmemory://observation/obs_mtbmewru_5b97e909a019
tags: ["himalaya email CLI", "IMAP read backend", "SMTP send-only account", "apple-mcp macOS Mail GUI", "headless cron", "email-inbox-triage skill", "Gmail API integration", "backend configuration error", "fileread"]
timestamp: 2026-08-27T14:31:12.993440+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_093011
importance: 7
confidence: 1
---
# Summary

The agent read the persistent email-triage state and found that a headless cron run (run 7) failed because no account has an IMAP read backend: davec@polymicro.net only has SMTP send via himalaya, and the real inboxes (iCloud, Google, neesee@mac.com) are reachable only through the GUI-dependent apple-mcp. This matters because triage is blocked until a headless read source is added; the agent correctly avoided apple-mcp per the skill pitfall and reported the explanation instead of staying silent.

## Facts
- State file /Users/davec/.hermes/email-triage-state.json last run 2026-08-27T08:35:38-05:00 (run 7, headless cron)
- Source line: himalaya (headless IMAP) is the READ backend, but it is ABSENT; apple-mcp (macOS Mail GUI) is unsuitable for headless cron
- Accounts: davec@polymicro.net (himalaya send-only 'Backup System', no IMAP read backend), iCloud, Google, neesee@mac.com (all three only via apple-mcp GUI)
- himalaya v1.1.0 verified: davec@polymicro.net has only SMTP send backend; 'himalaya envelope list' fails with 'backend configuration for this functionality is not set'
- Newest unread at run was 2026-07-29T08:04:53-05:00; unread_sampled 0; triage could not execute
- Per email-inbox-triage skill, must use headless source (IMAP via himalaya or Gmail API), NOT apple-mcp which hangs on locked/no-GUI sessions
- Required fix: add himalaya IMAP read backends (or Gmail API integration) for real accounts, then re-run; apple-mcp was deliberately not attempted because it would hang
- Explanation was delivered to user (not [SILENT])

## Concepts
- himalaya email CLI
- IMAP read backend
- SMTP send-only account
- apple-mcp macOS Mail GUI
- headless cron
- email-inbox-triage skill
- Gmail API integration
- backend configuration error

## Files
- `/Users/davec/.hermes/email-triage-state.json`

_Importance: 7 · Confidence: 1_
