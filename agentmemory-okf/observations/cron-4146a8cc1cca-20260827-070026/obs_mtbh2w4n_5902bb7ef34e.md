---
type: Error
title: IMAP probe fails: malformed Gmail "[Gmail]/All Mail" mailbox name
description: EXAMINE rejected by Gmail due to broken quoting in folder path
resource: agentmemory://observation/obs_mtbh2w4n_5902bb7ef34e
tags: ["IMAP EXAMINE command", "Gmail All Mail mailbox name", "IMAP mailbox quoting/escaping", "mail probe script", "email scanning failure", "error"]
timestamp: 2026-08-27T12:01:54.209266+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_070026
importance: 6
confidence: 1
---
# Summary

The Hermes mail probe script connected and authenticated to davec@polymicro.net but failed when calling EXAMINE on the All Mail mailbox because the folder path string is malformed (`/" "[Gmail]/All Mail`), causing Gmail to reject the command as unparseable. As a result the probe scanned zero messages and returned no candidates. The folder name needs proper IMAP quoting (single quoted string `"[Gmail]/All Mail"` escaped correctly, no leading `/" `) in whatever config/constant supplies it before the scan can work.

## Facts
- Ran `python3 /tmp/hermes-mail-probe.py` from /tmp; exit code 0 but output contains a scanning error
- Error: `# ERROR scanning /" "[Gmail]/All Mail: EXAMINE command error: BAD [b'Could not parse command']`
- Reported all_mail_folder value is malformed: `/" "[Gmail]/All Mail` (stray escaped quotes / literal quote characters)
- Account queried: davec@polymicro.net
- Probe result: count = 0, candidates = []
- last_run_utc: 2026-08-27T11:34:21Z

## Concepts
- IMAP EXAMINE command
- Gmail All Mail mailbox name
- IMAP mailbox quoting/escaping
- mail probe script
- email scanning failure

## Files
- `/tmp/hermes-mail-probe.py`

_Importance: 6 · Confidence: 1_
