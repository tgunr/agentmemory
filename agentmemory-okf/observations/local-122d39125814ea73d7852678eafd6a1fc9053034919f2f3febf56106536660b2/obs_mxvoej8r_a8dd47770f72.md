---
type: CommandRun
title: Listed junk/spam mailboxes via himalaya CLI
description: Searched default and gmail accounts for Junk/Spam/Trash folders
resource: agentmemory://observation/obs_mxvoej8r_a8dd47770f72
tags: ["himalaya CLI", "IMAP mailbox listing", "spam folder discovery", "commandrun"]
timestamp: 2026-12-20T10:01:07.561322+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 3
confidence: 1
---
# Summary

Used the himalaya email CLI to list mailboxes for two accounts and filtered for junk/spam/trash folders. Confirmed both accounts have a Junk folder, with Gmail additionally exposing [Gmail]/Spam and [Gmail]/Trash under its standard Gmail namespace. This establishes the available spam-related folders for potential email processing rules.

## Facts
- Ran `/opt/homebrew/bin/himalaya mailbox list --account default` and `--account gmail`
- default account has a `Junk` mailbox
- gmail account has `Junk`, `[Gmail]/Spam`, and `[Gmail]/Trash` mailboxes
- Command exited with code 0, no errors

## Concepts
- himalaya CLI
- IMAP mailbox listing
- spam folder discovery

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
