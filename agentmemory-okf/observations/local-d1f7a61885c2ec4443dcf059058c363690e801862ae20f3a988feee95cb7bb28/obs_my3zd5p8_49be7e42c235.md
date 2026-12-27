---
type: CommandRun
title: Himalaya email client version and envelope list
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_my3zd5p8_49be7e42c235
tags: ["email client", "Himalaya", "IMAP", "macOS", "command-line interface", "commandrun"]
timestamp: 2026-12-26T05:30:08.540845+00:00
source: agentmemory
session_id: local-d1f7a61885c2ec4443dcf059058c363690e801862ae20f3a988feee95cb7bb28
importance: 3
confidence: 1
---
# Summary

A terminal command checked the Himalaya email client version and listed the 5 most recent envelopes from the default account. Himalaya v2.1.0 is installed on macOS aarch64 with multiple protocol backends. The command succeeded with exit code 0 in 1865ms.

## Facts
- Himalaya v2.1.0 installed on macOS aarch64 with backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya --version; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --page-size 5 2>&1 | tail -20
- Listed 5 recent emails including Apple Store shipment order W1657508753, Brian Roemmele report, cron syncoid-runner jobs, and CL Search Alerts
- Exit code 0, duration 1865ms, task ID cron:4146a8cc1cca:0d436408e8a44a3fba8328beb6696842

## Concepts
- email client
- Himalaya
- IMAP
- macOS
- command-line interface

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
