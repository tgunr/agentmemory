---
type: CommandRun
title: List Himalaya Email Folders
description: Executing himalaya folder list command
resource: agentmemory://observation/obs_mtp98o6e_5ff16c6fe327
tags: ["email folder hierarchy", "himalaya CLI", "IMAP folders", "Gmail labels", "commandrun"]
timestamp: 2026-09-06T03:31:13.374152+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_223029
importance: 2
confidence: 1
---
# Summary

The user ran a command to list all available email folders via the Himalaya CLI. This provides a structural map of the mailbox hierarchy, including Gmail and Airmail integrations.

## Facts
- Command executed: himalaya folder list --account default
- Identified various top-level folders: INBOX, Sent Messages, Drafts, Junk, etc.
- Detected Gmail-specific folder mappings like [Gmail]/All Mail, [Gmail]/Starred, and [Gmail]/Trash
- Detected Airmail-specific folders: [Airmail]/Done, [Airmail]/Snooze, [Airmail]/To Do
- Detected Developer subfolders: Developer/Factor and Developer/Xcode

## Concepts
- email folder hierarchy
- himalaya CLI
- IMAP folders
- Gmail labels

_Importance: 2 · Confidence: 1_
