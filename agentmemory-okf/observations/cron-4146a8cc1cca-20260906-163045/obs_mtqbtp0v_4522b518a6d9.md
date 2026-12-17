---
type: discovery
title: List email folders via Himalaya CLI
description: Enumerating directory structure of email accounts
resource: agentmemory://observation/obs_mtqbtp0v_4522b518a6d9
tags: ["email folder hierarchy", "Himalaya CLI", "IMAP folder structure", "discovery"]
timestamp: 2026-09-06T21:31:19.655166+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_163045
importance: 2
confidence: 1
---
# Summary

The agent used the Himalaya CLI to retrieve a complete list of email folders and subfolders. This provides a map of the mailbox structure for subsequent email operations.

## Facts
- Command executed: himalaya folder list or envelope list
- Folders include standard Gmail labels ([Gmail]/All Mail, Sent Mail, etc.)
- Folders include specialized directories: Developer/Factor, Developer/Xcode, Arrive - Shipments, Guardio - Malicious
- Airmail specific folders are present: [Airmail]/Done, Memo, Send Later, Snooze, To Do

## Concepts
- email folder hierarchy
- Himalaya CLI
- IMAP folder structure

_Importance: 2 · Confidence: 1_
