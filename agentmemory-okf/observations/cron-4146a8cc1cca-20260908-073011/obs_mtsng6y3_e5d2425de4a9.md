---
type: CommandRun
title: List Himalaya email accounts and folders
description: Investigating email account configuration and folder structure
resource: agentmemory://observation/obs_mtsng6y3_e5d2425de4a9
tags: ["IMAP", "SMTP", "email folder hierarchy", "himalaya client", "commandrun"]
timestamp: 2026-09-08T12:32:17.441871+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_073011
importance: 2
confidence: 1
---
# Summary

The user executed himalaya commands to inspect the configured email accounts and the folder tree. This reveals the available mailboxes and how Gmail labels are mapped within the himalaya client.

## Facts
- Default account 'default' uses IMAP and SMTP backends.
- Folder hierarchy includes 'Developer/Factor', 'Developer/Xcode', and '[Gmail]' subfolders.
- Gmail integration maps standard labels: All Mail, Drafts, Important, Sent Mail, Spam, Starred, and Trash.

## Concepts
- IMAP
- SMTP
- email folder hierarchy
- himalaya client

_Importance: 2 · Confidence: 1_
