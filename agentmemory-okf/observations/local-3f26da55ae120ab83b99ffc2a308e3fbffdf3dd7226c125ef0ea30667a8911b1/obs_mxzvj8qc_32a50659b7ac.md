---
type: CommandRun
title: Himalaya junk mail search across two email accounts
description: Searched default Junk and Gmail Spam folders for messages after 2026-12-22
resource: agentmemory://observation/obs_mxzvj8qc_32a50659b7ac
tags: ["himalaya email CLI", "IMAP junk/spam folder search", "correo no deseado", "commandrun"]
timestamp: 2026-12-23T08:31:49.236903+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search junk/spam folders on two email accounts for messages received after 2026-12-22. The default account's Junk folder contained 8 recent promotional and newsletter emails, while the Gmail Spam folder was empty. The command completed successfully with no errors.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search
- Account 1: default, folder "Junk", query "after 2026-12-22", page-size 10
- Account 2: gmail, folder "[Gmail]/Spam", same query and page-size
- Default Junk returned 8 emails dated 2026-12-23 00:01–04:41+00:00
- Gmail Spam returned zero results (empty table)
- Command exit code: 0, no error, duration 2310 ms
- Sample senders in Junk: History Facts, VEVOR Home Store, Polymaker, Temu, Fabletics, Omaha Steaks, Country Wide Concealed

## Concepts
- himalaya email CLI
- IMAP junk/spam folder search
- correo no deseado

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
