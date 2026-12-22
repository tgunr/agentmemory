---
type: CommandRun
title: Read Snyk inactivity warning email via himalaya
description: Terminal command to read email message 369860
resource: agentmemory://observation/obs_mxy13gkc_0b9768729af1
tags: ["himalaya CLI", "Snyk account inactivity", "email notification", "account deletion policy", "commandrun"]
timestamp: 2026-12-22T01:31:58.236735+00:00
source: agentmemory
session_id: local-f1ee9d22e2d1f4a2aae00f2b117f1a7a59125dab4b60de60ed52fd10f7c0c71d
importance: 4
confidence: 1
---
# Summary

The agent used the himalaya CLI to read email message 369860, revealing a Snyk notification that the free account "tgunr" is inactive and at risk of deletion. The email outlines several ways to restore activity and warns that deleted accounts cannot be restored.

## Facts
- Command executed: cd /tmp; /opt/homebrew/bin/himalaya message read --account default 369860
- Email from Snyk (noreply@notifications.snyk.io) to davec@mac.com dated Mon, 21 Dec 2026 14:14:07 +0000
- Subject: Inactive Snyk Free plan account: how to keep it
- Free account "tgunr" has no activity for 60+ days and is at risk of deletion
- Account deletion occurs 30 days after being queued if inactivity continues; deleted accounts cannot be restored
- Reactivation options: web UI login, authenticated CLI/IDE session, Snyk CLI command, IDE plugin, or SCM PR check/fix
- Automatic scheduled scans of imported projects do not count as activity

## Concepts
- himalaya CLI
- Snyk account inactivity
- email notification
- account deletion policy

_Importance: 4 · Confidence: 1_
