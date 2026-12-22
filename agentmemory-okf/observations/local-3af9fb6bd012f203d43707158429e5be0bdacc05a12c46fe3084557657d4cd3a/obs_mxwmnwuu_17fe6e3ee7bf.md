---
type: CommandRun
title: Himalaya email client version and envelope listing
description: Terminal command executed: himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxwmnwuu_17fe6e3ee7bf
tags: ["himalaya email client", "IMAP envelope listing", "mail account configuration", "commandrun"]
timestamp: 2026-12-21T02:00:12.054007+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to check the himalaya email client version and list the first 30 envelopes from the default mail account. Himalaya v2.1.0 is installed with IMAP, JMAP, Gmail, and other backend support. The envelope list revealed a mix of shipment notifications, Proxmox VE backup cron reports from root@pve, and various marketing emails dated December 20, 2026.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Features enabled: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command completed successfully (status: ok, duration: 1553ms, no error)
- Listed 30 email envelopes from default account, page-size 30
- Emails dated 2026-12-20 include FedEx shipment notification, Proxmox VE cron syncoid-runner reports, and marketing/personal messages

## Concepts
- himalaya email client
- IMAP envelope listing
- mail account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
