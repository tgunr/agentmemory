---
type: CommandRun
title: Himalaya CLI lists recent emails from default account
description: Terminal command ran himalaya --version and envelope list
resource: agentmemory://observation/obs_mxxqbdvs_761a0773d8dc
tags: ["himalaya", "email CLI", "IMAP", "envelope list", "commandrun"]
timestamp: 2026-12-21T20:30:12.232853+00:00
source: agentmemory
session_id: local-3a223cffddb0f5764335dc14f85ad0143221b3a383fc8359a9e9f1f7e080c496
importance: 3
confidence: 1
---
# Summary

The agent executed the himalaya email client CLI to check its version and list envelopes from the default account. Himalaya v2.1.0 is installed on macOS aarch64 with SMTP, IMAP, JMAP, Gmail, and other backends enabled. The command completed successfully and returned a table of 20 recent emails including senders such as AAA Visa, Robinhood, Optery, and FedEx.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 2&>1 | tail -40
- Himalaya version v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Task ID: cron:4146a8cc1cca:879fb1224e554b379b7a1e4b9cbf422b
- Duration 1476 ms, status ok, no error
- Returned 20 email envelopes with ID, flags, subject, from, date, and size columns
- Most recent email: ID 369903 from A & D Propane dated 2026-12-21 20:18+00:00

## Concepts
- himalaya
- email CLI
- IMAP
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
