---
type: CommandRun
title: Search email inbox via terminal
description: Executing himalaya CLI to list recent emails
resource: agentmemory://observation/obs_mxnrcsd5_c5007992672e
tags: ["CLI email client", "himalaya", "IMAP search", "commandrun"]
timestamp: 2026-12-14T21:01:35.513606+00:00
source: agentmemory
session_id: local-04bd2001e7ee5e33fd8e61eeaf3c8fce292b642455825e6a51161f8bf1439fb8
importance: 2
confidence: 1
---
# Summary

The user ran a terminal command using the himalaya tool to search and list the most recent emails in their inbox since 2026-12-02. This was likely done to find specific information or context within recent correspondence.

## Facts
- Command used: himalaya -a default envelope search -m INBOX -s 100 --max-width 200 "after 2026-12-02 order by date desc"
- Result retrieved 15+ email entries from the INBOX dated between 2026-12-05 and 2026-12-11
- Emails include subjects regarding Work Sharp, USPS, TargetDailyNews.com, PlantSnap, SpaceXSI, and Raycast

## Concepts
- CLI email client
- himalaya
- IMAP search

## Files
- `INBOX`

_Importance: 2 · Confidence: 1_
