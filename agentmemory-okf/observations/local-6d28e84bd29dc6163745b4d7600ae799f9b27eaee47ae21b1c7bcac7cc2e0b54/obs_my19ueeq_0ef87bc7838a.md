---
type: CommandRun
title: Himalaya mail envelope list shows syncoid cron and monitoring mail
description: Terminal command checked himalaya version and listed default account envelopes with page size 25
resource: agentmemory://observation/obs_my19ueeq_0ef87bc7838a
tags: ["himalaya mail client", "mail envelope listing", "terminal command", "cron notifications", "Sanoid Syncoid monitoring", "syncoid-runner cleanup", "commandrun"]
timestamp: 2026-12-24T08:00:10.610491+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 3
confidence: 1
---
# Summary

A terminal call verified the installed himalaya mail client and listed the latest envelopes for the default account. The mailbox contains system monitoring alerts and syncoid cleanup cron reports alongside routine newsletters and promotions. This can help triage automated mail and confirm the client version and capabilities.

## Facts
- himalaya v2.1.0 is built for macos aarch64 with features smtp imap jmap gmail m2dir rustls-ring msgraph maildir pimdir
- The command ran /opt/homebrew/bin/himalaya --version and /opt/homebrew/bin/himalaya envelope list --account default --page-size 25, piped through tail -40
- Latest envelopes include ID 370126 Sanoid/Syncoid Monitoring: Warnings from root dated 2026-12-24 00:00-06:00 at 8.85 KiB and ID 370125 Sanoid/Syncoid Monitoring: Critical Issues from root at 8.41 KiB
- Cron messages from davec@carltontc.com report syncoid-runner --cleanup for datasets rpool/ROOT/pve-1 and dpool on 2026-12-23 20:00-06:00 as IDs 370123 and 370122, sizes about 12.25 KiB and 12.51 KiB
- Other recent mail includes newsletters and promotions such as Affinity, ACME DOLL, Softorino/Beamer, Houston Chronicle, Robinhood, USAA, Cornell Lab, Onefinity CNC Forum, and an AI tools safety notice
- The observed output was truncated after entry 370111, so the complete envelope list was not visible

## Concepts
- himalaya mail client
- mail envelope listing
- terminal command
- cron notifications
- Sanoid Syncoid monitoring
- syncoid-runner cleanup

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
