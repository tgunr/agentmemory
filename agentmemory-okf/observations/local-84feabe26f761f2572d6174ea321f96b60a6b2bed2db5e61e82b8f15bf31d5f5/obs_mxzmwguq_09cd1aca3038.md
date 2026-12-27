---
type: CommandRun
title: himalaya version check and envelope list via terminal
description: Ran /opt/homebrew/bin/himalaya --version and envelope list --account default --page-size 25
resource: agentmemory://observation/obs_mxzmwguq_09cd1aca3038
tags: ["himalaya email client", "IMAP envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T04:30:09.746833+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya CLI version and listed the first 25 email envelopes from the default account. The output confirms himalaya v2.1.0 is built for macOS aarch64 with multiple backend backends enabled, and the inbox contains a mix of automated Proxmox backup cron alerts and personal/commercial emails.

## Facts
- himalaya v2.1.0 installed via homebrew on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Git revision unknown
- Envelope list returned 25 emails, including Proxmox syncoid-runner cron notifications from davec@carltontc.com
- Other senders include Smithery Security Team, Klarna, Houston Chronicle, Amazon, Nextdoor, Office of Rep. Luttrell, Brandon Gill for Congress
- Email dates range from 2026-12-22 to 2026-12-23

## Concepts
- himalaya email client
- IMAP envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
