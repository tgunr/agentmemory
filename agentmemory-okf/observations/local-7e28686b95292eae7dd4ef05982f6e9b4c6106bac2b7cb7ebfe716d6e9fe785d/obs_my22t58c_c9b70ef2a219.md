---
type: CommandRun
title: Himalaya Gmail envelope search for billing and balance emails
description: Ran himalaya searches in /Users/davec terminal
resource: agentmemory://observation/obs_my22t58c_c9b70ef2a219
tags: ["himalaya email client", "Gmail envelope search", "billing notifications", "VoIP.ms low balance alerts", "commandrun"]
timestamp: 2026-12-24T21:31:00.924794+00:00
source: agentmemory
session_id: local-7e28686b95292eae7dd4ef05982f6e9b4c6106bac2b7cb7ebfe716d6e9fe785d
importance: 3
confidence: 1
---
# Summary

A terminal command searched Gmail via himalaya for billing emails from google.com and balance-related emails. The search found two Google Cloud Platform billing account action required emails and six VoIP.ms low balance alerts, with dates ranging from December 17-24, 2026. The command ran without errors and exited with code 0.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope search --account gmail
- Search 1: from google.com and subject billing returned 2 Google Cloud Platform billing emails (IDs 114993, 114842) dated 2026-12-24 and 2026-12-21
- Search 2: subject Balance returned 6 VoIP.ms Low Balance emails (IDs 114990, 114954, 114834, 114801, 114694, 114628)
- Command completed successfully with exit_code 0, duration 3005ms, no errors
- Output shown in table format with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns

## Concepts
- himalaya email client
- Gmail envelope search
- billing notifications
- VoIP.ms low balance alerts

_Importance: 3 · Confidence: 1_
