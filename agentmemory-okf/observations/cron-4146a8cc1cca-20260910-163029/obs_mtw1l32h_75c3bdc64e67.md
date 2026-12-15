---
type: CommandRun
title: List Himalaya Email Folders
description: Executing himalaya folder list command
resource: agentmemory://observation/obs_mtw1l32h_75c3bdc64e67
tags: ["email folder hierarchy", "himalaya CLI", "IMAP folder structure", "commandrun"]
timestamp: 2026-09-10T21:31:18.851751+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_163029
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the folder structure of their default Himalaya email account in JSON format. This provides a map of the mailbox organization, including specialized folders from Gmail and Airmail.

## Facts
- Command used: himalaya folder list --account default -o json
- Folders include standard system folders: INBOX, Sent Messages, Drafts, Junk, Trash
- Gmail specific folders detected: [Gmail]/All Mail, [Gmail]/Important, [Gmail]/Sent Mail, [Gmail]/Spam, [Gmail]/Starred, [Gmail]/Trash
- Airmail specific folders detected: [Airmail]/Done, [Airmail]/Memo, [Airmail]/Send Later, [Airmail]/Snooze, [Airmail]/To Do
- Custom folders exist: Developer/Factor, Developer/Xcode, Guardio - Alerts, etc.

## Concepts
- email folder hierarchy
- himalaya CLI
- IMAP folder structure

_Importance: 2 · Confidence: 1_
