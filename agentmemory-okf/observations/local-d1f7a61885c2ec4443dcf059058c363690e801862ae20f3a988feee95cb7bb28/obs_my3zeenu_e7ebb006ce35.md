---
type: CommandRun
title: Listed iCloud Junk and Gmail Spam emails via himalaya CLI
description: Terminal command ran successfully in 1569ms
resource: agentmemory://observation/obs_my3zeenu_e7ebb006ce35
tags: ["himalaya email CLI", "junk mail enumeration", "spam folder listing", "commandrun"]
timestamp: 2026-12-26T05:31:06.810250+00:00
source: agentmemory
session_id: local-d1f7a61885c2ec4443dcf059058c363690e801862ae20f3a988feee95cb7bb28
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated recent junk/spam emails from iCloud and Gmail accounts using the himalaya email CLI. The iCloud Junk folder showed 10 messages with subjects ranging from newsletters to marketing emails, while Gmail Spam output was truncated. The command completed without error in approximately 1.6 seconds.

## Facts
- Command: himalaya envelope list --account default -m Junk --page-size 10 and --account gmail -m "[Gmail]/Spam" --page-size 10
- Binary path: /opt/homebrew/bin/himalaya
- iCloud Junk returned 10 emails, IDs 267883-267892, all flagged with "*"
- Gmail Spam output truncated after showing ID 52354, subject starting with "We all wish yo"
- iCloud Junk email dates range from 2026-12-25 10:34-05:00 to 2026-12-26 03:20+00:00
- Task ID: cron:4146a8cc1cca:0d436408e8a44a3fba8328beb6696842
- Tool call ID: call_5faa2f32b581af3c584ccf50

## Concepts
- himalaya email CLI
- junk mail enumeration
- spam folder listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
