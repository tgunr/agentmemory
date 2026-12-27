---
type: CommandRun
title: Himalaya CLI version check and email envelope listing
description: Terminal command verifying himalaya installation and listing 5 recent emails
resource: agentmemory://observation/obs_mxxita9e_e373fec11692
tags: ["Himalaya email CLI", "IMAP/JMAP email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T17:00:10.418516+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 3
confidence: 1
---
# Summary

The terminal command verified the himalaya email CLI is installed and functional, then retrieved a list of 5 recent email envelopes from the default account. The output confirms the binary version, build platform, compiled feature flags, and displays recent messages from senders including BackerPilot, Optery, Robinhood, and Product Hunt Daily. This validates that the email tooling is operational for subsequent automation tasks.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Successfully listed 5 envelopes from account "default" with page-size 5
- Most recent email: "Calpelyx: Your All-in-One Ergonomic Massage Cushion" from BackerPilot at 2026-12-21 16:16+00:00 (30.56 KiB)
- Command exit code 0, no errors

## Concepts
- Himalaya email CLI
- IMAP/JMAP email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
