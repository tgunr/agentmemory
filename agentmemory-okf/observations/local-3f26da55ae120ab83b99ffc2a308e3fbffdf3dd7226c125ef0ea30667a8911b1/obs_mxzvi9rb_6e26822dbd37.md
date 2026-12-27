---
type: CommandRun
title: Listed 15 recent emails from Archive mailbox via himalaya
description: Terminal command to fetch envelope list from Archive folder
resource: agentmemory://observation/obs_mxzvi9rb_6e26822dbd37
tags: ["himalaya CLI", "email archive listing", "commandrun"]
timestamp: 2026-12-23T08:31:03.911666+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the 15 most recent envelopes in the default account's Archive mailbox. The listing shows a mix of personal, support, and marketing emails spanning 2023-2026, with the newest being a short message from Dave Carlton.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Archive -s 15
- 15 emails returned, most recent ID 366 dated 2026-10-23 from Dave Carlton with subject "Ttt"
- Other recent senders: Kilo, support@anker.com, support@eufymake.com, CoffeeCabinBoutique
- Older entries include marketing/newsletter emails from 2023 (Kickstargogo, Labelbox, inventr.io, Quora, TIDAL, Starlink)
- Output was truncated after ~15 rows

## Concepts
- himalaya CLI
- email archive listing

_Importance: 2 · Confidence: 1_
