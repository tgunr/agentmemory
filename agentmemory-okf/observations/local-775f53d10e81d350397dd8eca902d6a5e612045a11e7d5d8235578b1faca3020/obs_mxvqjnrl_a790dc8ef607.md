---
type: CommandRun
title: List Gmail mailboxes via Himalaya CLI
description: Ran himalaya mailbox list for Gmail account
resource: agentmemory://observation/obs_mxvqjnrl_a790dc8ef607
tags: ["Himalaya CLI email client", "Gmail IMAP mailbox listing", "commandrun"]
timestamp: 2026-12-20T11:01:05.935407+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 2
confidence: 1
---
# Summary

The user listed all mailboxes for their Gmail account using the Himalaya CLI email client. The command completed successfully, displaying 35 folders in a table with ID and NAME columns, showing both standard Gmail system folders and custom user-created folders.

## Facts
- Command: /opt/homebrew/bin/himalaya mailbox list --account gmail
- Exit code: 0 (success)
- 35 mailboxes listed including Inbox, Sent Messages, Drafts, Junk, [Gmail]/All Mail, [Gmail]/Spam, [Gmail]/Trash
- Custom mailboxes present: Developer, Developer/Factor, Developer/Xcode, Factor, Guardio - Malicious, Flagged by Guardio, Woodworking, HAM, HOA

## Concepts
- Himalaya CLI email client
- Gmail IMAP mailbox listing

_Importance: 2 · Confidence: 1_
