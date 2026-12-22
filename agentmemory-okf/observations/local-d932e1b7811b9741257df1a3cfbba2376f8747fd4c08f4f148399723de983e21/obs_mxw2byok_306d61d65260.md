---
type: CommandRun
title: Python email parser crashes on string 'from' field
description: Terminal command parsing /tmp/icloud_recent.json and /tmp/gmail_recent.json
resource: agentmemory://observation/obs_mxw2byok_306d61d65260
tags: ["JSON parsing", "Python dict.get", "email processing", "commandrun"]
timestamp: 2026-12-20T16:31:02.228016+00:00
source: agentmemory
session_id: local-d932e1b7811b9741257df1a3cfbba2376f8747fd4c08f4f148399723de983e21
importance: 5
confidence: 1
---
# Summary

A Python script meant to print date, sender, subject, and id from /tmp/icloud_recent.json and /tmp/gmail_recent.json failed after printing one icloud email. The sender (from) field was a plain string instead of a dict, causing AttributeError when the code called .get() on it. This indicates the email JSON schema is inconsistent and the parser needs to handle string senders.

## Facts
- Command ran python3 heredoc in /tmp to iterate icloud and gmail email JSON files
- icloud_recent.json contained 1 email before crash; gmail was not processed
- Error: AttributeError: 'str' object has no attribute 'get' at line 6
- The m.get("from") value was a string, not a dict, so calling .get() on it failed
- Exit code 1, duration 199 ms, task_id cron:4146a8cc1cca:6dada757107143288c5107f2c14948ee

## Concepts
- JSON parsing
- Python dict.get
- email processing

## Files
- `/tmp/icloud_recent.json`
- `/tmp/gmail_recent.json`

_Importance: 5 · Confidence: 1_
