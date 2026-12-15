---
type: CommandRun
title: List Mail accounts via AppleScript
description: Executing osascript to query macOS Mail application
resource: agentmemory://observation/obs_mtk8ad3v_f1e60070f140
tags: ["AppleScript", "macOS automation", "Mail account enumeration", "commandrun"]
timestamp: 2026-09-02T15:05:41.848767+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 0.9
---
# Summary

The agent used AppleScript through the terminal to enumerate the email accounts configured in the system's Mail application. This provides context regarding the user's available mail identities.

## Facts
- Command executed: osascript -e 'tell application \"Mail\" to get name of every account'
- Accounts identified: iCloud, Google, neesee@mac.com

## Concepts
- AppleScript
- macOS automation
- Mail account enumeration

_Importance: 2 · Confidence: 0.9_
