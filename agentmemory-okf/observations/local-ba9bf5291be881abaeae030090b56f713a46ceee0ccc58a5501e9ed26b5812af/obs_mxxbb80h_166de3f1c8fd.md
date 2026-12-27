---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Ran terminal command to check himalaya version and list 20 envelopes from default account
resource: agentmemory://observation/obs_mxxbb80h_166de3f1c8fd
tags: ["email CLI client", "himalaya", "IMAP/JMAP envelope listing", "macOS Homebrew", "commandrun"]
timestamp: 2026-12-21T13:30:10.385160+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya email CLI version and list recent envelopes. The command succeeded, showing himalaya v2.1.0 with multiple protocol support and displaying 20 emails including personal newsletters, marketing emails, and system cron notifications. This confirms the email client is functional and configured with a default account.

## Facts
- Himalaya v2.1.0 installed via /opt/homebrew/bin/himalaya on macos aarch64
- Supported features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed 20 email envelopes from default account with page-size 20
- Most recent email: ID 369848 "ZERA Wave - The Everyday Razor Cleaning Center" from BackerHome, 2026-12-21 13:26+00:00, 56.23 KiB
- Multiple cron job emails from davec@carltontc.com for syncoid-runner and anacron tasks
- Task ID: cron:4146a8cc1cca:dd6ad87e06434ed7a086bd4fe5e5bce2, command completed in 1867ms with no error

## Concepts
- email CLI client
- himalaya
- IMAP/JMAP envelope listing
- macOS Homebrew

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
