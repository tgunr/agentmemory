---
type: CommandRun
title: IMAP email fetch via Python cron task
description: Fetched emails from two accounts using credentials from ~/.hermes/.env
resource: agentmemory://observation/obs_mxyrw39o_965abc1eeec5
tags: ["IMAP email retrieval", "email credentials", "cron job", "Python imaplib", "monitoring alerts", "commandrun"]
timestamp: 2026-12-22T14:02:04.044643+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 5
confidence: 1
---
# Summary

A Python inline script ran under a cron task to fetch specific emails via IMAP from two accounts, authenticating with secrets from ~/.hermes/.env. It retrieved message bodies without marking them read and printed subject/body previews. The output contained infrastructure monitoring alerts, a Chase security notification, and a VoIP.ms low-balance warning.

## Facts
- Python one-liner used imaplib.IMAP4_SSL with 10s timeout to connect to EMAIL_IMAP_HOST and imap.gmail.com
- Credentials loaded from ~/.hermes/.env and merged with os.environ
- First account: user davec@mac.com (default), key EMAIL_PASSWORD, UIDs 369927,369931
- Second account: user davec@carltontc.com, key GMAIL_APP_PW, UIDs 114834,114841,114842,114847
- Fetched messages with BODY.PEEK[] (readonly, no read flag change) and printed Subject plus first 1900 chars of plain/html body
- Retrieved emails include Sanoid/Syncoid critical issues, Chase new-device security alert, and VoIP.ms low-balance notice ($9.21)
- Task ID: cron:a9b330e497a5:4ae629df52b5422490ae4cb89ddef314; duration 2490ms; status ok; no error

## Concepts
- IMAP email retrieval
- email credentials
- cron job
- Python imaplib
- monitoring alerts

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
