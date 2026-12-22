---
type: CommandRun
title: Checked Himalaya mail client version and inbox
description: Ran himalaya --version and envelope list for the default account
resource: agentmemory://observation/obs_mxxfll0h_e827395a7ec2
tags: ["Himalaya CLI", "email envelope listing", "IMAP mail client", "terminal command", "commandrun"]
timestamp: 2026-12-21T15:30:12.257534+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

The agent checked the installed Himalaya mail client and listed recent inbox envelopes for the default account. This established the client version and available mail features while showing that several recent messages are marketing, shipping, and FedEx-related notifications.

## Facts
- Himalaya v2.1.0 built for macOS aarch64 with SMTP, IMAP, JMAP, Gmail, M2Dir, Rustls-ring, MSGraph, MailDir, and PIMDir support; git revision is unknown.
- Envelope list for account default with page size 20 returned recent messages, starting at ID 369876 from Sub Club dated 2026-12-21 15:05+00:00 and including IDs down to 369862 from FedEx.com Online Services.
- Recent mail includes marketing/news messages from ROCKLER, Bill O'Reilly, Optery, Harbor Freight, and Amazon shipping notifications, plus FedEx delivery and profile-update emails.
- Command completed successfully with status ok in about 1855 ms; output was truncated after the FedEx message list.

## Concepts
- Himalaya CLI
- email envelope listing
- IMAP mail client
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
