---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Terminal command querying default and gmail accounts via himalaya v2.1.0
resource: agentmemory://observation/obs_mxwg8i4b_1de06c48960a
tags: ["Himalaya email client", "IMAP/JMAP", "envelope listing", "email headers", "macOS terminal", "commandrun"]
timestamp: 2026-12-20T23:00:15.419755+00:00
source: agentmemory
session_id: local-7d3e7622df5689b2366d21633bac4220db49823cb3bc6e771fbadd3b155e1106
importance: 4
confidence: 1
---
# Summary

A terminal command verified the himalaya email client version and listed up to 20 envelopes from both the default and gmail accounts. Himalaya v2.1.0 on macOS aarch64 supports IMAP, JMAP, Gmail, SMTP, and multiple mailbox formats. The default account contained cron syncoid runner notifications and various dated marketing emails from 2026-12-20.

## Facts
- Himalaya v2.1.0 build on macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya --version followed by envelope list for accounts default and gmail, page-size 20
- Default account envelope list included cron syncoid notifications from davec@carltontc.com and commercial emails from IMDb, ROCKLER, USAA, Kickstarter, etc., dated 2026-12-20
- Tool call completed in 2621 ms with status ok and no error
- Task ID: cron:4146a8cc1cca:51640bf626604ed591600999b5fb6d6f; Tool call ID: call_9679c46882c49524b0eb4902

## Concepts
- Himalaya email client
- IMAP/JMAP
- envelope listing
- email headers
- macOS terminal

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
