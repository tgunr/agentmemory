---
type: CommandRun
title: Himalaya mail v2.1.0 and default inbox listing
description: Verified the Himalaya CLI and listed envelopes for the default account.
resource: agentmemory://observation/obs_my1mpee0_7e43b3b2b9ff
tags: ["Himalaya CLI", "mail envelope listing", "SMTP IMAP JMAP", "email inbox", "cron notifications", "commandrun"]
timestamp: 2026-12-24T14:00:12.312284+00:00
source: agentmemory
session_id: local-2b1db286116c52c7b1dacef9c51d9c25654a843e7704883ee89550619c529f3b
importance: 3
confidence: 1
---
# Summary

A terminal command verified the Himalaya mail CLI and retrieved the default account's recent message envelopes. The inbox includes many 2026-12-24 digests, promotions, news, and cron job notifications. This confirms the mail tooling works and provides recent message IDs and subjects for follow-up retrieval.

## Facts
- Himalaya v2.1.0 is built for macOS aarch64 and includes SMTP, IMAP, JMAP, Gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir support; git revision is unknown.
- The terminal command completed with status ok and listed envelopes for account default using page size 25.
- The newest envelope is ID 370144, subject Your Daily Digest for Thu, 12/24 is ready to view, from USPS Informed Delivery, dated 2026-12-24 13:38+00:00, size 245.55 KiB.
- Other recent envelopes include ID 370143 from BackerHome about a foldable repair desk, ID 370142 from Medium Daily Digest, ID 370141 from Tractor Supply Company, ID 370140 from BackerPilot, and ID 370139 from Kickstarter Pledges.
- The listing also contains cron notifications from davec@carltontc.com, including an anacron test and syncoid-runner cleanup jobs for datasets alpha/sources, alpha/data, beta/ai, and rpool/ROOT/pve-1.
- The displayed output was truncated after envelope ID 370130.

## Concepts
- Himalaya CLI
- mail envelope listing
- SMTP IMAP JMAP
- email inbox
- cron notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
