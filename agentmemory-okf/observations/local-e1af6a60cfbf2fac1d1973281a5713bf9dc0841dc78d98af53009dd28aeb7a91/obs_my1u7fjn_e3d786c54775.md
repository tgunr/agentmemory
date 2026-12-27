---
type: CommandRun
title: Himalaya CLI version and default-account envelope list
description: Terminal check of himalaya v2.1.0 and recent mail metadata
resource: agentmemory://observation/obs_my1u7fjn_e3d786c54775
tags: ["Himalaya CLI", "mail envelope listing", "terminal command", "IMAP/SMTP email client", "commandrun"]
timestamp: 2026-12-24T17:30:10.931510+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 2
confidence: 1
---
# Summary

The agent checked the local Himalaya mail client by printing its version and listing default-account envelopes. The command succeeded and returned mailbox metadata, confirming the CLI is available and recent mail exists; the displayed output was truncated after the first rows.

## Facts
- Himalaya CLI version is v2.1.0, built for macOS aarch64, with features including SMTP, IMAP, JMAP, Gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir; git revision is unknown.
- The command used /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 with stderr merged and output limited by head -60, and completed successfully with no error.
- The envelope table returned recent messages; the newest visible entry is ID 370175, subject MakeLoveNotPorn Yearend Report: Best Q4 Ever!, sender MakeLoveNotPorn on Wefunder, dated 2026-12-24 17:09+00:00, size 68.19 KiB.
- The listing included IDs down to 370157 before truncation, with recent mail from senders such as Apple, T-Mobile, USAA, Product Hunt, Kickstarter, and ROCKLER.
- Task identifier is cron:4146a8cc1cca:926485c2bbbb40af85cd3a03102a6906.

## Concepts
- Himalaya CLI
- mail envelope listing
- terminal command
- IMAP/SMTP email client

_Importance: 2 · Confidence: 1_
