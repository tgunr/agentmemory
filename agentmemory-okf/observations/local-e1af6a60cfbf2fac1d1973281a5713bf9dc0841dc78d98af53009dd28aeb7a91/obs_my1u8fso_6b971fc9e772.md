---
type: CommandRun
title: Himalaya email searches returned no matching envelopes
description: Terminal command checked Gmail/default mailbox for three email patterns
resource: agentmemory://observation/obs_my1u8fso_6b971fc9e772
tags: ["himalaya CLI", "email envelope search", "shell awk filtering", "commandrun"]
timestamp: 2026-12-24T17:30:57.912262+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 2
confidence: 1
---
# Summary

A terminal run queried himalaya for three email-related conditions: sender fduncanh, subject Low Balance, and subject parked. Only the later section labels appeared, with no matching envelope rows from the awk-filtered output, indicating no matches were found or no rows passed the column filter.

## Facts
- Used /opt/homebrew/bin/himalaya envelope search via a terminal command in /tmp.
- Searched Gmail for sender 'from fduncanh' with page-size 3.
- Searched Gmail for subject 'Low Balance' with page-size 2.
- Searched default account for subject 'parked' with page-size 2.
- Command exited 0 and printed only the labels '--- voip' and '--- godaddy'; no email rows were output.

## Concepts
- himalaya CLI
- email envelope search
- shell awk filtering

_Importance: 2 · Confidence: 1_
