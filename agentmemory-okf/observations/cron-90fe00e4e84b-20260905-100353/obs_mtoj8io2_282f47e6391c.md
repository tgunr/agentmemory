---
type: file_edit
title: Hardened send_email delivery chain in backup-check-monthly.py
description: Updated email fallback logic to treat himalaya IMAP Sent-copy errors as successful SMTP delivery
resource: agentmemory://observation/obs_mtoj8io2_282f47e6391c
tags: ["email delivery fallback", "himalaya SMTP", "Gmail app password", "IMAP Sent folder", "sendmail last resort", "file_edit"]
timestamp: 2026-09-05T15:23:16.222544+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 6
confidence: 1
---
# Summary

The send_email function was hardened to distinguish successful Gmail SMTP delivery from himalaya's later IMAP Sent-copy save failure. It now uses a non-shell himalaya template send invocation, only falls back on genuine auth failures, attempts the raw himalaya message send path next, and finally uses /usr/sbin/sendmail as a last resort.

## Facts
- File edited: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Function changed: send_email(subject, body)
- Primary delivery now runs himalaya template send as a list via subprocess with stdin input, not shell
- Success is treated as rc=0 or stderr containing "folder doesn't exist" or "cannot add imap message"
- rc!=0 after a successful SMTP send is expected because himalaya fails to save the IMAP Sent copy due to folder naming ("Sent" vs Gmail "Sent Messages")
- Only auth-related stderr ("534", "second factor", "auth") is treated as a real Gmail auth failure
- Secondary fallback runs himalaya message send via shell; noted as broken due to mail-parser 0.9.4 panic
- Last resort runs /usr/sbin/sendmail -t instead of bare sendmail; local Postfix delivery to Gmail may bounce 5.7.1
- Default recipient is davec@polymicro.net and default sender is backup-check@hermes

## Concepts
- email delivery fallback
- himalaya SMTP
- Gmail app password
- IMAP Sent folder
- sendmail last resort

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 6 · Confidence: 1_
