---
type: file_write
title: Create Headless Gmail Triage Script
description: Automated IMAP inbox scanning and classification
resource: agentmemory://observation/obs_mtcs9ad5_4718fd108c58
tags: ["IMAP email triage", "headless automation", "stateful checkpointing", "credential extraction from config", "Python imaplib", "file_write"]
timestamp: 2026-08-28T10:02:34.550601+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_050043
importance: 6
confidence: 1
---
# Summary

The script was created to perform headless email triage. It connects via IMAP SSL, fetches new messages since the last recorded baseline, and classifies them based on sender and subject criteria.

## Facts
- Target account: davec@polymicro.net via imap.gmail.com
- App password is retrieved from ~/.config/himalaya/config.toml via auth.cmd
- State management (last run baseline) is stored in ~/.hermes/mail-triage-state.json
- Scans INBOX and [Gmail]/All Mail folders
- Uses Message-ID for deduplication
- Includes a keychain probe to check availability of other accounts (iCloud/Gmail)

## Concepts
- IMAP email triage
- headless automation
- stateful checkpointing
- credential extraction from config
- Python imaplib

## Files
- `/private/tmp/hermes-mail-triage.py`

_Importance: 6 · Confidence: 1_
