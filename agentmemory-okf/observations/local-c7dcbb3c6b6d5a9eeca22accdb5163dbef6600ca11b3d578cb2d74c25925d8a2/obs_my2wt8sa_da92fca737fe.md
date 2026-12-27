---
type: CommandRun
title: List Himalaya mailboxes for default and gmail accounts
description: Terminal command listing email folders via himalaya CLI
resource: agentmemory://observation/obs_my2wt8sa_da92fca737fe
tags: ["himalaya mailbox list", "IMAP folder enumeration", "email account configuration", "commandrun"]
timestamp: 2026-12-25T11:30:54.010607+00:00
source: agentmemory
session_id: local-c7dcbb3c6b6d5a9eeca22accdb5163dbef6600ca11b3d578cb2d74c25925d8a2
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list IMAP mailboxes for two email accounts using the himalaya CLI. The default account returned 21 folders and the gmail account returned 25 folders, both successfully with exit code 0. This provides an inventory of available email folders for each account.

## Facts
- Command ran: himalaya mailbox list --account default and --account gmail
- Default account has 21 mailboxes including Sent Items, Lowes, Eufy, Archive, DIY/Tools, HOA, Texas
- Gmail account has 25 mailboxes including Inbox, Drafts, Sent Messages, Developer, Factor, HAM, Junk
- Exit code was 0, no errors, duration 1426ms
- Binary path: /opt/homebrew/bin/himalaya

## Concepts
- himalaya mailbox list
- IMAP folder enumeration
- email account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
