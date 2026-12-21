---
type: CommandRun
title: Himalaya v2.1.0 email client version and envelope list inspection
description: Ran terminal command to check himalaya version and list 15 envelopes from default account
resource: agentmemory://observation/obs_mxwot1zm_dbb7484594c9
tags: ["himalaya email CLI", "IMAP/JMAP email client", "envelope listing", "commandrun"]
timestamp: 2026-12-21T03:00:11.218049+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to verify the himalaya email CLI version and retrieve the first page of envelopes from the default account. Himalaya v2.1.0 is installed on macOS aarch64 with broad protocol support including IMAP, JMAP, and SMTP. The envelope list returned 15 messages dated around December 20-21, 2026, including personal newsletters, shipping notifications, insurance bills, and PVE backup cron reports.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; himalaya envelope list --account default --page-size 15
- Himalaya version v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command completed successfully in 1474ms with no error
- Listed 15 envelopes (IDs 369809-369823) from default account with subjects, from addresses, dates, and sizes
- Senders include Green Tractor Talk, FedEx Delivery Manager, IMDb, USAA, ROCKLER, and davec@carltontc.com (PVE cron jobs)

## Concepts
- himalaya email CLI
- IMAP/JMAP email client
- envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
