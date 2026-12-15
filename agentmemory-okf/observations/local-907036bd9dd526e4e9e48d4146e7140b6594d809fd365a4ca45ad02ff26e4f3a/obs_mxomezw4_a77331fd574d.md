---
type: discovery
title: Inspect Hermes Email Triage State and Cron Files
description: Reviewing state files to understand email triage history and current status
resource: agentmemory://observation/obs_mxomezw4_a77331fd574d
tags: ["email triage", "cron job state", "IMAP connectivity", "watermark tracking", "email classification", "discovery"]
timestamp: 2026-12-15T11:31:06.676024+00:00
source: agentmemory
session_id: local-907036bd9dd526e4e9e48d4146e7140b6594d809fd365a4ca45ad02ff26e4f3a
importance: 5
confidence: 1
---
# Summary

The user executed a command to dump the contents of several state and watermark files related to the Hermes email triage cron job. This reveals the current operational status, the last processed message IDs, and identified issues with IMAP connectivity and local Mail.app access.

## Facts
- The latest triage run occurred on 2026-12-15T11:01:27Z (UTC).
- The system checks multiple accounts: iCloud (davec@mac.com) and Gmail (davec@carltontc.com).
- Recent emails scanned include a Substack newsletter and a USAA deposit alert, both classified as "reference/noise".
- A "DEGRADED" status is noted in mail-triage-state.json due to Mail.app local store read-only access and Himalaya IMAP hanging.
- State is tracked via various files in ~/.hermes/ and ~/.hermes/cron/.

## Concepts
- email triage
- cron job state
- IMAP connectivity
- watermark tracking
- email classification

## Files
- `~/.hermes/email-triage-lastrun.txt`
- `~/.hermes/cron/email-triage-lastrun`
- `~/.hermes/cron/inbox_triage_lastrun`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/mail-triage-state.json`

_Importance: 5 · Confidence: 1_
