---
type: CommandRun
title: Listed Gmail mailboxes with Himalaya CLI
description: Himalaya mailbox list for the Gmail account completed successfully
resource: agentmemory://observation/obs_mxyu1ku1_24bfa5df887f
tags: ["Himalaya CLI", "mailbox list", "Gmail account", "terminal email command", "commandrun"]
timestamp: 2026-12-22T15:02:19.321053+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

A terminal command queried the Gmail account's mailbox list using the Himalaya CLI. It succeeded and returned a formatted table of available mailboxes, providing the folder names needed for later email operations.

## Facts
- Executed `/opt/homebrew/bin/himalaya mailbox list --account gmail 2>&1 | head -20` in a terminal command.
- The command exited with code 0 and no error; duration was 2113 ms.
- Returned mailbox names include Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, and Playnet.
- Output was piped through head -20, so the list may be truncated to the first 20 lines.

## Concepts
- Himalaya CLI
- mailbox list
- Gmail account
- terminal email command

_Importance: 2 · Confidence: 1_
