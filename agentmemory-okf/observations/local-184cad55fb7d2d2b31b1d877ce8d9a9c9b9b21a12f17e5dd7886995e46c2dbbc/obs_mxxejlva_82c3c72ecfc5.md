---
type: CommandRun
title: Read Snyk inactive Free plan email via himalaya CLI
description: Cron task read message 369860 from account default; no errors, exit code 0
resource: agentmemory://observation/obs_mxxejlva_82c3c72ecfc5
tags: ["himalaya CLI", "email reading", "Snyk account deletion", "cron job", "commandrun"]
timestamp: 2026-12-21T15:00:40.438414+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 2
confidence: 1
---
# Summary

A cron-triggered terminal command read Snyk message 369860 from the default himalaya mail account. The email warns that the Free plan account tgunr has been inactive for over 60 days and will be deleted if no authenticated activity occurs within about 30 days. The message lists four ways to reactivate the account and notes that automatic scheduled scans do not count.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369860 2>&1 | head -40; exit code 0, duration 1100 ms
- Email dated Mon, 21 Dec 2026 14:14:07 +0000 from Snyk noreply@notifications.snyk.io to davec@mac.com, subject "Inactive Snyk Free plan account: how to keep it"
- Account tgunr is an inactive free account with no activity for over 60 days; owner has 1 such account
- To keep account: reauthenticate a member, run any authenticated Snyk CLI/CI command, use Snyk IDE plugin, or trigger a Snyk PR check/fix PR; scheduled scans do not count
- If inactivity continues, account is queued for deletion and Snyk aims to delete it 30 days later; deletion is permanent and integrations stop
- References docs.snyk.io inactive Free plan tenant deletion page and support.snyk.io/s/

## Concepts
- himalaya CLI
- email reading
- Snyk account deletion
- cron job

_Importance: 2 · Confidence: 1_
