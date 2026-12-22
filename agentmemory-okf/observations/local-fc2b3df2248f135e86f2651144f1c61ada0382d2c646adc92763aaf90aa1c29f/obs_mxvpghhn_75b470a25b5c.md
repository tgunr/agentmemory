---
type: CommandRun
title: Listed Gmail spam emails via himalaya CLI
description: Ran himalaya envelope list for account gmail, folder [Gmail]/Spam, showing 10 messages
resource: agentmemory://observation/obs_mxvpghhn_75b470a25b5c
tags: ["himalaya email client", "Gmail spam folder", "IMAP envelope listing", "correo electrónico", "commandrun"]
timestamp: 2026-12-20T10:30:38.213366+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to enumerate spam emails from a Gmail account using the himalaya email client. The output displays a table of 10 messages with subjects, senders, dates, and sizes, including DMARC reports, marketing emails, and potential fraud alerts. This is a routine read-only inspection with no system changes.

## Facts
- Command: himalaya envelope list --account gmail -m "[Gmail]/Spam" -s 10 -w 200
- Listed 10 spam emails with IDs 52303 through 52312
- All messages carry the * flag
- Notable senders include noreply-dmarc-support@google.com, Candy AI, Plex, FICO, Kreg Tool, Reddit, Indigo Mastercard
- Message dates range from 2026-12-18 to 2026-12-20
- Exit code 0, no errors

## Concepts
- himalaya email client
- Gmail spam folder
- IMAP envelope listing
- correo electrónico

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
