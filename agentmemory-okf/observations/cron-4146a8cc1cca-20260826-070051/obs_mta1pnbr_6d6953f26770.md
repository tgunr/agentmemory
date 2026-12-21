---
type: file_write
title: Create Gmail IMAP mail fetch script for headless triage
description: New Python script /private/tmp/hermes-mail-fetch.py (4714 bytes) written and verified
resource: agentmemory://observation/obs_mta1pnbr_6d6953f26770
tags: ["IMAP4 SSL fetching", "Python email parsing", "Gmail app password", "headless mail triage", "Message-ID deduplication", "INTERNALDATE filtering", "BODY.PEEK fetch", "JSON output", "file_write"]
timestamp: 2026-08-26T12:03:55.861273+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_070051
importance: 6
confidence: 1
---
# Summary

A new Python script was created to fetch unread/new Gmail messages over IMAP since the previous headless run, then serialize them to JSON for downstream mail triage. It handles login failures by emitting JSON with an error field and skips messages older than the stored last-run timestamp.

## Facts
- Script written to /private/tmp/hermes-mail-fetch.py, 4714 bytes, lint status ok, verified true
- Uses imaplib.IMAP4_SSL to imap.gmail.com on port 993 with a default SSL context
- Account is davec@polymicro.net; a Gmail app password is embedded in the script (credential omitted here) per comment referencing ~/.config/himalaya/config.toml
- PREV_RUN hardcoded as 2026-08-26T11:40:40+00:00, taken from ~/.hermes/mail-triage-state.json
- Iterates folders INBOX and [Gmail]/All Mail, runs IMAP search SINCE 26-Aug-2026, then filters client-side by INTERNALDATE greater than PREV_RUN
- Deduplicates messages by Message-ID, fetches BODY.PEEK[TEXT] for candidates, and extracts text/plain payload decoded with errors replaced
- Outputs JSON containing user, prev_run_utc, folders (with candidate counts or errors), messages, and an error field if IMAP login fails

## Concepts
- IMAP4 SSL fetching
- Python email parsing
- Gmail app password
- headless mail triage
- Message-ID deduplication
- INTERNALDATE filtering
- BODY.PEEK fetch
- JSON output

## Files
- `/private/tmp/hermes-mail-fetch.py`

_Importance: 6 · Confidence: 1_
