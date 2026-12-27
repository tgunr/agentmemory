---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Terminal command ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_my34acoc_cc353d7806b1
tags: ["Himalaya email client", "IMAP envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-25T15:00:09.516199+00:00
source: agentmemory
session_id: local-1efa1d2687ae591f2082b86e96620b93423d6eb53845744f0067feca3a3be167
importance: 5
confidence: 1
---
# Summary

A terminal command checked the Himalaya version and listed the first 25 email envelopes from the default mail account. The output confirms Himalaya v2.1.0 with IMAP, SMTP, JMAP, and other backends, and shows recent email metadata including subjects, senders, dates, and sizes.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Build features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command listed envelope headers for account "default" with page-size 25
- Visible email IDs range from 370222 to 370232, dated 2026-12-25
- Senders include KSGadgets, Kickstargogo, Fidelity Investments, USAA, Chase, Graphiqly, and davec@carltontc.com

## Concepts
- Himalaya email client
- IMAP envelope listing
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
