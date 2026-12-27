---
type: CommandRun
title: Listed 20 email envelopes via himalaya CLI
description: post_tool_call hook captured terminal output of email listing
resource: agentmemory://observation/obs_my13ewhc_14b549d67eb9
tags: ["himalaya email client", "CLI email envelope listing", "macOS Homebrew package", "commandrun"]
timestamp: 2026-12-24T05:00:09.840945+00:00
source: agentmemory
session_id: local-88a49b9729565514a23d6813f10bdd8ca4f5dfc46539cadb1f1dc2ee9cfec081
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the himalaya email client version and list the 20 most recent email envelopes from the default account. The output shows himalaya v2.1.0 with multiple protocol support, and the email list includes messages from cron jobs, marketing sources, and various services dated December 23-24, 2026.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Runs: himalaya envelope list --account default -s 20
- Displaying envelope IDs 370088-370123 with flags, subject, from, date, size
- Recent emails include cron jobs from davec@carltontc.com, newsletters, and service notifications
- Command completed successfully in 1982ms with no error

## Concepts
- himalaya email client
- CLI email envelope listing
- macOS Homebrew package

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
