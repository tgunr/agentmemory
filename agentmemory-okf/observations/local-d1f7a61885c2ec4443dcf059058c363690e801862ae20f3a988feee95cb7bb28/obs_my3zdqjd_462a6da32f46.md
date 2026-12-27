---
type: CommandRun
title: List email envelopes via himalaya for default and gmail accounts
description: Post-tool call hook output from terminal command
resource: agentmemory://observation/obs_my3zdqjd_462a6da32f46
tags: ["himalaya email CLI", "envelope list", "cron syncoid-runner", "メールクライアント", "commandrun"]
timestamp: 2026-12-26T05:30:35.545544+00:00
source: agentmemory
session_id: local-d1f7a61885c2ec4443dcf059058c363690e801862ae20f3a988feee95cb7bb28
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya envelope list for two email accounts (default and gmail) with page size 12, showing recent email headers. The default account output displayed 13 messages including shipment notifications, tech newsletters, automated cron backup jobs from syncoid-runner, and personal correspondence. The Gmail portion was truncated after the section header. This is a routine email inspection command with no errors.

## Facts
- Tool: terminal, duration_ms: 1627, status: ok, no error
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 12 2>&1 | tail -20; echo "=== GMAIL ==="; /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 12 2>&1 | tail -20
- Task ID: cron:4146a8cc1cca:0d436408e8a44a3fba8328beb6696842
- Default account showed 13 envelopes (IDs 370262-370274) including Apple Store shipment, Brian Roemmele reports, cron syncoid-runner jobs, CL Search Alerts, Nextdoor, and personal email
- Gmail section header printed but output was truncated in the observation
- Emails span dates 2026-12-25 to 2026-12-26, sizes ranging from 9.52 KiB to 242.12 KiB

## Concepts
- himalaya email CLI
- envelope list
- cron syncoid-runner
- メールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
