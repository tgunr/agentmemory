---
type: CommandRun
title: Check himalaya version and list default mail envelopes
description: Terminal command ran himalaya --version and envelope list for the default account
resource: agentmemory://observation/obs_mxxgo586_8fc53110f76e
tags: ["Himalaya CLI", "mail envelope listing", "IMAP account", "terminal command", "commandrun"]
timestamp: 2026-12-21T16:00:11.382075+00:00
source: agentmemory
session_id: local-9250d177350fba69538aafe0531d3d5332494c21c4c660adf12a29a930c3ee47
importance: 2
confidence: 1
---
# Summary

The agent verified the installed himalaya mail client and enumerated the latest messages in the default account. The listing showed mostly commercial and automated mail, which helps determine whether any relevant message requires follow-up.

## Facts
- himalaya v2.1.0 is built for macOS aarch64 with features smtp, imap, jmap, gmail, m2dir, maildir, pimdir, msgraph, and rustls-ring.
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 20, output truncated after the first 14 envelopes.
- Most recent envelope IDs range from 369864 to 369879, all dated 2026-12-21.
- Senders include Product Hunt Daily, Sub Club, ROCKLER, Bill O'Reilly, FedEx Delivery Manager, Amazon.com, and various marketing or notification sources.
- Mailbox contents are predominantly promotional, marketing, and automated notification messages.

## Concepts
- Himalaya CLI
- mail envelope listing
- IMAP account
- terminal command

_Importance: 2 · Confidence: 1_
