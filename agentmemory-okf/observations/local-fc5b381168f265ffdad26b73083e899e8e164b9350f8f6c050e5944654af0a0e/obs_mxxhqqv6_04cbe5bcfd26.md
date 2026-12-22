---
type: CommandRun
title: Listed default mailbox envelopes with himalaya CLI
description: himalaya v2.1.0 envelope list for account default, page-size 15
resource: agentmemory://observation/obs_mxxhqqv6_04cbe5bcfd26
tags: ["himalaya CLI", "mail envelope listing", "IMAP account default", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T16:30:12.354901+00:00
source: agentmemory
session_id: local-fc5b381168f265ffdad26b73083e899e8e164b9350f8f6c050e5944654af0a0e
importance: 2
confidence: 1
---
# Summary

The agent inspected the default mailbox using the himalaya CLI to list recent email envelopes. The inbox contains mostly marketing, newsletter, and notification messages from the morning of 2026-12-21, with no visible task-relevant content beyond metadata.

## Facts
- himalaya v2.1.0 is built for macOS aarch64 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir.
- The command ran /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 and returned a table of the 15 most recent envelope IDs from 369870 through 369887.
- The newest message is ID 369887 from BackerPilot, subject "Calpelyx: Your All-in-One Ergonomic Massage Cushion", dated 2026-12-21 16:16+00:00, size 30.56 KiB.
- Other recent senders include IDMe Shop, Etsy Sellers, Optery, Robinhood, Houston Chronicle, Product Hunt Daily, Sub Club, ROCKLER, Bill O'Reilly, CoBacker, Trending on Nextdoor, and Conservative HQ.
- The command completed successfully in 2489 ms with status ok and no error message; output was truncated after the first 15 rows.

## Concepts
- himalaya CLI
- mail envelope listing
- IMAP account default
- terminal command execution

_Importance: 2 · Confidence: 1_
