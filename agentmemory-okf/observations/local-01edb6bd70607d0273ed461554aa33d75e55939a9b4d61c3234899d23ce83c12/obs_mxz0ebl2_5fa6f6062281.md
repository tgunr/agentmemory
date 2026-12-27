---
type: CommandRun
title: Listed email envelopes using himalaya CLI
description: Ran himalaya v2.1.0 envelope list on default account
resource: agentmemory://observation/obs_mxz0ebl2_5fa6f6062281
tags: ["himalaya CLI", "email envelope listing", "IMAP", "command line email client", "commandrun"]
timestamp: 2026-12-22T18:00:11.558726+00:00
source: agentmemory
session_id: local-01edb6bd70607d0273ed461554aa33d75e55939a9b4d61c3234899d23ce83c12
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the himalaya CLI version and list email envelopes from the default account. The tool returned successfully, showing himalaya v2.1.0 with IMAP, SMTP, JMAP, and other mail protocol support, followed by a paginated table of recent emails dated 2026-12-22 with sender, subject, date, and size columns.

## Facts
- Command executed: /opt/homebrew/bin/himalaya --version followed by himalaya envelope list --account default --page-size 20
- himalaya version 2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Terminal command completed successfully (status ok, duration 1922 ms, no error message)
- Envelope table displayed emails dated 2026-12-22 including subjects such as "Buy Yellow. Save Green. Before Year-End.", "Delivered 1 item: Computer Accessories", and "First Aid Kit eligibility"
- Sample senders include Monk JCB, Amazon.com, DAV, AAA Insurance, EasyBacker, Ryan Allis, GoDaddy Renewals

## Concepts
- himalaya CLI
- email envelope listing
- IMAP
- command line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
