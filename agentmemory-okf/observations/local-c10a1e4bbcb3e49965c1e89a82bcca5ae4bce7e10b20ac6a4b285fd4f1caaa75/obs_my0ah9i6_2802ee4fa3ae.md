---
type: CommandRun
title: himalaya CLI email envelope listing
description: Verified himalaya v2.1.0 and listed default mailbox envelopes with page-size 25.
resource: agentmemory://observation/obs_my0ah9i6_2802ee4fa3ae
tags: ["himalaya CLI", "email envelope listing", "mailbox account default", "IMAP SMTP JMAP mail capabilities", "commandrun"]
timestamp: 2026-12-23T15:30:11.166782+00:00
source: agentmemory
session_id: local-c10a1e4bbcb3e49965c1e89a82bcca5ae4bce7e10b20ac6a4b285fd4f1caaa75
importance: 3
confidence: 1
---
# Summary

The agent checked the installed himalaya mail client and enumerated the default mailbox's recent envelopes. The listing confirms the CLI works and exposes many marketing, news, product, and system cron emails; the truncation means only the newest portion of the page-size-25 listing is known.

## Facts
- himalaya v2.1.0 is built for macOS aarch64 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir; git revision is unknown.
- The command himalaya envelope list --account default --page-size 25 completed successfully and returned a table with columns ID, FLAGS, SUBJECT, FROM, DATE, and SIZE.
- Latest envelope IDs are 370073 down to at least 370056, ordered newest first; 370073 is "Two brothers and a guitar" from Tom Bills dated 2026-12-23 15:21+00:00, size 50.56 KiB.
- Recent visible mail includes 370072 from Quora Suggested Spaces, 370071 from Optery, 370070 from Wefunder, 370069 from We the People Convention, 370068 from AirWeights, 370066 from Bill O'Reilly, 370065 from Harbor Freight, 370064 from BackerPilot, 370063 from Robinhood, 370062 from CL Search Alerts, 370061 from KSGadgets, 370060 from No Grid Survival Projects, and 370059 from Snapmaker.
- Cron-style entries 370058 and 370057 report syncoid-runner --cleanup for datasets rpool/ROOT/pve-1 and beta/design from davec@carltontc.com at 08:00-06:00, sizes 10.90 KiB and 11.22 KiB.
- The output was truncated after ID 370056, so older envelopes beyond the displayed page excerpt are not available in this observation.

## Concepts
- himalaya CLI
- email envelope listing
- mailbox account default
- IMAP SMTP JMAP mail capabilities

_Importance: 3 · Confidence: 1_
