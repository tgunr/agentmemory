---
type: CommandRun
title: himalaya email client version check and envelope listing
description: Terminal command executed via task cron:4146a8cc1cca:44718c7c02c64950b9814d3b39d77e00
resource: agentmemory://observation/obs_mxy8j91c_ed8378df3464
tags: ["himalaya", "email CLI", "IMAP", "JMAP", "envelope listing", "commandrun"]
timestamp: 2026-12-22T05:00:12.288205+00:00
source: agentmemory
session_id: local-6d44a6633e0b527624034a814d8a8f413851938d8fdf15ce57525f16dc321f00
importance: 3
confidence: 1
---
# Summary

Ran himalaya version check and envelope list command to verify the email CLI is operational. The output confirmed himalaya v2.1.0 supports multiple protocols (IMAP, JMAP, Gmail, msgraph, maildir) and successfully retrieved 5 recent email envelopes from the default account, including system cron notifications and news digests.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Listed 5 email envelopes from default account with page-size 5
- Envelopes include cron job notifications, SEC filing from D-Wave, Houston Chronicle newsletter, and DIY Road Cases Store email
- Command completed successfully: exit_code 0, duration 2481ms, no error
- Task ID: cron:4146a8cc1cca:44718c7c02c64950b9814d3b39d77e00

## Concepts
- himalaya
- email CLI
- IMAP
- JMAP
- envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
