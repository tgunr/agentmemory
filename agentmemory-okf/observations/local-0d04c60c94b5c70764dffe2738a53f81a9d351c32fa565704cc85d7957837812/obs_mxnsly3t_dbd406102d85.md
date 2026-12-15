---
type: discovery
title: Inspect Hermes email triage cron job states
description: Investigating email triage history and job configuration
resource: agentmemory://observation/obs_mxnsly3t_dbd406102d85
tags: ["headless IMAP", "cron job state management", "email triage logic", "credential management", "discovery"]
timestamp: 2026-12-14T21:36:42.473459+00:00
source: agentmemory
session_id: local-0d04c60c94b5c70764dffe2738a53f81a9d351c32fa565704cc85d7957837812
importance: 5
confidence: 1
---
# Summary

The user executed a command to inspect multiple state files and job configurations related to email triage. The output reveals that the current cron setup only has access to specific technical email accounts and is missing credentials for primary personal/managerial accounts (iCloud, Google personal), limiting its effectiveness.

## Facts
- Current email triage state files found in ~/.hermes/cron/ and ~/.hermes/
- Job `davec@polymicro.net` uses headless IMAP (imaplib) via Gmail app password from ~/.config/himalaya/config.toml
- Triage logic identifies "priority matches" based on criteria: "needs a reply today", "from manager or family", etc.
- Current scope is limited to 'Backup System' alias; iCloud and personal Google accounts are unchecked due to lack of headless IMAP credentials
- A baseline was established on 2026-08-29; most unread mail identified as "bulk noise" (newsletters)

## Concepts
- headless IMAP
- cron job state management
- email triage logic
- credential management

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/email-triage-lastrun`
- `~/.hermes/cron/inbox_triage_lastrun`
- `~/.hermes/email-triage-lastrun.txt`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/mail-triage-state.json`
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
