---
type: CommandRun
title: Read USAA debit alert email via himalaya CLI
description: Parsed message 370023 and sanitized HTML/plain text output
resource: agentmemory://observation/obs_my08dy1g_eef29edf0c98
tags: ["himalaya CLI email client", "email parsing / HTML sanitization", "quoted-printable encoding", "commandrun"]
timestamp: 2026-12-23T14:31:37.108686+00:00
source: agentmemory
session_id: local-4cd9e6d9765ecc8661b87e0ffd5ddaaf4eb22e00bf435d043673e7ca76a007ae
importance: 3
confidence: 1
---
# Summary

A terminal command read USAA email message 370023 using the himalaya CLI and piped the result through a Python sanitizer that removed HTML markup and normalized whitespace. The sanitized output revealed a $150.00 debit alert to Robinhood from a USAA account ending in 5479. The operation succeeded with exit code 0 in 1513 ms.

## Facts
- Command used himalaya message read 370023 --account default, output redirected to /tmp/usaa.txt
- Python script stripped script/style tags, HTML tags, unescaped HTML entities, and normalized whitespace
- Email is a USAA Debit Alert dated Wed, 23 Dec 2026 08:29:24 +0000, from USAA to davec@mac.com
- $150.00 debited from account ending in 5479 to ROBINHOOD DEBITS on 12/23/26; USAA account ending in 3304
- Terminal command completed with exit code 0, duration 1513 ms, no error

## Concepts
- himalaya CLI email client
- email parsing / HTML sanitization
- quoted-printable encoding

## Files
- `/tmp/usaa.txt`

_Importance: 3 · Confidence: 1_
