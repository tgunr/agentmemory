---
type: CommandRun
title: Check himalaya configuration and last run time
description: Verifying email client availability and execution history
resource: agentmemory://observation/obs_mtvpsjf9_94f5f9561a54
tags: ["IMAP", "SMTP", "email client", "himalaya", "commandrun"]
timestamp: 2026-09-10T16:01:11.239236+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_110050
importance: 3
confidence: 1
---
# Summary

The command checks if the himalaya email client is available and inspects its account configuration. It also retrieves the timestamp of the last email-triage run from a local state file to establish execution frequency.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- himalaya is configured with IMAP and SMTP backends
- The last execution of the email-triage script was 2026-09-10T15:32:32Z

## Concepts
- IMAP
- SMTP
- email client
- himalaya

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 3 · Confidence: 1_
