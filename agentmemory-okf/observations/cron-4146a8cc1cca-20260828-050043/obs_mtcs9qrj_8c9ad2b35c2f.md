---
type: file_edit
title: Add parsedate_to_datetime import to mail triage script
description: Patch to /tmp/hermes-mail-triage.py adds email.utils import
resource: agentmemory://observation/obs_mtcs9qrj_8c9ad2b35c2f
tags: ["email header parsing", "Python imaplib", "parsedate_to_datetime", "mail triage script", "file_edit"]
timestamp: 2026-08-28T10:02:55.805325+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_050043
importance: 2
confidence: 1
---
# Summary

Added the parsedate_to_datetime import to the Hermes mail triage script, presumably to parse RFC-style email Date headers into datetime objects for state tracking or filtering. Change is a small, lint-clean edit to a standalone utility script in /tmp.

## Facts
- Added "from email.utils import parsedate_to_datetime" after existing "from email.header import make_header, decode_header" import
- Script resides at /tmp/hermes-mail-triage.py (resolved: /private/tmp/hermes-mail-triage.py)
- Script imports: imaplib, email, re, json, os, sys, datetime/timezone
- CONFIG path: ~/.config/himalaya/config.toml; STATE path: ~/.hermes/mail-triage-state.json
- Lint status ok; patch mode was replace

## Concepts
- email header parsing
- Python imaplib
- parsedate_to_datetime
- mail triage script

## Files
- `/tmp/hermes-mail-triage.py`

_Importance: 2 · Confidence: 1_
