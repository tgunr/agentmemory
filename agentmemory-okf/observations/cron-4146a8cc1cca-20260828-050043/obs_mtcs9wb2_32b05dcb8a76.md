---
type: file_edit
title: Fix parsedate_to_datetime call to use direct import
description: Replaced module-qualified call with directly imported function in mail triage script
resource: agentmemory://observation/obs_mtcs9wb2_32b05dcb8a76
tags: ["email.utils.parsedate_to_datetime", "IMAP INTERNALDATE parsing", "timezone-aware datetime", "mail triage script", "file_edit"]
timestamp: 2026-08-28T10:03:02.987494+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_050043
importance: 4
confidence: 1
---
# Summary

The patch replaced the `email.utils.parsedate_to_datetime` reference with a bare `parsedate_to_datetime` call, matching a direct import from `email.utils`. This suggests either the `email` module was not imported or a shadowing/naming conflict existed, and the fix keeps IMAP INTERNALDATE parsing working with UTC normalization and baseline comparison.

## Facts
- File edited: /tmp/hermes-mail-triage.py (resolved to /private/tmp/hermes-mail-triage.py)
- Line 85 changed from `idt = email.utils.parsedate_to_datetime(m.group(1))` to `idt = parsedate_to_datetime(m.group(1))`
- Lint status after patch: ok
- Surrounding logic parses IMAP `INTERNALDATE "..."` via regex, skips if no match, defaults naive datetimes to UTC, and skips messages at or before baseline

## Concepts
- email.utils.parsedate_to_datetime
- IMAP INTERNALDATE parsing
- timezone-aware datetime
- mail triage script

## Files
- `/tmp/hermes-mail-triage.py`
- `/private/tmp/hermes-mail-triage.py`

_Importance: 4 · Confidence: 1_
