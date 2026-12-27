---
type: CommandRun
title: Himalaya email sender counts for default and gmail
description: Terminal command searched mail after 2026-12-21 and aggregated sender-like field counts
resource: agentmemory://observation/obs_my0aii7c_02480fabf676
tags: ["Himalaya CLI", "email envelope search", "shell awk aggregation", "mailbox sender analysis", "commandrun"]
timestamp: 2026-12-23T15:31:09.096645+00:00
source: agentmemory
session_id: local-c10a1e4bbcb3e49965c1e89a82bcca5ae4bce7e10b20ac6a4b285fd4f1caaa75
importance: 2
confidence: 1
---
# Summary

The agent ran a terminal command against two Himalaya mail accounts to enumerate recent email senders after 2026-12-21. The output provides sender-frequency data useful for identifying high-volume or recurring mail sources without opening individual messages.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope search for accounts default and gmail with page-size 200, max-width 400, and query after 2026-12-21; awk split on the ┆ separator and printed trimmed field 4 for rows with more than five fields, then sorted and counted unique values.
- Default account top counts: davec@carltontc.com 25; X 7; root 4; Kickstargogo 4; Kickstarter Pledges 3; KSGadgets 3; Harbor Freight 3; Bill O'Reilly 3; Amazon.com 3.
- Default account also had 2-count senders including USPS Informed Delivery, USAA, Tractor Supply Company, The 713 Morning | Houston Chronicle, The 713 Evening | Houston Chronicle, Snapmaker, Robinhood, Readwise, Medium Daily Digest, CoBacker, CL Search Alerts, BackerPilot, and BackerHome; many senders appeared once.
- Gmail account top counts: davec@mac.com 37; Quora Digest 6; Quora Suggested Spaces 2; Plex 2; Makera 2; Ground News 2.
- Gmail account also had single-occurrence entries including VoIP.ms, TurnKey GNU/Linux, The Termly Team, Shapr3D, MyMiniFactory, Maker Forums, Internxt, Harvey Tools, and Alerts in Northridge.
- Command status was ok with exit code 0 and no error; duration was 2905 ms.

## Concepts
- Himalaya CLI
- email envelope search
- shell awk aggregation
- mailbox sender analysis

_Importance: 2 · Confidence: 1_
