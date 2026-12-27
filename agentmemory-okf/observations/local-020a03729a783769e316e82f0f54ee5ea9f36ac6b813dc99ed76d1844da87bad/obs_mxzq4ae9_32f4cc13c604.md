---
type: CommandRun
title: Listed recent Himalaya mail envelopes
description: Himalaya envelope list for default account, 15 most recent messages
resource: agentmemory://observation/obs_mxzq4ae9_32f4cc13c604
tags: ["Himalaya CLI", "email envelope listing", "syncoid-runner", "ZFS dataset cleanup", "mailbox triage", "commandrun"]
timestamp: 2026-12-23T06:00:13.473227+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 2
confidence: 1
---
# Summary

The agent inspected the default Himalaya mailbox by listing the 15 most recent envelope metadata. The listing shows mixed personal, promotional, political, and cron-related mail, with several automated syncoid-runner cleanup reports indicating routine ZFS dataset cleanup activity.

## Facts
- Command completed successfully with exit code 0 in about 1597 ms.
- Used /opt/homebrew/bin/himalaya envelope list --account default with a limit of 15 and piped output through head -40.
- Latest envelope ID 370018 is a Harbor Freight promotion dated 2026-12-23 05:59 UTC, 153.30 KiB.
- Other recent mail includes Bill O'Reilly message of the day, cron syncoid-runner cleanup reports for datasets rpool/ROOT/pve-1, dpool, alpha/music, beta/zips, and alpha/documentation, a Smithery security notice, Klarna message, Houston Chronicle article, Nextdoor alert, Amazon shipping notice, Rep. Luttrell update, and Brandon Gill for Congress message.
- Envelope IDs range from 370004 to 370018 in the returned listing.

## Concepts
- Himalaya CLI
- email envelope listing
- syncoid-runner
- ZFS dataset cleanup
- mailbox triage

_Importance: 2 · Confidence: 1_
