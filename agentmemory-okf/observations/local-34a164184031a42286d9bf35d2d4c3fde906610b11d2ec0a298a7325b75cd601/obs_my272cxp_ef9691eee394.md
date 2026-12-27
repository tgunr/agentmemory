---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Ran /opt/homebrew/bin/himalaya --version and envelope list --account default
resource: agentmemory://observation/obs_my272cxp_ef9691eee394
tags: ["himalaya email client", "IMAP/JMAP email protocol", "envelope list", "email account configuration", "commandrun"]
timestamp: 2026-12-24T23:30:09.277975+00:00
source: agentmemory
session_id: local-34a164184031a42286d9bf35d2d4c3fde906610b11d2ec0a298a7325b75cd601
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya email client version and listed the first 25 envelopes from the default account. Himalaya v2.1.0 supports SMTP, IMAP, JMAP, Gmail, maildir, pimdir, and other protocols on macOS aarch64. The inbox contains a mix of automated cron job notifications from a Proxmox server and commercial emails from various senders, confirming the client is functional and connected.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git unknown
- Feature flags: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Listed 25 envelopes from account default via himalaya envelope list
- Emails include cron syncoid-runner notifications from root@pve, plus messages from Apple, Uber, Polymaker, Etsy, Kickstarter, PlantSnap, KSGadgets, Tractor Supply
- Command completed successfully in 2127ms with no errors

## Concepts
- himalaya email client
- IMAP/JMAP email protocol
- envelope list
- email account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
