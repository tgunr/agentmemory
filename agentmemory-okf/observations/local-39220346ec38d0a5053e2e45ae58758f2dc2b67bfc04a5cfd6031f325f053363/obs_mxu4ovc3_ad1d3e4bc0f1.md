---
type: FileRead
title: Read IMAP triage scan script (lines 60-103)
description: Read /home/davec/.hermes/cache/scratch/triage_scan.py at offset 60
resource: agentmemory://observation/obs_mxu4ovc3_ad1d3e4bc0f1
tags: ["IMAP email scanning", "Python imaplib", "email parsing", "UID FETCH BODY.PEEK", "fileread"]
timestamp: 2026-12-19T08:01:31.299464+00:00
source: agentmemory
session_id: local-39220346ec38d0a5053e2e45ae58758f2dc2b67bfc04a5cfd6031f325f053363
importance: 5
confidence: 1
---
# Summary

A read_file call retrieved the tail of triage_scan.py, revealing a Python IMAP email scanner that logs into configured accounts, fetches new UIDs above a watermark, parses message headers, and emits JSON results with error handling and cleanup.

## Facts
- File: /home/davec/.hermes/cache/scratch/triage_scan.py, 103 total lines, 3833 bytes
- Lines 60-103 show IMAP4_SSL login, INBOX select, UID SEARCH ALL, UID FETCH BODY.PEEK[]
- Script parses email.message_from_bytes extracting UID, From, To, Subject, Date, snippet
- Errors appended to out["errors"]; connection closed via M.logout() in finally block
- Output serialized with json.dumps(indent=2, ensure_ascii=False)

## Concepts
- IMAP email scanning
- Python imaplib
- email parsing
- UID FETCH BODY.PEEK

## Files
- `/home/davec/.hermes/cache/scratch/triage_scan.py`

_Importance: 5 · Confidence: 1_
