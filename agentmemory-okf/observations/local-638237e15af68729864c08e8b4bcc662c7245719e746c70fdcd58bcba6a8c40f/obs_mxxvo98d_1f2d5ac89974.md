---
type: CommandRun
title: Ran himalaya email CLI version and envelope list
description: terminal command listing recent emails from default account
resource: agentmemory://observation/obs_mxxvo98d_1f2d5ac89974
tags: ["himalaya email CLI", "IMAP/JMAP mail client", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T23:00:10.813163+00:00
source: agentmemory
session_id: local-638237e15af68729864c08e8b4bcc662c7245719e746c70fdcd58bcba6a8c40f
importance: 3
confidence: 1
---
# Summary

Ran the himalaya terminal email client to print its version and list the 20 most recent envelopes from the default account. Himalaya v2.1.0 is installed via Homebrew on macOS aarch64 with SMTP, IMAP, JMAP, Gmail, and other backends enabled. The inbox contains retail order/shipping notifications, cron job reports from pve, and newsletters dated 2026-12-21.

## Facts
- Executed /opt/homebrew/bin/himalaya --version followed by himalaya envelope list --account default --page-size 20
- Himalaya v2.1.0 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir on macos aarch64
- Listed envelope IDs 369900-369916; most recent is Lioness - Season 3 from Prime Video at 2026-12-21 22:15+00:00
- Senders include Amazon.com, Cron root@pve, FedEx Delivery Manager, Brian Roemmele Report, Etsy Sellers, Firecore, AAA Visa, A & D Propane, Military Star
- Command completed successfully in 2447 ms with task_id cron:4146a8cc1cca:81f4465a127649bba20a1e9d9c017c81

## Concepts
- himalaya email CLI
- IMAP/JMAP mail client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
