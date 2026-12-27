---
type: CommandRun
title: Himalaya email read and domain frequency analysis
description: Read raw email message 369740 via himalaya CLI, then extracted top domains
resource: agentmemory://observation/obs_mxwr1j7j_b0f4c552cb3b
tags: ["himalaya CLI", "email parsing", "EML file analysis", "domain extraction", "commandrun"]
timestamp: 2026-12-21T04:02:46.015699+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to export raw email message 369740 to /tmp/gd369740.eml, then parsed and counted domain occurrences. The domain distribution suggests GoDaddy/email infrastructure content with additional Apple, security, and standards domains present.

## Facts
- Command read email message ID 369740 using himalaya --account default into /tmp/gd369740.eml (49808 bytes)
- Top domains in the email: secureserver.net (23), godaddy.com (18), wsimg.com (15), icloud.com (9), mac.com (6)
- Other domains: digicert.com (3), w3.org (2), utlook.com (2), otmail.com (2), secureclick.net (1), phishlabs.com (1), inboxmonster.com (1)
- Exit code 0, duration 1399ms, no error

## Concepts
- himalaya CLI
- email parsing
- EML file analysis
- domain extraction

## Files
- `/tmp/gd369740.eml`

_Importance: 4 · Confidence: 1_
